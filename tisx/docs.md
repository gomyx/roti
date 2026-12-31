# kokiz

kokiz exists because newton ranking on measured quantities kept going wrong in our scripts.

kokiz - newton ranking for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

It is easy to assume this is solved. It is not: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, while US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx kokiz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare.

## Sample output

```
kokiz [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
kokiz [note] quantity #2: US customary and imperial gallons differ by about 20 percent
kokiz [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
kokiz [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
kokiz [note] quantity #5: floating-point rounding makes repeated unit conversion drift
kokiz [pass] quantity #6: dimensionless ratios still need a stated base to compare
kokiz [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
kokiz [note] quantity #8: US customary and imperial gallons differ by about 20 percent
kokiz [repair] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kokiz only handles newton ranking for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
