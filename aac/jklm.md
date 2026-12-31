# romiw

romiw exists because aliases rollup on YAML documents kept going wrong in our scripts.

romiw - aliases rollup for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

It is easy to assume this is solved. It is not: anchors and aliases can expand exponentially (the billion laughs pattern), while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx romiw sample.yaml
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |

## What it catches

- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces.

## Sample output

```
romiw [pass] document #1: anchors and aliases can expand exponentially (the billion la
romiw [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
romiw [note] document #3: a document can hold several streams separated by ---
romiw [note] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
romiw [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
romiw [pass] document #6: tabs are not allowed for indentation, only spaces
romiw [note] document #7: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
