# mubul

mubul checks DNS records for resolver metrics problems and prints a short, stable report you can diff in CI.

mubul - resolver metrics for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mubul sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, a CNAME cannot coexist with other records at the same name.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
mubul [pass] record #1: wildcard records do not match names that exist with other ty
mubul [repair] record #2: a CNAME cannot coexist with other records at the same name
mubul [note] record #3: SPF allows at most 10 DNS lookups during evaluation
mubul [note] record #4: trailing dots make a name absolute; without one it may be co
mubul [note] record #5: TXT records longer than 255 bytes are split into several str
mubul [note] record #6: TTLs are cached by resolvers, so lowering one takes effect o
mubul [note] record #7: wildcard records do not match names that exist with other ty
mubul [pass] record #8: a CNAME cannot coexist with other records at the same name
mubul [repair] record #9: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
