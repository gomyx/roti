# rateq

rateq checks Dockerfiles for restart findings problems and prints a short, stable report you can diff in CI.

rateq - restart findings for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m rateq sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
rateq [repair] instruction #1: build arguments declared before FROM are only visible to FRO
rateq [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
rateq [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
rateq [repair] instruction #4: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

rateq only handles restart findings for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
