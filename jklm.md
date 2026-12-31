# kamuf

I wrote kamuf after the third time swap quota in geographic coordinates broke a release; it is one Python file.

kamuf - swap quota for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m kamuf sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Polygons that cross the antimeridian need special handling.
- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
kamuf [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
kamuf [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
kamuf [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
kamuf [repair] point #4: polygons that cross the antimeridian need special handling
kamuf [pass] point #5: ring winding order matters in GeoJSON RFC 7946
kamuf [note] point #6: degrees-minutes-seconds strings use several symbol conventio
kamuf [repair] point #7: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kamuf only handles swap quota for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
