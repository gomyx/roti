# womat

womat is a TypeScript utility that inspects measured quantities for pound rating issues and returns a precise exit code.

womat - pound rating for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx womat sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
womat [note] quantity #1: dimensionless ratios still need a stated base to compare
womat [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
womat [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
womat [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
womat [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
womat [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
womat [repair] quantity #7: dimensionless ratios still need a stated base to compare
womat [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
womat [note] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
