# wonuk

wonuk checks Dockerfiles for seccomp quota problems and prints a short, stable report you can diff in CI.

wonuk - seccomp quota for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wonuk sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
wonuk [pass] instruction #1: a .dockerignore file controls what reaches the build context
wonuk [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
wonuk [repair] instruction #3: build arguments declared before FROM are only visible to FRO
wonuk [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
wonuk [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
wonuk [pass] instruction #6: the latest tag is mutable and breaks reproducible builds
wonuk [repair] instruction #7: a .dockerignore file controls what reaches the build context
wonuk [repair] instruction #8: each RUN line creates a layer, so cleanup in a later line do
wonuk [repair] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
