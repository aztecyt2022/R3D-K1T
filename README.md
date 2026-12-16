<div align="center">

<img src="docs/icon.png" width="140" alt="R3D K1T icon">

# R3D K1T

**PS4 mod loader and homebrew utility — the successor to R3D AC1D.**

[![Latest release](https://img.shields.io/github/v/release/aztecyt2022/R3D-K1T?label=latest&color=00c2d1)](https://github.com/aztecyt2022/R3D-K1T/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/aztecyt2022/R3D-K1T/total?color=00c2d1)](https://github.com/aztecyt2022/R3D-K1T/releases)

</div>

---

## Download

Grab the latest package from the [**Releases**](https://github.com/aztecyt2022/R3D-K1T/releases) tab.

| Version | File | Size | SHA-256 |
| --- | --- | --- | --- |
| **V2.24** | [`R3D_K1T_V2.24.pkg`](https://github.com/aztecyt2022/R3D-K1T/releases/download/v2.24/R3D_K1T_V2.24.pkg) | 195 MiB | `d6cc8d6c2b872246ced64544fd01947dc26b9d1f3ec4fd9d6945754a9beea669` |

Verify the download before installing:

```sh
sha256sum R3D_K1T_V2.24.pkg
# expect: d6cc8d6c2b872246ced64544fd01947dc26b9d1f3ec4fd9d6945754a9beea669
```

Install the PKG on a jailbroken PS4 the way you install any homebrew package.

---

## Screenshots

> Interface concepts carrying the predecessor **R3D AC1D** branding. They show the UI lineage K1T builds on and are not verified console screenshots.

| Mod Manager | Theme Selector |
| --- | --- |
| ![Mod Manager](docs/mod-manager.png) | ![Theme Selector](docs/theme-selector.png) |

---

## Changelog

### V2.24 — Verify or replace an existing package
- A package already in `/data/pkg` used to stop the download with "already exists". It is now checked against the release SHA-256: an exact match is reported as already downloaded.
- A different or incomplete file is replaced by **atomic rename only after the new download verifies**, so a failed download never removes the existing file.
- Added `test_hb_existing.cpp`; messages now name the FILES / HOMEBREW tabs.

### V2.23 — 32 download streams, param.sfo version fix
- Downloads use up to **32 streams** (GitHub serves ~2 MiB/s per stream; measured 8 → 6.2 MiB/s, 32 → 13.8 MiB/s on gigabit).
- `param.sfo` now rebuilds when `installer/version.h` changes, and `make clean` removes it (the old clean path was wrong).

### V2.22 — Downloader, tests, version and safety fixes
- **Downloader:** up to 8 streams (down from 72) with single-stream fallback, ~14 MB network memory instead of ~126 MB, a rate limiter that sleeps instead of polling, and log `fsync` only for errors and final results.
- **Tests:** updated 12 stale tests, added `test_v222_fixes.cpp` and `run_tests.sh` / `make test` (58 passing).
- Version is set once in `installer/version.h`.
- Failed GTA installs roll back companion files they created; install errors keep the real `errno`; key GoldHEN / app folders are protected in Files.
- **Cleanup:** clang-format, named screen IDs, filename aliases in the Target table, old release notes moved to `docs/history`.

> Earlier release notes (V2.21 and before) live in the project's `docs/history`.

---

## Status

Recent changes (V2.22–V2.24: download reliability, protected FILES folders, package verify/replace) have passed build and structural checks but are **not yet independently verified on a physical console**. Report issues on the [issue tracker](https://github.com/aztecyt2022/R3D-K1T/issues).

---

*Not affiliated with Sony Interactive Entertainment or any game publisher. For use on consoles you own, with homebrew you are authorized to run.*
