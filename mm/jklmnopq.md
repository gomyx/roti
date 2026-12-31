# juxac

juxac is a TypeScript utility that inspects measured quantities for baud review issues and returns a precise exit code.

juxac - baud review for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Running it

```sh
npx juxac sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
juxac [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
juxac [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
juxac [pass] quantity #3: dimensionless ratios still need a stated base to compare
juxac [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
juxac [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

juxac only handles baud review for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
