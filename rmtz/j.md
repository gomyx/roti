# tewof

tewof checks color values for srgb review problems and prints a short, stable report you can diff in CI.

tewof - srgb review for color values, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m tewof sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
tewof [note] color #1: named CSS colors differ slightly from X11 names with the sam
tewof [note] color #2: sRGB values are gamma-encoded, so averaging them darkens the
tewof [pass] color #3: WCAG contrast uses relative luminance, not perceived lightne
tewof [pass] color #4: alpha may be written as 0-1 or as a percentage
tewof [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
tewof [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
tewof [repair] color #7: named CSS colors differ slightly from X11 names with the sam
tewof [pass] color #8: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tewof only handles srgb review for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
