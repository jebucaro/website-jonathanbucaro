---
title: 'Run Docker MCP Gateway in WSL2 without Docker Desktop'
slug: 'docker-mcp-gateway-wsl2-without-docker-desktop'
date: 2026-11-22T10:00:00-06:00
description: 'Run the Docker MCP Gateway on Docker Engine in WSL2, read secrets from a read-only 1Password service account, and connect it to Claude Code.'
image: 'images/cover.png'
draft: false
tags: [windows, wsl, ai-tools]
---

After moving from Docker Desktop to Docker Engine, I missed Docker's {{< extlink href="https://docs.docker.com/ai/mcp-catalog-and-toolkit/get-started/" >}}MCP Gateway{{< /extlink >}} most. I assumed it shipped only with Desktop. I no longer use Desktop, and I explained why in my [1Password post](/blog/use-1password-in-windows-with-wsl2-dev-containers/). The gateway was exactly what I wanted: my agents' MCP servers running in isolated containers, without my GitHub token sitting in plain text in a config file. To my surprise, the gateway is an open source plugin for the Docker CLI, and Docker Engine inside WSL2 runs it fine.

A few guides I found had commands that didn't work for me, so this is the setup that did. Claude Code talks to the gateway, and the gateway gets the GitHub token from 1Password through an account that can't see the rest of my vaults. I tested it with Docker Engine 29.10 and `docker mcp` v0.44.3.

{{< figure-dynamic
    light-src="images/docker-mcp-gateway-architecture-light.svg"
    dark-src="images/docker-mcp-gateway-architecture-dark.svg"
    alt="Docker MCP Gateway on WSL2 architecture: Claude Code starts the mcp-gateway wrapper, which reads the GitHub token through Windows op.exe and a read-only 1Password service account, then runs the gateway and the github-official container."
    title="System architecture"
    caption="The wrapper reads the GitHub token from a vault only the service account can see, fails if the token is empty, and then starts the gateway." >}}

## What you need

- Docker Engine 29 or later in your WSL2 distro.
- 1Password for Windows and its CLI, installed with the {{< extlink href="https://www.1password.dev/cli/get-started#windows-3" >}}official guide{{< /extlink >}}, with the desktop app integration turned on.
- {{< extlink href="https://docs.anthropic.com/en/docs/claude-code/overview" >}}Claude Code{{< /extlink >}} installed in WSL.
- A GitHub account where you can create a fine-grained personal access token.

## Install the plugin

The MCP Gateway plugin is a single binary that goes in the Docker CLI plugins folder:

```bash
mkdir -p ~/.docker/cli-plugins
curl -sL https://github.com/docker/mcp-gateway/releases/download/v0.44.3/docker-mcp-linux-amd64.tar.gz \
  | tar -xz -C ~/.docker/cli-plugins docker-mcp
docker mcp version
```

It should print `v0.44.3`. Check the {{< extlink href="https://github.com/docker/mcp-gateway/releases" >}}releases page{{< /extlink >}} for newer versions, and use `linux-arm64` if you're on ARM.

## Pick a server to test with

I tested with GitHub's official server because it needs both a secret and network access. Docker's catalog is an OCI image, so pull it and search for `github-official`. In `less`, type `/github-official`:

```bash
docker mcp catalog pull mcp/docker-mcp-catalog
docker mcp catalog show mcp/docker-mcp-catalog | less
```

Some examples use a server named `github`, but the catalog marks it "GitHub (Archived)". The `github-official` entry also lists the secret it expects, `github.personal_access_token`, which the container gets as `GITHUB_PERSONAL_ACCESS_TOKEN`.

## Find op.exe from WSL

The Linux 1Password CLI can't talk to the 1Password app on Windows, so from WSL you call the Windows `op.exe` instead. `op.exe` wasn't on my WSL `PATH`, so I looked up its location in PowerShell:

```powershell
(Get-Command op.exe).Source
```

In WSL, convert that path to WSL format and keep it in a variable:

```bash {hl_lines=[1]}
OP="$(wslpath 'C:\Users\<you>\...\op.exe')"
"$OP" --version
echo "$OP"
```

Write down what `echo` prints. The wrapper needs it. Keep this terminal open for the next section, or set `OP` again in a new one.

Windows programs called from WSL end their output lines with `\r\n`. That is why `tr -d '\r'` appears throughout this post. These programs also can't see your Linux environment variables unless you list the variables in `WSLENV`.

## Keep the tokens away from your main vaults

You could read the token with your normal `op` session, but the desktop app integration authorizes the CLI for your whole account. According to 1Password's {{< extlink href="https://www.1password.dev/cli/app-integration-security" >}}security model{{< /extlink >}}, that authorization carries over to sub-shells. An agent that runs commands from that terminal could read anything in your account if it runs `op.exe`.

So I followed 1Password's {{< extlink href="https://www.1password.dev/sdks/ai-agent" >}}tutorial for AI agents{{< /extlink >}} instead, which uses a vault for the agent only and a service account that can only read that vault. Their {{< extlink href="https://www.1password.dev/get-started/secure-ai-access" >}}secure AI access{{< /extlink >}} guide adds that the secret should reach only the process that needs it, and stay out of the model and any config file. Here that process is the GitHub server's container, and Claude Code never sees the token.

Every plan includes service accounts. On the 1Password, Families, and Teams plans you get 1,000 reads per hour, and the wrapper uses one each time it starts.

1. In the 1Password app, create a vault named **AI Agents**.
2. Create a {{< extlink href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token" >}}fine-grained personal access token{{< /extlink >}} on GitHub with only the repositories and permissions the GitHub MCP server needs. The agent gets that same access through the server's tools, so whatever you grant here is what the agent can do. Save it in that vault as an **API Credential** named **GitHub PAT**.
3. Create the service account. This is the last time you use your normal `op` session:

```bash
"$OP" service-account create "Claude Code MCP Gateway" --vault "AI Agents:read_items" --expires-in 90d
```

The command shows the token only once. It starts with `ops_`. Save it to a file that only you can read, without leaving it in your shell history. Then clear your terminal:

```bash
mkdir -p ~/.config/mcp-gateway
(umask 077; printf 'Token: '; read -rs t; printf '%s' "$t" > ~/.config/mcp-gateway/op-service-account-token; echo)
chmod 600 ~/.config/mcp-gateway/op-service-account-token
```

Now check what the service account can see:

```bash
OP_SERVICE_ACCOUNT_TOKEN="$(<~/.config/mcp-gateway/op-service-account-token)" \
  WSLENV=OP_SERVICE_ACCOUNT_TOKEN/w "$OP" vault list </dev/null
```

```text
ID                            NAME
xxxxxxxxxxxxxxxxxxxxxxxxxx    AI Agents
```

Only AI Agents should show up.

{{< callout important >}}
Without `WSLENV=...`, the same command listed every vault in my account. `op.exe` never got the token and fell back to the desktop app integration without any warning. The `/w` makes the variable pass from WSL to Windows only.
{{< /callout >}}

```text
ID                            NAME
xxxxxxxxxxxxxxxxxxxxxxxxxx    Private
xxxxxxxxxxxxxxxxxxxxxxxxxx    AI Agents
xxxxxxxxxxxxxxxxxxxxxxxxxx    Family
xxxxxxxxxxxxxxxxxxxxxxxxxx    Shared
```

## The wrapper

MCP clients start each server by running a command directly, without a shell, so the secret handling goes in a small script. I saved it as `~/.local/bin/mcp-gateway`. Replace the `op.exe` path with yours and run `chmod +x` on it:

```bash {hl_lines=[7]}
#!/usr/bin/env bash
# Docker MCP Gateway on WSL2 Docker Engine, no Docker Desktop.
set -euo pipefail

export DOCKER_MCP_IN_CONTAINER=1

OP="${MCP_OP_EXE:-/mnt/c/path/to/op.exe}"
VAULT="${MCP_OP_VAULT:-AI Agents}"
SA_TOKEN_FILE="${MCP_OP_SA_TOKEN_FILE:-$HOME/.config/mcp-gateway/op-service-account-token}"

# op.exe only sees WSL variables listed in WSLENV (/w = WSL to Windows).
OP_SERVICE_ACCOUNT_TOKEN="$(<"$SA_TOKEN_FILE")"
export OP_SERVICE_ACCOUNT_TOKEN
export WSLENV="${WSLENV:+$WSLENV:}OP_SERVICE_ACCOUNT_TOKEN/w"

# </dev/null: op.exe must not read the MCP client's stdin.
GITHUB_TOKEN="$("$OP" read "op://$VAULT/GitHub PAT/credential" </dev/null | tr -d '\r')"
if [[ -z $GITHUB_TOKEN ]]; then
  echo "mcp-gateway: could not read the GitHub token from 1Password" >&2
  exit 1
fi
unset OP_SERVICE_ACCOUNT_TOKEN

exec docker mcp gateway run \
  --servers "${MCP_SERVERS:-github-official}" \
  --secrets <(printf 'github.personal_access_token=%s\n' "$GITHUB_TOKEN") \
  "$@"
```

`DOCKER_MCP_IN_CONTAINER=1` tells the gateway it isn't running under Docker Desktop. Without it, `gateway run` starts no servers and lists 0 tools. It also reports no error.

The gateway reads `--secrets` once at startup. A process substitution is enough, so the GitHub token never touches the disk. The script also unsets the service account token before it starts the gateway. This keeps the token away from the gateway and its containers.

I added `</dev/null` after my first try with Claude Code hung for 30 seconds and gave up. `op.exe` was inheriting the stdin that Claude Code uses to talk to the gateway, and it consumed the first message.

{{< callout warning >}}
The gateway doesn't report an error when it can't read a secrets file. It starts without the secret, which is why the wrapper checks that the token isn't empty.
{{< /callout >}}

I also skip `--watch`. The `<(...)` syntax creates a pipe that looks like a file, such as `/dev/fd/63`. A pipe can be read only once. When `--watch` reloads the configuration, the gateway reads that path again, finds it empty, and starts the servers without the token. It gives no warning.

Docker's docs configure servers through profiles, with `docker mcp gateway run --profile <name>`. The docs assume Docker Desktop. On Docker Engine, profiles read secrets from Docker's {{< extlink href="https://github.com/docker/secrets-engine" >}}Secrets Engine{{< /extlink >}}. The Secrets Engine is still experimental there, and it needs D-Bus and a keyring such as GNOME Keyring. A WSL distro ships neither by default, so the gateway crashes. The gateway also rejects `--secrets` and `--profile` together. That leaves `--servers`, which the wrapper uses.

You do lose the gateway's dynamic tools `mcp-find`, `mcp-add`, and `code-mode`. They let the agent add servers from the catalog mid-conversation. I'm fine with that. I'd rather have an agent that holds my tokens use a fixed list.

| Configuration                    | Result       | Why                                                                                             |
| -------------------------------- | ------------ | ----------------------------------------------------------------------------------------------- |
| `--servers` + `--secrets <(...)` | What I use   | The gateway reads the pipe once at startup, and that's all it needs. No dynamic tools.          |
| `--watch` + `--secrets <(...)`   | Avoid it     | Each reload reads the pipe again, finds it empty and brings the servers back without the token. |
| `--profile` + `--secrets`        | Doesn't work | The two flags can't be combined.                                                                |
| `--profile` + Secrets Engine     | Not yet      | Still experimental on Docker Engine.                                                            |

A dry run starts the server, lists its tools, and exits:

```bash
mcp-gateway --dry-run --verbose 2>&1 | grep -E 'TOKEN|tools listed'
```

```text
    - GITHUB_PERSONAL_ACCESS_TOKEN: gith****
  - Running ghcr.io/github/github-mcp-server with [run --rm -i --init --security-opt no-new-privileges --cpus 1 --memory 2Gb --pull never ... -e GITHUB_PERSONAL_ACCESS_TOKEN]
> 46 tools listed in 694.010041ms
```

If you don't see the masked `gith****`, the token didn't reach the container.

## Connect Claude Code

```bash
claude mcp add --scope user MCP_DOCKER -- mcp-gateway
claude mcp list
```

```text
MCP_DOCKER: mcp-gateway  - ✔ Connected
```

Restart Claude Code. The GitHub tools show up under `/mcp`.

## Add other servers from the catalog

The catalog has more than 300 servers. These two commands list them and show what one needs:

```bash
docker mcp catalog server ls mcp/docker-mcp-catalog
docker mcp catalog server inspect mcp/docker-mcp-catalog brave | less
```

The `secrets` field in the `inspect` output tells you which secrets the server expects. With or without secrets, adding a server means editing the wrapper.

If the server's container needs no secret, add it to the `--servers` default, separated by a comma. I tried this with DuckDuckGo's search server:

```bash
  --servers "${MCP_SERVERS:-github-official,duckduckgo}" \
```

If it needs a secret, save the credential in the AI Agents vault first. Then read it with `op.exe` after the GitHub token check, and add one line per secret to `--secrets`. For Brave Search, which expects `brave.api_key`, the diff looks like this:

```diff
 GITHUB_TOKEN="$("$OP" read "op://$VAULT/GitHub PAT/credential" </dev/null | tr -d '\r')"
 if [[ -z $GITHUB_TOKEN ]]; then
   echo "mcp-gateway: could not read the GitHub token from 1Password" >&2
   exit 1
 fi
+BRAVE_KEY="$("$OP" read "op://$VAULT/Brave Search/credential" </dev/null | tr -d '\r')"
+if [[ -z $BRAVE_KEY ]]; then
+  echo "mcp-gateway: could not read the Brave API key from 1Password" >&2
+  exit 1
+fi
 unset OP_SERVICE_ACCOUNT_TOKEN

 exec docker mcp gateway run \
-  --servers "${MCP_SERVERS:-github-official}" \
-  --secrets <(printf 'github.personal_access_token=%s\n' "$GITHUB_TOKEN") \
+  --servers "${MCP_SERVERS:-github-official,brave}" \
+  --secrets <(printf 'github.personal_access_token=%s\nbrave.api_key=%s\n' "$GITHUB_TOKEN" "$BRAVE_KEY") \
   "$@"
```

Run `mcp-gateway --dry-run --verbose` again. `BRAVE_API_KEY` appears masked, like the GitHub token. Then restart Claude Code to load the new servers.

## What this protects and what it doesn't

The GitHub server runs with `no-new-privileges`. Docker passes the token by name with `-e GITHUB_PERSONAL_ACCESS_TOKEN`, so it doesn't show up in the process list. The `--block-secrets` option, which is on by default, blocks secrets in tool calls and responses. The token stays in memory and inside the container. There is no copy in Claude Code's config, my dotfiles, or a `.env` file.

Anything running as my user can read the service account token file, including Claude Code. Claude Code can also run `docker`, and anyone with access to the Docker socket can `docker inspect` the container and read the GitHub token. `op.exe` with the desktop integration also remains available, guarded only by 1Password's approval prompt. Once the service account works, you can turn off **Integrate with 1Password CLI** in **Settings > Developer** if nothing else depends on it.

If the agent reads an issue or README that contains hidden instructions, that is a prompt injection. The agent can then call the GitHub tools with whatever the token allows, without ever seeing the token.

| Layer                                      | What it limits                                             | What it still allows                                   |
| ------------------------------------------ | ---------------------------------------------------------- | ------------------------------------------------------ |
| AI Agents vault + service account          | The agent can only read the items in that vault            | Any process running as my user can read the token file |
| Fine-grained GitHub PAT                    | Which repositories and operations the token has            | The agent can use everything the token does allow      |
| Server container                           | The server image can't read my files                       | The container has internet access                      |
| `no-new-privileges`, CPU and memory limits | Privilege escalation and resource use inside the container | Claude Code itself runs without any of these limits    |
| `--block-secrets`                          | Secrets showing up in tool calls and responses             | `docker inspect` on the container shows the token      |
| `--tools` and read-only mode               | Which GitHub tools the agent can call                      | A prompt injection can still use the allowed tools     |

If something leaks, what's exposed is a fine-grained token that expires and read access to a vault that only holds the agent's tokens. The token's permissions limit the damage, and you can narrow them further with the gateway's `--tools` flag or the GitHub server's read-only mode.

The service account lasts 90 days. The GitHub tokens last as long as you set. Give them a short expiry and rotate them regularly.

{{< extlink href="https://docs.docker.com/ai/sandboxes/" >}}Docker Sandboxes{{< /extlink >}} can isolate the agent itself. 1Password's {{< extlink href="https://1password.com/blog/introducing-1password-credential-broker" >}}Credential Broker{{< /extlink >}} looks like a way to drop the service account token entirely. I haven't tried either yet. Claude Code also has its own {{< extlink href="https://code.claude.com/docs/en/sandboxing" >}}sandbox{{< /extlink >}} for the commands it runs through Bash. On WSL2 it uses bubblewrap. The sandbox doesn't break this setup, because MCP servers run outside it. It is off by default. Even when it is on, Bash can still read the token file until you add the file's path to `sandbox.filesystem.denyRead`.

---

Photo by {{< extlink href="https://unsplash.com/@nknezevic?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText" >}}Nikola Knezevic{{< /extlink >}} on {{< extlink href="https://unsplash.com/photos/a-dark-tunnel-with-an-open-door-leading-to-a-grassy-field-Q3JcLtECTtE?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText" >}}Unsplash{{< /extlink >}}
