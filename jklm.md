# xozoj

xozoj checks geographic coordinates for waypoint scorecard problems and prints a short, stable report you can diff in CI.

xozoj - waypoint scorecard for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

It is easy to assume this is solved. It is not: degrees-minutes-seconds strings use several symbol conventions, while WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m xozoj sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
xozoj [note] point #1: degrees-minutes-seconds strings use several symbol conventio
xozoj [note] point #2: WGS84 and web mercator coordinates look alike but are not in
xozoj [repair] point #3: polygons that cross the antimeridian need special handling
xozoj [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
xozoj [repair] point #5: GeoJSON puts longitude before latitude, the reverse of most 
xozoj [repair] point #6: ring winding order matters in GeoJSON RFC 7946
xozoj [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xozoj only handles waypoint scorecard for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

xozoj only handles waypoint scorecard for geographic coordinates. Anything else is left to other tools.
