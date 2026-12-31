# didom

didom is a TypeScript utility that inspects DNS records for servfail roster issues and returns a precise exit code.

didom - servfail roster for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

The short version: SPF allows at most 10 DNS lookups during evaluation. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx didom sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:gomyx/roti
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name.

## Sample output

```
didom [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
didom [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
didom [note] record #3: TXT records longer than 255 bytes are split into several str
didom [repair] record #4: wildcard records do not match names that exist with other ty
didom [note] record #5: trailing dots make a name absolute; without one it may be co
didom [note] record #6: a CNAME cannot coexist with other records at the same name
didom [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
didom [repair] record #8: TTLs are cached by resolvers, so lowering one takes effect o
didom [repair] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

didom only handles servfail roster for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
