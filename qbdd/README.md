# lubig

lubig checks URLs for loopback lineage problems and prints a short, stable report you can diff in CI.

lubig - loopback lineage for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lubig sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
lubig [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
lubig [pass] URL #2: internationalized domain names are compared in punycode form
lubig [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
lubig [note] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
lubig [repair] URL #5: query parameter order is not significant to most servers but
lubig [note] URL #6: percent-encoding is case-insensitive in hex digits but many 
lubig [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
lubig [note] URL #8: internationalized domain names are compared in punycode form
lubig [note] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
