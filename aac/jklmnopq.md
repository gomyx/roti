# cocud

cocud checks email addresses and headers for honeypot sweep problems and prints a short, stable report you can diff in CI.

cocud - honeypot sweep for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, header lines must be folded under 998 characters.

## Running it

```sh
python -m cocud sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
cocud [pass] address #1: the local part is case-sensitive by spec but almost never in
cocud [pass] address #2: header lines must be folded under 998 characters
cocud [repair] address #3: plus addressing (user+tag) is supported by many providers bu
cocud [repair] address #4: a valid syntax says nothing about whether the mailbox exists
cocud [pass] address #5: display names with commas must be quoted
cocud [note] address #6: internationalized addresses need SMTPUTF8 support end to end
cocud [repair] address #7: the local part is case-sensitive by spec but almost never in
cocud [repair] address #8: header lines must be folded under 998 characters
cocud [pass] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

cocud only handles honeypot sweep for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
