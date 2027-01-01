<p align="center">
  <img src="https://raw.githubusercontent.com/Pi-in-Go/pig-typesafe/main/assets/card.webp" alt="pig-typesafe — PiG Piglet" width="100%">
</p>

# pig-typesafe

Batched TypeSafe (Jev) judgments for the agent, as a Go Piglet: the `typesafe_evaluate` tool, the `/typesafe` command (login,
consent, status, sample test, playground) and the result renderers, from the Package
[`pi-typesafe`](https://github.com/Pi-in-Go/pigpen/tree/main/components/pi-typesafe/README.md) (a port of [pi-typesafe](https://github.com/DevMortimer/pi-typesafe) by Ryan Gapac).

## Off by default, and where content goes

Selecting this Piglet does not turn anything on. The tool refuses every call until the operator runs `/typesafe enable` and
confirms the notice (or sets `PI_TYPESAFE_ENABLED=1` for a headless run). **Submitted state and questions go to `api.typesafe.ai`
and may incur charges**, unless the **own-model backend** is selected (`PI_TYPESAFE_BACKEND=ownmodel`, or `/typesafe backend
ownmodel`): then they go to the provider of the model PiG is configured with, and nothing goes to TypeSafe. Do not submit secrets.

## What it selects

| Resource | From | Role |
|---|---|---|
| Extension `pi-typesafe` (Go, fused) | Package `pi-typesafe` | The tool, the command, the renderers. |
| (libraries) | Packages `pi-typesafe-api`, `typesafe` | Imported by the extension; they carry no extension of their own. |

Built-in tools stay at PiG's defaults; discovery of ambient extensions and Skills is off.

## Run from a checkout

```sh
pig piglet validate piglets/pig-typesafe/piglet.yaml
pig --piglet piglets/pig-typesafe/piglet.yaml
PIG_SOURCE_ROOT=<git checkout of the PiG source> \
  pig piglet build piglets/pig-typesafe/piglet.yaml --format binary --targets <os>/<arch> --out ./pig-typesafe
```

Isolate the run (temporary `HOME`, `PIG_HOME`, `PIG_CODING_AGENT_DIR`) unless you want your own PiG state.
