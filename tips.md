# qewek

qewek exists because bearing sanity on geographic coordinates kept going wrong in our scripts.

qewek - bearing sanity for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

The short version: distance on a sphere is not Euclidean; haversine is the usual approximation. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m qewek sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
qewek [pass] point #1: distance on a sphere is not Euclidean; haversine is the usua
qewek [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
qewek [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
qewek [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
qewek [repair] point #5: polygons that cross the antimeridian need special handling
qewek [repair] point #6: ring winding order matters in GeoJSON RFC 7946
qewek [note] point #7: distance on a sphere is not Euclidean; haversine is the usua
qewek [note] point #8: WGS84 and web mercator coordinates look alike but are not in
qewek [note] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qewek only handles bearing sanity for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
