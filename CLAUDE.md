# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repo packages Capstone 6.0.0-Alpha10 as a Python package named `capstone6pwndbg` (renamed from the upstream `capstone` to avoid conflicts), intended for use by the [pwndbg](https://github.com/pwndbg/pwndbg) debugger. It is currently published to PyPI as **8.0.0** — see "Versioning" below.

The actual Capstone source lives in the `capstone/` git submodule — do not modify it directly. The only root-level files that matter here are:
- `python-rename.patch` — renames the Python package from `capstone` to `capstone6pwndbg` in the submodule's `setup.py`
- `.github/workflows/publish.yml` — builds and publishes wheels to PyPI

## Build

```bash
git submodule update --init --recursive
cd ./capstone && git apply ../python-rename.patch && cd ..
rm -rf capstone/bindings/python/src            # see note below
uv build --out-dir dist ./capstone/bindings/python
```

Requires `cmake` on PATH. On a Nix machine: prefix with `nix shell nixpkgs#cmake nixpkgs#gnumake --command`.

The `rm -rf src` is not optional on a second run. Upstream's `setup.py` sets
`BUILD_DIR = SRC_DIR if os.path.exists(SRC_DIR) else '../..'`, and its `copy_sources()`
starts with `shutil.rmtree("src/")` — so once a previous build has created `src/`, the next
sdist build deletes its own source directory and dies with
`No such file or directory: .../bindings/python/src/arch`. CI is unaffected (fresh checkouts).

Note that `capstone6pwndbg.__version__` reports the *Capstone* version (`6.0.0`, derived from
`CS_VERSION_*` in `__init__.py`), not the published package version (`8.0.0`, visible via
`importlib.metadata.version`). This is intended — see "Versioning".

## Versioning

The published PyPI version is **decoupled** from the upstream Capstone version. Upstream only ships pre-releases (`6.0.0-AlphaN`), which pip treats as pre-releases and skips by default, so we publish plain stable majors instead — one new major per upstream release we package:

| capstone submodule tag | published PyPI version |
| ---------------------- | ---------------------- |
| `6.0.0-Alpha10`        | `8.0.0`                |
| `6.0.0-Alpha11`        | `9.0.0`                |
| `6.0.0-Alpha12`        | `10.0.0`               |

The version is hardcoded in `python-rename.patch` as a `VERSION = '8.0.0'` override in `bindings/python/setup.py`, placed right after the block that parses `pkgconfig.mk`.

### Why the override lives in `setup.py` and not in `pkgconfig.mk`

Upstream keeps two independent, unsynchronised version sources:

- `pkgconfig.mk` (`PKG_MAJOR`/`PKG_MINOR`/`PKG_EXTRA`/`PKG_TAG`) — read by the `Makefile` and by `bindings/python/setup.py`
- a hardcoded `"6.0.0"` literal in `CMakeLists.txt` (overridable with `-DPROJECT_VERSION`, which upstream's own release workflow feeds from the git tag) — drives the CMake `SOVERSION`

`setup.py` builds via CMake and never passes `-DPROJECT_VERSION`, so the shared library always comes out as SOVERSION 6 (`libcapstone.so.6` / `libcapstone.6.dylib`) regardless of the submodule tag. `setup.py` then derives the filename it looks for from `PKG_MAJOR`. So bumping `PKG_MAJOR` alone desyncs the two: the build produces `.so.6` while `setup.py` looks for `.so.7`.

That is fixable (add `-DPROJECT_VERSION` to `cmake_args` in the patch), but pointless: `setup.py` copies the versioned library into the wheel under the *unversioned* name `libcapstone.so` / `libcapstone.dylib`, which is what ctypes loads — the versioned name is a throwaway build artifact. And a bumped SOVERSION would contradict `CS_API_MAJOR 6` in `capstone.h`, which is what `cs_version()` reports.

Hence: touch only `VERSION` in `setup.py`, leave the whole C layer alone. `PKG_TAG` is likewise left at whatever upstream ships — after the override it has no remaining consumer.

## CI / Release

Releases are triggered by pushing a `v*` tag. The workflow (`.github/workflows/publish.yml`) uses `cibuildwheel 3.3.1` to build binary wheels for Linux (x86_64, aarch64, riscv64), macOS (x86_64, arm64), and publishes via `twine` with PyPI trusted publishing (OIDC). A separate `sdist` job builds and publishes a source distribution.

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

4. Bump the `VERSION = '<major>.0.0'` override in `python-rename.patch` by one major (see "Versioning"). CI fails the release if this does not match the pushed tag.

5. Update the version strings in `CLAUDE.md` (Overview + Versioning table).

6. Push a `v*` tag matching the **published** version (not the upstream tag) to trigger CI and publish to PyPI:
   ```bash
   git tag v<published-version>   # e.g. v8.0.0
   git push origin main --tags
   ```
   The tag is only a CI trigger — the actual published version comes from the patch, not the tag.