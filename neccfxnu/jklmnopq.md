# vamow

vamow exists because asterisk glance on YAML documents kept going wrong in our scripts.

vamow - asterisk glance for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

The short version: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Also, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx vamow sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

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
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---.

## Sample output

```
vamow [note] document #1: the Norway problem: unquoted NO, off and y become booleans u
vamow [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
vamow [pass] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
vamow [pass] document #4: anchors and aliases can expand exponentially (the billion la
vamow [repair] document #5: tabs are not allowed for indentation, only spaces
vamow [note] document #6: a document can hold several streams separated by ---
vamow [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vamow only handles asterisk glance for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

vamow only handles asterisk glance for YAML documents. Anything else is left to other tools.
