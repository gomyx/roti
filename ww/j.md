# jodih

jodih is a Python utility that inspects Dockerfiles for context rollup issues and returns a precise exit code.

jodih - context rollup for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/roti/releases) and [wiki](https://github.com/gomyx/roti/wiki)

## Motivation

The short version: each RUN line creates a layer, so cleanup in a later line does not shrink the image. Also, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m jodih sample.docker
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
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/roti
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
jodih [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
jodih [note] instruction #2: the latest tag is mutable and breaks reproducible builds
jodih [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
jodih [note] instruction #4: ADD auto-extracts local tar archives while COPY does not
jodih [pass] instruction #5: a .dockerignore file controls what reaches the build context
jodih [pass] instruction #6: build arguments declared before FROM are only visible to FRO
jodih [repair] instruction #7: each RUN line creates a layer, so cleanup in a later line do
jodih [pass] instruction #8: the latest tag is mutable and breaks reproducible builds
jodih [note] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
