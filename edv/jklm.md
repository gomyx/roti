# sojit

sojit checks measured quantities for dram assay problems and prints a short, stable report you can diff in CI.

sojit - dram assay for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx sojit sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
sojit [pass] quantity #1: dimensionless ratios still need a stated base to compare
sojit [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
sojit [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
sojit [note] quantity #4: floating-point rounding makes repeated unit conversion drift
sojit [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
sojit [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

sojit only handles dram assay for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
