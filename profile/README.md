# Welcome to the Reflet organization

Reflet is a creative-first 2D UI and vector graphics engine written in modern C++ (C++20 / C++23 / C++26) on top of BGFX, FreeType, and msdfgen — focused on zero-allocation warm frames, SDF/MTSDF rendering, and modular kits.

## Get started

The **core engine is intentionally zero-external-CLI and zero-external-kits**: it builds and passes core tests on its own, while optional design kits, format libraries, and CLI tooling live in dedicated repositories.

Dependencies resolve through a conflict-free 4-tier cascade (`if(NOT TARGET ...)`):

1. Explicit CMake override (`REFLET_FPAK_DIR`, `REFLET_FMTS_DIR`, `REFLET_KIT_*_DIR`)
2. Initialized git submodule (`third_party/<lib>/` or `reflet_kits/<kit>/`)
3. Local sibling checkout (`../<repo>`)
4. `find_package(... CONFIG QUIET)` → `FetchContent` (disabled with `-DREFLET_OFFLINE=ON`)

## Repositories

The Reflet ecosystem spans the following repositories:

- **[`reflet`](https://github.com/reflet-cpp/reflet)** — Core 2D UI & vector graphics engine (`base`, `graphics`, `ui`, `windowing`, `integration`, and 8 built-in kits).
- **[`reflet-cli`](https://github.com/reflet-cpp/reflet-cli)** — Native C++23 developer CLI (`doctor`, `setup`, `create`, `build`, `pack`, `font`, `assets`, `kit`, `release`, `patch`).
- **[`reflet-registry`](https://github.com/reflet-cpp/reflet-registry)** — Official kit catalog (`kits.json` Schema v1) consumed by `reflet kit list` / `update`.
- **[`fpak`](https://github.com/reflet-cpp/fpak)** — Pure header-only `.fpak` archive library (CRC-32, FIPS 180-4 SHA-256/HMAC, RFC 8032 Ed25519, `OverlayStack`).
- **[`fmts`](https://github.com/reflet-cpp/fmts)** — Pure header-only `.fmts` v1 MTSDF font atlas reader & serializer.
- **[`reflet-material`](https://github.com/reflet-cpp/reflet-material)** — Material 2, Material 3 & Expressive design system kit (`Reflet::Kit::Material`).
- **[`reflet-cupertino`](https://github.com/reflet-cpp/reflet-cupertino)** — Apple Cupertino & Liquid Glass design system kit (`Reflet::Kit::Cupertino`).
- **[`reflet-ota`](https://github.com/reflet-cpp/reflet-ota)** — Contract-driven OTA runtime with A/B rollback & Ed25519 verification (`Reflet::Kit::Ota`).

## License

Apache License 2.0
