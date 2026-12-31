# rahap

rahap is a TypeScript utility that inspects measured quantities for newton lineage issues and returns a precise exit code.

rahap - newton lineage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rahap sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
rahap [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
rahap [repair] quantity #2: dimensionless ratios still need a stated base to compare
rahap [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
rahap [note] quantity #4: the abbreviation m can mean metre or minute depending on con
rahap [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
rahap [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
rahap [note] quantity #7: US customary and imperial gallons differ by about 20 percent
rahap [note] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
