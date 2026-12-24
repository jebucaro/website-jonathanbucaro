---
title: 'MCP Is Not the Only Answer: CLI + Skills vs MCP for AI Agents in .NET'
linkTitle: 'CLI + Skills vs MCP'
slug: 'mcp-is-not-the-only-answer'
subtitle: 'My .NET Conf GT 2026 talk: one .NET library behind two doors, a CLI with a skill and an MCP server, compared with the same agent and the same questions.'
description: "When an MCP server pays for itself and when a CLI with a skill does the job better, using Guatemala's central bank exchange rates as the lab. From my .NET Conf GT 2026 talk."
date: 2026-12-05T09:45:00-06:00
draft: false
image: 'images/cover.png'
work-types: ['Talk']
talk:
    event: '.NET Conf GT 2026'
    url: 'https://dotnetconfgt.tech-community.org/'
    free: true
    organizer:
        name: 'Tech Community GT'
        url: 'https://www.meetup.com/techcommunitygt/'
    venue: 'Online, live on YouTube'
    location: 'Guatemala'
    endDate: '2026-12-05T10:15:00-06:00'
    language: 'es'
    repo: 'jebucaro/banguat'
---

{{< gallery >}}
{{< gallery-image src="images/netconf-gt-2026-en.png" alt=".NET Conf GT 2026 speaker card for Jonathan Búcaro, Senior Software Engineer at HTEC, with the talk title CLI + Skills vs MCP for AI agents in .NET." >}}
{{< /gallery >}}

Guatemala's central bank, Banguat, publishes its exchange rates over SOAP. The reply is XML inside XML, with Spanish field names like `compra` and `venta`, and it works fine. You don't want an agent to assemble it by hand on every call.

That made it a good lab for the talk I gave at {{< extlink href="https://www.meetup.com/techcommunitygt/events/317026280/" >}}.NET Conf GT 2026{{< /extlink >}} on December 5. It was a free online event, organized by Tech Community GT and hosted by {{< extlink href="https://www.meetup.com/members/296084042/" >}}Geovani de L.{{< /extlink >}} and {{< extlink href="https://www.meetup.com/members/303522304/" >}}Carlos L.{{< /extlink >}} I wrapped the service in a .NET library and gave it two ways in, which I call doors: a CLI with a skill, and an MCP server. Then I asked the same questions through each one, with the same agent, and compared what happened. This article is the written version of the talk, which I gave in Spanish. It has the code and the numbers from my rehearsal.

I had given a related talk at AWS Community Day Guatemala, where the question was how to turn a script into a tool an agent can use. The four parts of a skill are covered in [the article about it](/work/ai-native-clis-with-skills/), so here I only recap them. The question here is different. Once you can build either door, which one should you build?

## Every tool has a cost

Every tool you expose to an agent costs you in three ways.

- **Context.** The agent reads descriptions, instructions and responses, and all of it uses tokens.
- **Complexity.** More pieces to install, configure and secure.
- **Maintenance.** You version, test and operate each new door, and you will still be operating it next year.

The talk centered on one question that follows from that list. In my scenario, which way of exposing this tool costs less and works better?

I don't think one door beats the other. By the end of this article you'll see how small the gap is, and which differences remain.

## The lab: Banguat

This is a trimmed reply from the service, taken from the test fixtures of the repo. The shape is the real one:

```xml
<TipoCambioFechaInicialMonedaResult>
  <Vars><Var>
    <moneda>18</moneda>
    <fecha>17/08/2026</fecha>
    <venta>17.0271</venta>
    <compra>17.0241</compra>
  </Var></Vars>
  ...
```

Building the envelope, calling the service, parsing the dates and caching the reply is work you want to do once. So I did it once, in a library called `Banguat.ExchangeRates`, and everything else sits on top of it.

## One library, two doors

```text
Banguat (SOAP)
  └── Banguat.ExchangeRates     # .NET 11 library: SOAP, parsing, cache, tracing
        ├── Cli + skill         # door 1: your terminal, people and agents
        ├── McpServer           # door 2: stdio (local) or HTTP (remote)
        └── Api (REST)          # exists, but this talk doesn't compare it
```

The library has one plain class per use case: `GetRate`, `GetRateHistory` and `ListCurrencies`. Each has one `ExecuteAsync` that returns a `Result` and never throws for expected failures. A single SOAP client does the HTTP, the caching and the tracing. There's no mediator and no reflection, and I register each of the three classes with one explicit line.

The three adapters on top (CLI, MCP server and REST API) are thin. Each one calls `ExecuteAsync` and decides what a failure looks like for its own audience:

| Adapter    | On success                                        | On failure                                       |
| ---------- | ------------------------------------------------- | ------------------------------------------------ |
| REST API   | `200` with the response as JSON                   | `ProblemDetails` with a matching status code     |
| MCP server | The response as the tool result                   | An `McpException` with the error message         |
| CLI        | `rich`, `toon` or `json`, depending on the reader | `error:` and `help:` lines, exit code `1` or `2` |

Here is what that looks like in the REST endpoint:

```csharp
Result<GetRate.Response> result = await getRate.ExecuteAsync(currency, cancellationToken);
return result.IsFailure ? result.Error.ToProblem() : TypedResults.Ok(result.Value);
```

and in the MCP tool:

```csharp
Result<GetRateHistory.Response> result =
    await getRateHistory.ExecuteAsync(currency, since, from, to, cancellationToken);

if (result.IsFailure)
{
    throw CurrencyArgument.ToException(result.Error);
}

return result.Value;
```

The library has no code for HTTP status codes or exit codes. That made the second door cheap. I copied no business logic, only the translation of results into what each client expects.

## The first door: a CLI with a skill

A skill is a `SKILL.md` that tells the agent when to use a tool and how. The four parts come from the {{< extlink href="https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf?hsLang=en" >}}Anthropic guide to building skills{{< /extlink >}}, and I explain them in detail in [that article](/work/ai-native-clis-with-skills/). This is the short version, with what changed for Banguat:

{{< checklist title="The four pillars" >}}

1. Make the CLI deterministic: fixed values become flags, and errors and exit codes are clear.
2. Define the trigger: the `description` says what the tool does, when to use it, and the words a user would say.
3. Show the way: commands, usage rules, and the cases an agent can't guess.
4. Package it in a `SKILL.md`, and test it.

{{< /checklist >}}

The first one is about the tool and the other three are about the skill. Here are the parts that were different this time.

### `--help` says how, the skill says when

If the CLI already has `--help`, why write a skill? Because `--help` tells the agent how: the commands, the flags, the `yyyy-MM-dd` dates, the 366-day limit. The limit counts both the first and the last date, so a range has at most 365 days between them. The agent reads all of that only after it has decided to use the tool. The skill is what says when. The agent doesn't read your code to choose a tool. It reads your `description`:

```yaml
description: Use this skill whenever a task needs a Guatemalan Quetzal (GTQ) exchange rate - today's buy/sell rate, historical rates over a date range, or the list of currencies Banguat (Guatemala's central bank) publishes rates for. Trigger on any mention of Banguat, Quetzal, GTQ, Guatemala's central bank, or a currency conversion/lookup involving Guatemala, even if the user doesn't name this CLI or say "exchange rate" explicitly.
```

That follows the formula from the Anthropic guide: what it does, when to use it, and the words a user would say. The guide also asks for under 1024 characters and no `<` or `>`. If a skill fires where it shouldn't, add when not to use it.

### Output format fit for its reader

The same CLI has two readers, and I didn't want to pick one. In a terminal it prints a Spectre dashboard (`rich`). When the output is captured, which is what happens when an agent runs it, it prints [TOON](https://github.com/toon-format/toon-dotnet), a compact format that declares the columns once. `-o json` is there for scripts.

```text
currency: 2
currencyAlias: USD
count: 7
history[7]{date,buy,sell}:
  2026-11-30,7.64661,7.64661
  2026-12-01,7.64909,7.64909
  ...
```

The skill tells the agent not to choose the format (unless it needs to run a script). Run the same command in your terminal, then pipe it through `cat`, and the format changes.

### Errors that teach

An error is part of the interface. It says what happened and what to do next, so the agent can correct itself:

```text
$ banguat-exchangerates-cli rate --currency usb
error: "Unknown currency 'usb'. Did you mean: USD?"
help: currencies

$ banguat-exchangerates-cli rate --format json
error: Unknown flag --format for 'rate'.
help: "Use --output instead of --format. ..."
```

Both go to stdout, with exit code `2` for input to fix and `1` for a request that couldn't be completed. That is deliberate, and different from the Unix habit. The agent reads one stream, and `stderr` is kept for diagnostics, only when `BANGUAT_DEBUG` is set.

### Document what can't be guessed

This was the pillar that gave the skill most of its value. These are the things nobody can infer, and I only knew them because they had failed on me:

| Situation                              | What the agent should do                  |
| -------------------------------------- | ----------------------------------------- |
| No rate published today                | Check that `date` exists                  |
| Empty range: `count: 0`, exit code `0` | Exit `0` can be empty, so check `count`   |
| Rows dated after today                 | Check `date` before saying "today"        |
| More than 366 days                     | One call per year, then merge the results |
| Codes are not ISO 4217                 | Never guess one                           |

Banguat can publish rates a few days ahead. Without the third rule, an agent would take the last result of a history as today's rate.

### A mistake in my own skill

During a rehearsal, the skill said that `buy` and `sell` were rates against the quetzal. I asked for the euro and the CLI answered `buy: 1.0834`. Nobody pays 1.08 quetzales for a euro. Banguat publishes the euro as US dollars per euro, and the service doesn't say so anywhere.

That time the agent noticed. It went through the files, read the value as dollars per euro and converted it using the dollar rate. There was no guarantee it would notice the next time, so I fixed both skills, the CLI's and the MCP server's:

| Currency                | `buy` / `sell` mean    |
| ----------------------- | ---------------------- |
| USD                     | Quetzales per 1 dollar |
| EUR, GBP, XDR           | Dollars per 1 unit     |
| Other quoted currencies | Units per 1 dollar     |

{{< callout note >}}
Except for the dollar, I inferred these directions from the size of the published rates, because Banguat gives no unit. The skill says so, and it tells the agent not to state a unit for a handful of old or unverified currencies.
{{< /callout >}}

After the fix, the same question gave about Q8.29 per euro, marked as a calculation.

### Install and test

The skill ships inside the CLI, so installing it doesn't need the repo:

```bash
banguat-exchangerates-cli skill install --scope local   # ./.claude/skills
banguat-exchangerates-cli skill install --scope user    # ~/.claude/skills
```

The command also generates a `known-currencies.md` file next to the skill from the same catalog the CLI uses for `--currency`. This way the aliases the agent reads can't drift from the ones the tool accepts. The skill expects the executable `banguat-exchangerates-cli` to be on your `PATH`.

A skill is done when you've tested it. These are the questions I ask:

1. **Does it trigger?** With obvious requests, reworded ones and unrelated ones.
2. **Does it answer well?** The repo has an `evals/evals.json` with functional checks, for example "made at least two history calls, none spanning more than 366 days".
3. **Does it help?** The same task with and without the skill.

## The second door: MCP

MCP is an open protocol. The server declares its tools and the client discovers them. Mine has three: `get_currencies`, `get_rate` and `get_rate_history`, and it runs over `stdio` for local use or over HTTP for remote use.

The same guide has an analogy for how the two fit together:

> MCP provides the professional kitchen: access to tools, ingredients, and equipment. Skills provide the recipes: step-by-step instructions on how to create something valuable.
>
> {{< extlink href="https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf?hsLang=en" >}}Anthropic{{< /extlink >}}

My server is the kitchen. Its tool descriptions already say the parameters, the 366-day limit and that codes are not ISO. They say what each tool does. They don't say how to work well with them, and that is the recipe.

### The server brings its skill

Without that recipe, the guide describes what happens to people who connect an MCP server:

> Users connect your MCP but don't know what to do next
>
> {{< extlink href="https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf?hsLang=en" >}}Anthropic{{< /extlink >}}

Skills over MCP fills that gap. It is an extension, `io.modelcontextprotocol/skills`, that lets the same server ship its skill. Nothing to install separately, and it updates with the server. The client discovers it with `skills/list` and reads its files as resources.

```text
1. skills/list       finds the skill, for example skill://.../SKILL.md
2. resources/read    reads its files
```

In .NET it is one more line when you register the tools:

```csharp
#pragma warning disable MCPEXP005 // The Skills extension is experimental.
return withTools.WithSkillsFromSubdirectories(Path.Combine(AppContext.BaseDirectory, "Skills"));
#pragma warning restore MCPEXP005
```

The skill in the server doesn't repeat the parameters. It adds what the descriptions leave out:

- Aliases need no lookup: pass `usd` or `eur` straight to the tool.
- An empty `get_rate` means Banguat hasn't published a rate that day, not that the currency is wrong.
- A timeout from Banguat is temporary, so retry with the same currency.
- The units table from above.

These are the same four pillars. What changes is who delivers the skill.

{{< callout important >}}
This is new, so check the status before you depend on it. {{< extlink href="https://modelcontextprotocol.io/seps/2640-skills-extension" >}}SEP-2640{{< /extlink >}} is final, and Claude has it {{< extlink href="https://claude.com/resources/articles/skills-over-mcp-tasks-and-more" >}}generally available{{< /extlink >}} since December 18, 2026, on by default for Pro, Max and Ultra plans and off by default on Team and Enterprise. The .NET package is still experimental (`MCPEXP005`). In my repo it needs Claude Code 2.1.331 or later, in an interactive session. If the skill doesn't show up in `/skills`, update Claude Code.
{{< /callout >}}

## The demo

I ran the same three prompts in both doors, with Claude Code and Claude Sonnet 5.5:

1. What is the current exchange rate for USD in Guatemala?
2. How has the USD exchange rate changed in the last week?
3. What is the current exchange rate for EUR in Guatemala?

For the CLI, I installed the skill in an empty folder. For MCP, I started a local `stdio` server that served its own skill, with no CLI skill around. Both agents answered the third prompt with about Q8.29 per euro, marked as calculated.

Here are the two sessions from that rehearsal. Open a tool call to see what the agent ran and what came back. This is the CLI session:

{{< agent-session "banguat-cli-demo" >}}

And this is the first of my two MCP runs. On the euro question, the agent saw that the value was too low to be quetzales, and only then read the server's skill:

{{< agent-session "banguat-mcp-demo" >}}

These are the numbers from my rehearsal on December 4, 2026:

|                                  | CLI + skill             | MCP + skill                                               |
| -------------------------------- | ----------------------- | --------------------------------------------------------- |
| Euro in quetzales                | About Q8.29, calculated | About Q8.29, calculated                                   |
| Skill size, before asking        | About 220 tokens        | About 170 tokens                                          |
| Agent read the skill             | From the first question | In 1 of 2 runs                                            |
| Context added by the 3 questions | 2,540 tokens            | 3,332 with the skill, 2,170 when the agent didn't read it |

{{< callout warning >}}
This is not a benchmark. It is one CLI run and two MCP runs, with one model, on one day. I measured the skill and tool entries with `/context`, and the context added from the saved transcripts. I'm not claiming that one door saves tokens.
{{< /callout >}}

What I take from it:

- **The skills weigh almost the same.** About 220 and 170 tokens before asking anything.
- **The server's skill is offered, but the agent decides whether to read it.** In the second MCP run it never did, and it still got the euro right by reasoning about the numbers and saying the unit was an inference. In the first run it read the skill only after the value looked wrong. Don't promise that the skill loads.
- **The tools load when they're used.** In Claude Code, `get_rate` took 121 tokens and `get_rate_history` took 286, and `get_currencies` stayed available but not loaded. This depends on the client, so don't assume it elsewhere.

The context added by the three questions ended up close in both. The two doors differ little here.

## Where do I start?

Both doors can now teach the agent how to use a tool well. Where it runs, how it reaches people and who controls access are still different, so I choose by scenario:

| Your scenario                             | Start with             |
| ----------------------------------------- | ---------------------- |
| Local tool, dev team with a terminal      | CLI + skill            |
| People or CI also run it by hand          | CLI + skill            |
| Remote service, nothing to install        | MCP + skill over MCP   |
| End users, client with no shell           | MCP + skill over MCP   |
| Central control of what the agent can do  | MCP + skill over MCP   |
| Public service: clients you don't control | MCP + skill over MCP   |
| Several of these                          | Both, over one library |

{{< callout note >}}
Sign-in isn't a row on purpose. A CLI can sign in too. MCP gives you a standard authorization flow that the client discovers by itself, but it is optional and applies to HTTP, not `stdio`. The demo server has no authentication, so treat this table as guidance, not something I showed.
{{< /callout >}}

If you have several of these, build both doors over one library. For me, starting with the CLI forced me to design that interface well, and the MCP server came cheap afterwards.

## Your task for Monday

This article compared two doors: a CLI with a skill, and an MCP server. Pick one for something you already have:

1. Choose something your team already has and that an agent could use: a script, an internal service or a report.
2. Write down who would use it through an agent and where: your own terminal, a CI job, end users with no shell, or a public service.
3. Use the table above to pick a door, and build only that one, as small as you can: one command for the CLI, or one tool for MCP.
4. Make it deterministic: every value that changes (environment, dates, output format) is a parameter, a flag in the CLI or a parameter of the tool in MCP, and errors say what to do to fix them. With the same parameters, you get the same result.
5. Write the `SKILL.md`, with what the agent can't know on its own, for example what an empty response means or what unit a value is in. A minimal one is below.
6. Ask the agent the same three questions with and without the skill, and compare what it does and how much context it uses.

You don't need a new server or a framework to start.

### A minimal SKILL.md

A skill is a folder with a `SKILL.md` inside. Put it in `./.claude/skills/your-tool/` for one project, or in `~/.claude/skills/your-tool/` for all of them. The `name` is kebab-case and matches the folder:

```markdown
---
name: your-tool
description: Does X for Y. Use it when the user asks for A, B or C, or mentions "word1" or "word2". Do NOT use it for Z.
---

# Your tool

| Command                               | Purpose                      |
| ------------------------------------- | ---------------------------- |
| `your-tool get --id <id>`             | One record                   |
| `your-tool list --since <yyyy-MM-dd>` | Records from a date to today |

## Working rules

- Leave the output format alone. Add `-o json` only when a script will read it.
- Failures print `error:` and `help:`. Exit code 2 means fix the input, 1 means it couldn't be completed. Do what `help` says.
- An empty `list` is not an error. Check `count`, not only the exit code.
```

The `description` is the trigger (pillar 2). It says what the tool does, when to use it, and the words a user would say, in under 1024 characters and with no `<` or `>`. The table and the working rules show the way (pillar 3), and the last rule is the kind of thing an agent can't guess. If you chose MCP, list the tools instead of commands. The server can serve the file itself, as in the section "The server brings its skill". If you want more on triggers, examples, troubleshooting and how an agent loads a skill in layers, [the AWS article](/work/ai-native-clis-with-skills/) covers them.

### If you don't have a tool of your own

Use mine. Clone the repo, build it, and add the MCP server to Claude Code:

```bash
dotnet build Banguat.ExchangeRates.slnx
claude mcp add banguat -- dotnet run --no-build --project src/Banguat.ExchangeRates.McpServer -- --stdio
```

Then ask the three prompts from the demo. The CLI door needs one more step. Its skill calls `banguat-exchangerates-cli`, so that executable has to be on your `PATH` before you run `skill install --scope local`. With both doors ready, compare them with `/context`.

{{< github repo="jebucaro/banguat" >}}

Back to the question I started with, which door to build. It depends on where the tool runs and who uses it, and MCP is not the only answer. Which tool are you going to expose first, and through which door? Message me on {{< extlink href="https://www.linkedin.com/in/jonathanbucaro/" >}}LinkedIn{{< /extlink >}} and tell me how it went.

---

Thanks to Tech Community GT for organizing the event, and to Geovani and Carlos for hosting it.
