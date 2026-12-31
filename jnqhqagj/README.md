# nowur

nowur checks email addresses and headers for listid recap problems and prints a short, stable report you can diff in CI.

nowur - listid recap for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m nowur sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters.

## Sample output

```
nowur [note] address #1: the local part is case-sensitive by spec but almost never in
nowur [repair] address #2: a valid syntax says nothing about whether the mailbox exists
nowur [pass] address #3: display names with commas must be quoted
nowur [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
nowur [pass] address #5: plus addressing (user+tag) is supported by many providers bu
nowur [pass] address #6: header lines must be folded under 998 characters
nowur [repair] address #7: the local part is case-sensitive by spec but almost never in
nowur [repair] address #8: a valid syntax says nothing about whether the mailbox exists
nowur [repair] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

nowur only handles listid recap for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
