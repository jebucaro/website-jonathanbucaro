---
title: 'MCP no es la única respuesta: CLI + Skills vs MCP para agentes de IA en .NET'
linkTitle: 'CLI + Skills vs MCP'
slug: 'mcp-no-es-la-unica-respuesta'
subtitle: 'Mi charla en .NET Conf GT 2026: una librería .NET con dos enfoques, un CLI con un skill y un servidor MCP, comparados con el mismo agente y las mismas preguntas.'
description: 'Cuándo vale la pena un servidor MCP y cuándo un CLI con skills lo hace mejor, usando el tipo de cambio del Banco de Guatemala como laboratorio. De mi charla en .NET Conf GT 2026.'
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
    venue: 'En línea, transmisión en vivo por YouTube'
    location: 'Guatemala'
    endDate: '2026-12-05T10:15:00-06:00'
    language: 'es'
    repo: 'jebucaro/banguat'
---

{{< gallery >}}
{{< gallery-image src="images/netconf-gt-2026.png" alt="Tarjeta de speaker de .NET Conf GT 2026 de Jonathan Búcaro, Senior Software Engineer en HTEC, con el título de la charla CLI + Skills vs MCP para agentes de IA en .NET." >}}
{{< /gallery >}}

El Banco de Guatemala (Banguat) publica su tipo de cambio por SOAP. La respuesta es XML dentro de XML, con nombres de campo en español como `compra` y `venta`, y funciona bien. No quieres que un agente lo arme a mano en cada llamada.

Por eso lo usé como laboratorio en la charla que di en la {{< extlink href="https://www.meetup.com/techcommunitygt/events/317026280/" >}}.NET Conf GT 2026{{< /extlink >}}, el 5 de diciembre. Fue un evento gratuito y en línea, organizado por Tech Community GT y con {{< extlink href="https://www.meetup.com/members/296084042/" >}}Geovani de L.{{< /extlink >}} y {{< extlink href="https://www.meetup.com/members/303522304/" >}}Carlos L.{{< /extlink >}} como anfitriones. Envolví el servicio en una librería .NET y la expuse de dos maneras, que llamo enfoques: un CLI con un skill y un servidor MCP. Luego le hice las mismas preguntas al mismo agente con cada enfoque y comparé qué pasó. Este artículo es la versión escrita de la charla. Tiene el código y los números de mi ensayo.

Antes di una charla parecida en AWS Community Day Guatemala, donde la pregunta era cómo convertir un script en una herramienta que un agente pueda usar. Las cuatro partes de un skill están en [el artículo de esa charla](/es/work/clis-ai-native-con-skills/), así que aquí solo las repaso. Aquí la pregunta es otra. Si puedes construir cualquiera de los dos enfoques, ¿cuál conviene?

## Cada herramienta tiene un costo

Cada herramienta que le expones a un agente se paga tres veces.

- **Contexto.** El agente lee descripciones, instrucciones y respuestas, y todo eso consume tokens.
- **Complejidad.** Más piezas que instalar, configurar y asegurar.
- **Mantenimiento.** Cada enfoque nuevo se versiona, se prueba y se opera, y la vas a seguir operando el año que viene.

La charla giró alrededor de una pregunta que sale de esa lista. En mi escenario, ¿qué forma de exponer esta herramienta cuesta menos y funciona mejor?

No creo que un enfoque le gane al otro. Al final de este artículo vas a ver qué tan pequeña es la distancia, y qué diferencias sí quedan.

## El laboratorio: Banguat

Este es un extracto de la respuesta del servicio, tomado de los fixtures de pruebas del repo. La forma es la real:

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

Armar el envelope SOAP, llamar al servicio, interpretar las fechas y guardar la respuesta en caché es trabajo que conviene hacer una sola vez. Eso hice, en una librería llamada `Banguat.ExchangeRates`, y todo lo demás se apoya en ella.

## Una librería, dos enfoques

```text
Banguat (SOAP)
  └── Banguat.ExchangeRates     # librería .NET 11: SOAP, parsing, caché, tracing
        ├── Cli + skill         # enfoque 1: tu terminal, personas y agentes
        ├── McpServer           # enfoque 2: stdio (local) o HTTP (remoto)
        └── Api (REST)          # existe, pero esta charla no la compara
```

La librería tiene una clase sencilla por caso de uso: `GetRate`, `GetRateHistory` y `ListCurrencies`. Cada una tiene un `ExecuteAsync` que devuelve un `Result` y no lanza excepciones para los fallos esperados. Un solo cliente SOAP se encarga del HTTP, la caché y el tracing. No hay mediator ni reflection, y las tres clases se registran con una línea explícita cada una.

Los tres adaptadores de arriba (CLI, servidor MCP y API REST) son livianos. Cada uno llama a `ExecuteAsync` y decide cómo mostrar un fallo a quien lo recibe:

| Adaptador    | Si sale bien                             | Si falla                                                 |
| ------------ | ---------------------------------------- | -------------------------------------------------------- |
| API REST     | `200` con la respuesta en JSON           | `ProblemDetails` con el código de estado que corresponde |
| Servidor MCP | La respuesta como resultado del tool     | Una `McpException` con el mensaje del error              |
| CLI          | `rich`, `toon` o `json`, según quién lee | Líneas `error:` y `help:`, exit code `1` o `2`           |

Así se ve en el endpoint REST:

```csharp
Result<GetRate.Response> result = await getRate.ExecuteAsync(currency, cancellationToken);
return result.IsFailure ? result.Error.ToProblem() : TypedResults.Ok(result.Value);
```

y en el tool de MCP:

```csharp
Result<GetRateHistory.Response> result =
    await getRateHistory.ExecuteAsync(currency, since, from, to, cancellationToken);

if (result.IsFailure)
{
    throw CurrencyArgument.ToException(result.Error);
}

return result.Value;
```

La librería no depende de códigos HTTP ni de exit codes. Gracias a eso, el segundo enfoque costó poco. No hubo que copiar lógica de negocio, solo traducir los resultados a lo que espera cada cliente.

## El primer enfoque: un CLI con un skill

Un skill es un `SKILL.md` que le dice al agente cuándo usar una herramienta y cómo. Las cuatro partes vienen de la {{< extlink href="https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf?hsLang=en" >}}guía de Anthropic para construir skills{{< /extlink >}}, y las explico con detalle en [ese artículo](/es/work/clis-ai-native-con-skills/). Esta es la versión corta, con lo que cambió para Banguat:

{{< checklist title="Los cuatro pilares" >}}

1. Haz que el CLI sea determinista: los valores fijos se vuelven flags, y los errores y exit codes son claros.
2. Define el trigger: la `description` dice qué hace la herramienta, cuándo usarla y las palabras que diría un usuario.
3. Muéstrale el camino: comandos, reglas de uso y los casos que el agente no puede saber por su cuenta.
4. Empaquétalo en un `SKILL.md` y pruébalo.

{{< /checklist >}}

El primero trata de la herramienta y los otros tres del skill. Estas son las partes que fueron distintas esta vez.

### `--help` dice cómo, el skill dice cuándo

Si el CLI ya tiene `--help`, ¿para qué un skill? Porque `--help` dice cómo: los comandos, los flags, las fechas `yyyy-MM-dd`, el límite de 366 días. El límite cuenta la primera y la última fecha, así que entre una y otra hay 365 días como máximo. El agente lee todo eso solo después de haber decidido usar la herramienta. El skill es el que dice cuándo. El agente no lee tu código para escoger una herramienta. Lee tu `description`:

```yaml
description: Use this skill whenever a task needs a Guatemalan Quetzal (GTQ) exchange rate - today's buy/sell rate, historical rates over a date range, or the list of currencies Banguat (Guatemala's central bank) publishes rates for. Trigger on any mention of Banguat, Quetzal, GTQ, Guatemala's central bank, or a currency conversion/lookup involving Guatemala, even if the user doesn't name this CLI or say "exchange rate" explicitly.
```

Eso sigue la fórmula que da la guía de Anthropic: qué hace, cuándo usarla y las palabras que diría un usuario. La guía también pide menos de 1024 caracteres y sin `<` ni `>`. Si un skill se activa donde no debe, agrega en qué casos no usarlo.

### Un formato de salida pensado para quien lo lee

El mismo CLI tiene dos lectores, y no quise escoger uno. En una terminal imprime un dashboard de Spectre (`rich`). Cuando la salida se captura, que es lo que pasa cuando la ejecuta un agente, imprime [TOON](https://github.com/toon-format/toon-dotnet), un formato compacto que declara las columnas una sola vez. `-o json` queda para los scripts.

```text
currency: 2
currencyAlias: USD
count: 7
history[7]{date,buy,sell}:
  2026-11-30,7.64661,7.64661
  2026-12-01,7.64909,7.64909
  ...
```

El skill le indica al agente que no seleccione el formato (a menos que necesite ejecutar un script). Ejecuta el mismo comando en tu terminal y luego pásalo por `cat`. Vas a ver que el formato cambia.

### Errores que enseñan

El error es parte de la interfaz. Dice qué pasó y qué hacer después, para que el agente se corrija solo:

```text
$ banguat-exchangerates-cli rate --currency usb
error: "Unknown currency 'usb'. Did you mean: USD?"
help: currencies

$ banguat-exchangerates-cli rate --format json
error: Unknown flag --format for 'rate'.
help: "Use --output instead of --format. ..."
```

Los dos salen por stdout, con exit code `2` cuando hay que corregir la entrada y `1` cuando la solicitud no se pudo completar. Es a propósito, y distinto a la costumbre de Unix. El agente lee un solo flujo, y `stderr` queda para diagnóstico, solo cuando `BANGUAT_DEBUG` está definida.

### Documenta lo que el agente no puede saber por su cuenta

Este fue el pilar que le dio más valor al skill. Son cosas que no se pueden deducir desde afuera, y yo las sabía solo porque me habían fallado:

| Situación                              | Qué debe hacer el agente                               |
| -------------------------------------- | ------------------------------------------------------ |
| No hay tipo de cambio publicado hoy    | Revisar que exista `date`                              |
| Rango vacío: `count: 0`, exit code `0` | Un exit `0` puede venir vacío, así que revisar `count` |
| Filas con fecha posterior a hoy        | Revisar `date` antes de decir "hoy"                    |
| Más de 366 días                        | Una llamada por año y luego unir los resultados        |
| Los códigos no son ISO 4217            | Nunca adivinar uno                                     |

Banguat puede publicar el tipo de cambio con días de adelanto. Sin la tercera premisa, un agente tomaría el último resultado de un historial como el tipo de cambio de hoy.

### Un error en mi propio skill

En un ensayo, el skill decía que `buy` y `sell` eran tipos de cambio contra el quetzal. Pedí el euro y el CLI respondió `buy: 1.0834`. Un euro no cuesta 1.08 quetzales. Banguat publica el euro como dólares por euro, y el servicio no lo dice en ningún lado.

Esa vez el agente se dio cuenta. Revisó los archivos, leyó el valor como dólares por euro y convirtió con el tipo de cambio del dólar. No había garantía de que lo notara la próxima vez, así que arreglé los dos skills, el del CLI y el del servidor MCP:

| Moneda                  | `buy` / `sell` significan |
| ----------------------- | ------------------------- |
| USD                     | Quetzales por 1 dólar     |
| EUR, GBP, XDR           | Dólares por 1 unidad      |
| Otras monedas cotizadas | Unidades por 1 dólar      |

{{< callout note >}}
Salvo el dólar, inferí en qué dirección se cotiza cada moneda por el tamaño de los tipos de cambio publicados, porque Banguat no da la unidad. El skill lo dice, y le indica al agente que no diga una unidad para unas cuantas monedas antiguas o sin verificar.
{{< /callout >}}

Con el arreglo, la misma pregunta devolvió unos Q8.29 por euro, marcados como cálculo.

### Instalación y pruebas

El skill viene dentro del CLI, así que instalarlo no requiere el repo:

```bash
banguat-exchangerates-cli skill install --scope local   # ./.claude/skills
banguat-exchangerates-cli skill install --scope user    # ~/.claude/skills
```

El comando también genera un archivo `known-currencies.md` junto al skill, a partir del mismo catálogo que usa el CLI para `--currency`. Así los alias que lee el agente no pueden quedar desfasados respecto a los que acepta la herramienta. El skill espera que el ejecutable `banguat-exchangerates-cli` esté en tu `PATH`.

Un skill está listo cuando lo probaste. Estas son las preguntas que le hago:

1. **¿Se activa?** Con peticiones obvias, parafraseadas y sin relación.
2. **¿Responde bien?** El repo tiene un `evals/evals.json` con verificaciones funcionales, por ejemplo "hizo al menos dos llamadas de historial, ninguna de más de 366 días".
3. **¿Ayuda?** La misma tarea, con y sin el skill.

## El segundo enfoque: MCP

MCP es un protocolo abierto. El servidor declara sus tools y el cliente las descubre. El mío tiene tres: `get_currencies`, `get_rate` y `get_rate_history`, y se ejecuta por `stdio` para uso local o por HTTP para uso remoto.

La misma guía tiene una analogía de cómo encajan los dos:

> MCP provee la cocina profesional: acceso a herramientas, ingredientes y equipo. Los skills proveen las recetas: instrucciones paso a paso para crear algo valioso.
>
> {{< extlink href="https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf?hsLang=en" >}}Anthropic{{< /extlink >}}

Mi servidor es la cocina. Las descripciones de sus tools ya dicen los parámetros, el límite de 366 días y que los códigos no son ISO. Dicen qué hace cada tool. No dicen cómo trabajar bien con ellos, y eso es la receta.

### El servidor trae su skill

Sin esa receta, la guía describe lo que le pasa a quien conecta un servidor MCP:

> Los usuarios conectan tu MCP pero no saben qué hacer después
>
> {{< extlink href="https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf?hsLang=en" >}}Anthropic{{< /extlink >}}

Skills over MCP llena ese hueco. Es una extensión, `io.modelcontextprotocol/skills`, que deja que el mismo servidor entregue su skill. No hay nada que instalar aparte, y se actualiza junto con el servidor. El cliente lo descubre con `skills/list` y lee sus archivos como recursos.

```text
1. skills/list       encuentra el skill, por ejemplo skill://.../SKILL.md
2. resources/read    lee sus archivos
```

En .NET es una línea más al registrar los tools:

```csharp
#pragma warning disable MCPEXP005 // The Skills extension is experimental.
return withTools.WithSkillsFromSubdirectories(Path.Combine(AppContext.BaseDirectory, "Skills"));
#pragma warning restore MCPEXP005
```

El skill del servidor no repite los parámetros. Agrega lo que las descripciones no dicen:

- Los alias no necesitan búsqueda: pasa `usd` o `eur` directo al tool.
- Un `get_rate` vacío significa que Banguat no ha publicado tipo de cambio ese día, no que la moneda esté mal.
- Un timeout de Banguat es temporal, así que reintenta con la misma moneda.
- La tabla de unidades de arriba.

Son los mismos cuatro pilares. Lo que cambia es quién entrega el skill.

{{< callout important >}}
Esto es nuevo, así que revisa su estado antes de depender de él. {{< extlink href="https://modelcontextprotocol.io/seps/2640-skills-extension" >}}SEP-2640{{< /extlink >}} ya es final, y Claude lo tiene {{< extlink href="https://claude.com/resources/articles/skills-over-mcp-tasks-and-more" >}}disponible de forma general{{< /extlink >}} desde el 18 de diciembre de 2026, activado por defecto en los planes Pro, Max y Ultra y desactivado por defecto en Team y Enterprise. El paquete de .NET sigue siendo experimental (`MCPEXP005`). En mi repo se necesita Claude Code 2.1.331 o superior, en una sesión interactiva. Si el skill no aparece en `/skills`, actualiza Claude Code.
{{< /callout >}}

## La demo

Hice las mismas tres preguntas con cada enfoque, con Claude Code y Claude Sonnet 5.5. Las escribí en inglés, tal cual:

1. What is the current exchange rate for USD in Guatemala?
2. How has the USD exchange rate changed in the last week?
3. What is the current exchange rate for EUR in Guatemala?

Para el CLI, instalé el skill en una carpeta vacía. Para MCP, levanté un servidor local por `stdio` que servía su propio skill, sin ningún skill del CLI cerca. Los dos agentes respondieron la tercera pregunta con unos Q8.29 por euro, marcados como calculados.

Estas son las dos sesiones de ese ensayo. Abre una llamada a un tool para ver qué ejecutó el agente y qué le devolvió. Esta es la sesión del CLI:

{{< agent-session "banguat-cli-demo" >}}

Y esta es la primera de mis dos ejecuciones con MCP. En la pregunta del euro, el agente vio que el valor era muy bajo para ser quetzales, y solo entonces leyó el skill del servidor:

{{< agent-session "banguat-mcp-demo" >}}

Estos son los números de mi ensayo del 4 de diciembre de 2026:

|                                       | CLI + skill               | MCP + skill                                           |
| ------------------------------------- | ------------------------- | ----------------------------------------------------- |
| Euro en quetzales                     | Unos Q8.29, calculado     | Unos Q8.29, calculado                                 |
| Tamaño del skill, antes de preguntar  | Unos 220 tokens           | Unos 170 tokens                                       |
| El agente leyó el skill               | Desde la primera pregunta | En 1 de 2 ejecuciones                                 |
| Contexto agregado por las 3 preguntas | 2,540 tokens              | 3,332 con el skill, 2,170 cuando el agente no lo leyó |

{{< callout warning >}}
Esto no es un benchmark. Es una ejecución con el CLI y dos con MCP, con un solo modelo y en un solo día. Medí las entradas del skill y de los tools con `/context`, y el contexto agregado con las transcripciones guardadas. No estoy diciendo que un enfoque ahorre tokens.
{{< /callout >}}

Esto es lo que saco de la comparación:

- **Los skills pesan casi lo mismo.** Unos 220 y 170 tokens antes de preguntar nada.
- **El skill del servidor se ofrece, pero el agente decide si lo lee.** En la segunda ejecución con MCP nunca lo leyó, y aun así acertó el euro razonando sobre los números y diciendo que la unidad era una inferencia. En la primera ejecución lo leyó solo después de que el valor se veía raro. No prometas que el skill se carga.
- **Los tools se cargan cuando se usan.** En Claude Code, `get_rate` pesó 121 tokens y `get_rate_history` 286, y `get_currencies` quedó disponible pero sin cargar. Esto depende del cliente, así que no lo des por hecho en otro.

El contexto que agregaron las tres preguntas quedó parecido en los dos. La diferencia entre los enfoques es pequeña.

## ¿Por dónde empiezo?

Los dos enfoques ya pueden enseñarle al agente a usar bien una herramienta. Dónde se ejecuta, cómo llega a la gente y quién controla el acceso siguen siendo distintos, así que escojo por escenario:

| Tu escenario                                         | Empieza con                 |
| ---------------------------------------------------- | --------------------------- |
| Herramienta local, equipo de desarrollo con terminal | CLI + skill                 |
| Personas o CI también la ejecutan a mano             | CLI + skill                 |
| Servicio remoto, nada que instalar                   | MCP + skill sobre MCP       |
| Usuarios finales, cliente sin shell                  | MCP + skill sobre MCP       |
| Control central de lo que puede hacer el agente      | MCP + skill sobre MCP       |
| Servicio público: clientes que no controlas          | MCP + skill sobre MCP       |
| Varios de estos                                      | Los dos, sobre una librería |

{{< callout note >}}
El inicio de sesión no es una fila a propósito. Un CLI también puede hacer login. MCP te da un flujo de autorización estándar que el cliente descubre solo, pero es opcional y aplica a HTTP, no a `stdio`. El servidor de la demo no tiene autenticación, así que toma esta tabla como guía, no como algo que mostré.
{{< /callout >}}

Si te aplican varios de estos casos, construye los dos enfoques sobre una sola librería. A mí empezar por el CLI me obligó a diseñar bien esa interfaz, y el servidor MCP salió barato después.

## Tu tarea para el lunes

Este artículo comparó dos enfoques: un CLI con un skill y un servidor MCP. Escoge uno para algo que ya tengas:

1. Escoge algo que tu equipo ya tenga y que un agente pueda usar: un script, un servicio interno o un reporte.
2. Anota quién lo usaría con un agente y dónde: tu propia terminal, un job de CI, usuarios finales sin shell o un servicio público.
3. Usa la tabla de arriba para decidir el enfoque y construye solo ese, lo más pequeño posible: un comando si es el CLI, o un tool si es MCP.
4. Hazlo determinista: todo valor que cambia (ambiente, fechas, formato de salida) es un parámetro, un flag en el CLI o un parámetro del tool en MCP, y los errores dicen qué hacer para corregirlos. Con los mismos parámetros, sale el mismo resultado.
5. Escribe el `SKILL.md` con lo que el agente no puede saber por su cuenta, por ejemplo qué significa una respuesta vacía o en qué unidad viene un valor. Abajo hay uno mínimo.
6. Hazle al agente las mismas tres preguntas con y sin el skill, y compara qué hace y cuánto contexto usa.

No necesitas un servidor nuevo ni un framework para empezar.

### Un SKILL.md mínimo

Un skill es una carpeta con un `SKILL.md` adentro. Ponlo en `./.claude/skills/tu-herramienta/` si es para un proyecto, o en `~/.claude/skills/tu-herramienta/` si lo quieres en todos. El `name` va en kebab-case y coincide con el nombre de la carpeta:

```markdown
---
name: tu-herramienta
description: Hace X para Y. Úsala cuando el usuario pida A, B o C, o mencione "palabra1" o "palabra2". NO la uses para Z.
---

# Tu herramienta

| Comando                                    | Propósito                           |
| ------------------------------------------ | ----------------------------------- |
| `tu-herramienta get --id <id>`             | Un registro                         |
| `tu-herramienta list --since <yyyy-MM-dd>` | Registros desde una fecha hasta hoy |

## Reglas de trabajo

- No toques el formato de salida. Agrega `-o json` solo cuando lo va a leer un script.
- Los fallos imprimen `error:` y `help:`. El exit code 2 significa que hay que corregir la entrada, el 1 que no se pudo completar. Haz lo que diga `help`.
- Un `list` vacío no es un error. Revisa `count`, no solo el exit code.
```

La `description` es el trigger (pilar 2). Dice qué hace la herramienta, cuándo usarla y las palabras que diría un usuario, en menos de 1024 caracteres y sin `<` ni `>`. La tabla y las reglas de trabajo le muestran el camino (pilar 3), y la última regla es de las cosas que el agente no puede saber por su cuenta. Si escogiste MCP, lista los tools en lugar de los comandos. El servidor puede servir el archivo, como en la sección "El servidor trae su skill". Si quieres más sobre triggers, ejemplos, troubleshooting y cómo un agente carga un skill por capas, [el artículo de AWS](/es/work/clis-ai-native-con-skills/) lo explica.

### Si no tienes una herramienta propia

Usa la mía. Clona el repo, compílalo y agrega el servidor MCP a Claude Code:

```bash
dotnet build Banguat.ExchangeRates.slnx
claude mcp add banguat -- dotnet run --no-build --project src/Banguat.ExchangeRates.McpServer -- --stdio
```

Luego hazle las tres preguntas de la demo. El enfoque del CLI necesita un paso más. Su skill llama a `banguat-exchangerates-cli`, así que ese ejecutable tiene que estar en tu `PATH` antes de ejecutar `skill install --scope local`. Con los dos enfoques listos, compáralos con `/context`.

{{< github repo="jebucaro/banguat" >}}

Volviendo a la pregunta del inicio, qué enfoque construir. Depende de dónde se ejecuta la herramienta y de quién la usa, y MCP no es la única respuesta. ¿Qué herramienta vas a exponer primero, y con cuál enfoque? Escríbeme en {{< extlink href="https://www.linkedin.com/in/jonathanbucaro/" >}}LinkedIn{{< /extlink >}} y cuéntame cómo te fue.

---

Gracias a Tech Community GT por organizar el evento, y a Geovani y Carlos por ser los anfitriones.
