# movur

movur is a TypeScript utility that inspects DNS records for delegation rollup issues and returns a precise exit code.

movur - delegation rollup for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

It is easy to assume this is solved. It is not: TXT records longer than 255 bytes are split into several strings, while a CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx movur sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
movur [pass] record #1: TXT records longer than 255 bytes are split into several str
movur [repair] record #2: a CNAME cannot coexist with other records at the same name
movur [repair] record #3: SPF allows at most 10 DNS lookups during evaluation
movur [pass] record #4: wildcard records do not match names that exist with other ty
movur [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
movur [repair] record #6: trailing dots make a name absolute; without one it may be co
movur [note] record #7: TXT records longer than 255 bytes are split into several str
movur [repair] record #8: a CNAME cannot coexist with other records at the same name
movur [repair] record #9: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
