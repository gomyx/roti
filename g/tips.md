# zaqow

zaqow checks color values for whitepoint listing problems and prints a short, stable report you can diff in CI.

zaqow - whitepoint listing for color values, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zaqow sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
zaqow [repair] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
zaqow [note] color #2: alpha may be written as 0-1 or as a percentage
zaqow [repair] color #3: named CSS colors differ slightly from X11 names with the sam
zaqow [pass] color #4: sRGB values are gamma-encoded, so averaging them darkens the
zaqow [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
zaqow [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
zaqow [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zaqow only handles whitepoint listing for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
