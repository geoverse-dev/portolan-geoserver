# Development

The project uses `uv`. The package metadata and lock file pin the published
`portolan-python==1.0.0rc6` wheel. A checkout does not depend on a sibling
repository.

## Setup

```bash
make setup
```

Run this from the `portolan-geoserver` repository root.

## Test and check

```bash
make test
make lint
make typecheck
make check
```

`make check` runs lint, type checking, and the test suite. Tests use mocked or
empty GeoServer clients, so they do not require a running GeoServer.

The standard checks therefore verify the released dependency:

```bash
uv sync --extra dev --locked
uv run --no-sync ruff check .
uv run --no-sync mypy
uv run --no-sync pytest
```

To test an unreleased SDK change explicitly, replace only the active
environment installation:

```bash
uv pip install --editable ../portolan-python
uv run --no-sync pytest
```

Run `uv sync --extra dev --locked` again to restore the released dependency.

## Build

```bash
make build
```

The build target creates source and wheel distributions in `dist/`.

## Clean local artifacts

```bash
make clean
```

This removes local build, cache, and coverage directories.
