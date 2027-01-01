<p align="center">
  <img src="https://raw.githubusercontent.com/Pi-in-Go/pig-typesafe/main/assets/card.webp" alt="pig-typesafe — PiG Piglet" width="100%">
</p>

# pig-typesafe

[![CI](https://github.com/Pi-in-Go/pig-typesafe/actions/workflows/ci.yml/badge.svg)](https://github.com/Pi-in-Go/pig-typesafe/actions/workflows/ci.yml)

Standalone [PiG](https://github.com/Pi-in-Go/PiG) Piglet for batched TypeSafe (Jev) judgments: the `typesafe_evaluate` tool, the `/typesafe` command and the result renderers, ported to Go from [pi-typesafe](https://github.com/DevMortimer/pi-typesafe). The tool stays off until the operator runs `/typesafe enable` and confirms the notice (or sets `PI_TYPESAFE_ENABLED=1`).

Built for `PiG 0.9.6` against `Pi-in-Go/PiG` commit `6815f23d4601e255972e07a11c15347d7f618311`.

## Build

Requires Go 1.27+ and a `pig` binary.

```sh
PIG_HOME="$(mktemp -d)" PIG_SOURCE_ROOT=<pig git checkout> \
  pig piglet build piglets/pig-typesafe/piglet.yaml --format binary --targets <os>/<arch> --out ./pig-typesafe
./pig-typesafe --version
```

Or validate the manifest before building:

```sh
pig piglet validate piglets/pig-typesafe/piglet.yaml
```

## Layout

```text
piglets/pig-typesafe/   Piglet manifest selecting the pinned TypeSafe packages from Pi-in-Go/pigpen
```

## License

Licensed under [MIT](LICENSE).
