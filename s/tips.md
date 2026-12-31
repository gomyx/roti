# gunan

gunan is a Python utility that inspects TOML files for tablearr measure issues and returns a precise exit code.

gunan - tablearr measure for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gunan sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings.

## Sample output

```
gunan [note] table #1: a table cannot be defined twice, even with the same keys
gunan [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
gunan [note] table #3: dotted keys and table headers can define the same table in c
gunan [note] table #4: local date-times carry no offset and are easy to misread as 
gunan [repair] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
gunan [repair] table #6: integers are 64-bit, so larger values must be strings
gunan [repair] table #7: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

gunan only handles tablearr measure for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
