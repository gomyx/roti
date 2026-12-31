# fuduz

fuduz exists because aki baseline on TLS certificates kept going wrong in our scripts.

fuduz - aki baseline for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

Background. Public certificate lifetimes are capped and keep getting shorter. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m fuduz sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
fuduz [repair] certificate #1: public certificate lifetimes are capped and keep getting sho
fuduz [note] certificate #2: clock skew on a client makes a fresh certificate look not-ye
fuduz [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
fuduz [repair] certificate #4: intermediate certificates must be sent by the server; client
fuduz [repair] certificate #5: PEM bundles can hold certificates in any order, but servers 
fuduz [repair] certificate #6: wildcards cover exactly one label, not sub-subdomains
fuduz [note] certificate #7: public certificate lifetimes are capped and keep getting sho
fuduz [pass] certificate #8: clock skew on a client makes a fresh certificate look not-ye
fuduz [repair] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
