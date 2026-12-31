# dubul

I wrote dubul after the third time northing measure in geographic coordinates broke a release; it is one Python file.

dubul - northing measure for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

Background. Polygons that cross the antimeridian need special handling. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m dubul sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
dubul [repair] point #1: polygons that cross the antimeridian need special handling
dubul [pass] point #2: degrees-minutes-seconds strings use several symbol conventio
dubul [pass] point #3: ring winding order matters in GeoJSON RFC 7946
dubul [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
dubul [repair] point #5: distance on a sphere is not Euclidean; haversine is the usua
dubul [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
dubul [pass] point #7: polygons that cross the antimeridian need special handling
dubul [pass] point #8: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

dubul only handles northing measure for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
