# dasap

I wrote dasap after the third time whitespace health in YAML documents broke a release; it is one TypeScript file.

dasap - whitespace health for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

The short version: a document can hold several streams separated by ---. Also, tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dasap sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
dasap [note] document #1: a document can hold several streams separated by ---
dasap [note] document #2: tabs are not allowed for indentation, only spaces
dasap [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
dasap [note] document #4: anchors and aliases can expand exponentially (the billion la
dasap [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
dasap [note] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
dasap [repair] document #7: a document can hold several streams separated by ---
dasap [repair] document #8: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
