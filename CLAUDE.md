# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repo packages Capstone 6.0.0-Alpha10 as a Python package named `capstone6pwndbg` (renamed from the upstream `capstone` to avoid conflicts), intended for use by the [pwndbg](https://github.com/pwndbg/pwndbg) debugger. It is currently published to PyPI as **7.0.0** — see "Versioning" below.

The actual Capstone source lives in the `capstone/` git submodule — do not modify it directly. The only root-level files that matter here are:
- `python-rename.patch` — renames the Python package from `capstone` to `capstone6pwndbg` in the submodule's `setup.py`
- `.github/workflows/publish.yml` — builds and publishes wheels to PyPI

## Build

```bash
git submodule update --init --recursive
cd ./capstone && git apply ../python-rename.patch && cd ..
uv build --out-dir dist ./capstone/bindings/python
```

## Versioning

The published PyPI version is **decoupled** from the upstream Capstone version. Upstream only ships pre-releases (`6.0.0-AlphaN`), which pip treats as pre-releases and skips by default, so we publish plain stable majors instead — one new major per upstream release we package:

| capstone submodule tag | published PyPI version |
| ---------------------- | ---------------------- |
| `6.0.0-Alpha10`        | `7.0.0`                |
| `6.0.0-Alpha11`        | `8.0.0`                |
| `6.0.0-Alpha12`        | `9.0.0`                |

The version is hardcoded in `python-rename.patch` as a `VERSION = '7.0.0'` override in `bindings/python/setup.py`, placed right after the block that parses `pkgconfig.mk`.

Do **not** change `PKG_MAJOR` in `pkgconfig.mk` to achieve this. `setup.py` also derives the versioned library filename from it (`libcapstone.{PKG_MAJOR}.dylib` / `libcapstone.so.{PKG_MAJOR}`), and the C library's SOVERSION comes from CMake (`PROJECT_VERSION`, defaulting to `6.0.0`), not from `pkgconfig.mk`. Bumping `PKG_MAJOR` would make the build look for `libcapstone.7.*` and fail.

## CI / Release

Releases are triggered by pushing a `v*` tag. The workflow (`.github/workflows/publish.yml`) uses `cibuildwheel 3.3.1` to build binary wheels for Linux (x86_64, aarch64), macOS (x86_64, arm64), and publishes via `twine` with PyPI trusted publishing (OIDC). A separate `sdist` job builds and publishes a source distribution.

## Architecture

This repo has no source code of its own. Its only purpose is:
1. Pin the `capstone` submodule to a specific version.
2. Apply `python-rename.patch` to rename the published package.
3. Drive CI to build and publish wheels to PyPI.

## Bumping the Capstone version

1. Fetch new tags in the submodule and check out the new tag:
   ```bash
   cd capstone
   git fetch --tags
   git checkout <new-tag>   # e.g. 6.0.0-Alpha11
   cd ..
   ```

2. Verify the patch still applies cleanly:
   ```bash
   git apply --check python-rename.patch
   ```
   If it fails, update `python-rename.patch` accordingly (regenerate the affected hunks with `git diff`).

3. Stage and commit the changes in the root repo:
   ```bash
   git add capstone python-rename.patch
   git commit -m "Bump capstone to <new-tag>"
   ```

4. Bump the `VERSION = '<major>.0.0'` override in `python-rename.patch` by one major (see "Versioning").

5. Update the version strings in `CLAUDE.md` (Overview + Versioning table).

6. Push a `v*` tag matching the **published** version (not the upstream tag) to trigger CI and publish to PyPI:
   ```bash
   git tag v<published-version>   # e.g. v8.0.0
   git push origin main --tags
   ```
   The tag is only a CI trigger — the actual published version comes from the patch, not the tag.