# casaf

casaf checks DNS records for cnamechain scorecard problems and prints a short, stable report you can diff in CI.

casaf - cnamechain scorecard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx casaf sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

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
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
casaf [repair] record #1: a CNAME cannot coexist with other records at the same name
casaf [repair] record #2: trailing dots make a name absolute; without one it may be co
casaf [note] record #3: TXT records longer than 255 bytes are split into several str
casaf [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
casaf [pass] record #5: wildcard records do not match names that exist with other ty
casaf [repair] record #6: TTLs are cached by resolvers, so lowering one takes effect o
casaf [pass] record #7: a CNAME cannot coexist with other records at the same name
casaf [pass] record #8: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

casaf only handles cnamechain scorecard for DNS records. Anything else is left to other tools.
