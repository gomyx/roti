# cisul

cisul checks color values for harmony rollup problems and prints a short, stable report you can diff in CI.

cisul - harmony rollup for color values, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m cisul sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
cisul [repair] color #1: hex colors come in 3, 4, 6 and 8 digit forms
cisul [pass] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
cisul [pass] color #3: WCAG contrast uses relative luminance, not perceived lightne
cisul [pass] color #4: sRGB values are gamma-encoded, so averaging them darkens the
cisul [repair] color #5: named CSS colors differ slightly from X11 names with the sam
cisul [pass] color #6: alpha may be written as 0-1 or as a percentage
cisul [pass] color #7: hex colors come in 3, 4, 6 and 8 digit forms
cisul [pass] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
cisul [pass] color #9: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

cisul only handles harmony rollup for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
