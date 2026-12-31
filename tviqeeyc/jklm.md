# mozal

mozal checks YAML documents for dash glance problems and prints a short, stable report you can diff in CI.

mozal - dash glance for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx mozal sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
mozal [pass] document #1: tabs are not allowed for indentation, only spaces
mozal [pass] document #2: the Norway problem: unquoted NO, off and y become booleans u
mozal [note] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
mozal [note] document #4: a document can hold several streams separated by ---
mozal [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
mozal [note] document #6: anchors and aliases can expand exponentially (the billion la
mozal [repair] document #7: tabs are not allowed for indentation, only spaces
mozal [repair] document #8: the Norway problem: unquoted NO, off and y become booleans u
mozal [note] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

mozal only handles dash glance for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
