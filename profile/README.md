# Reflet

A creative-first, high-performance 2D UI and vector graphics engine written in modern C++ (C++20 / C++23 / C++26) on top of BGFX, FreeType, and msdfgen.

- **Zero-alloc warm frames** — predictable steady-state rendering and input routing guarded by `SCOPED_ZERO_ALLOC_GUARD()`.
- **Zero-external-CLI / zero-external-kit core** — the core engine builds and passes tests cleanly on its own; optional design kits, packaging, and CLI tools live in dedicated repositories.
- **Modular ecosystem** — reusable, engine-agnostic format libraries (`fpak`, `fmts`), dynamic kit registry, design kits, and RFC 8032 Ed25519-signed OTA patching.

## Repositories

| Repository | Purpose |
| --- | --- |
| [`reflet`](https://github.com/reflet-cpp/reflet) | Core engine (`base`, `graphics`, `ui`, `windowing`, `integration`, 8 built-in kits) |
| [`fpak`](https://github.com/reflet-cpp/fpak) | Pure header-only `.fpak` archive library (CRC-32, FIPS 180-4 SHA-256/HMAC, RFC 8032 Ed25519, `OverlayStack`) |
| [`fmts`](https://github.com/reflet-cpp/fmts) | Pure header-only `.fmts` v1 MTSDF font atlas reader & serializer |
| [`reflet-cli`](https://github.com/reflet-cpp/reflet-cli) | Native C++23 developer CLI (`doctor`, `setup`, `create`, `build`, `pack`, `font`, `assets`, `kit`, `release`, `patch`) |
| [`reflet-registry`](https://github.com/reflet-cpp/reflet-registry) | Official kit catalog (`kits.json` Schema v1) consumed by `reflet kit list` / `update` |
| [`reflet-material`](https://github.com/reflet-cpp/reflet-material) | Material 2, Material 3 & Expressive design system kit (`Reflet::Kit::Material`) |
| [`reflet-cupertino`](https://github.com/reflet-cpp/reflet-cupertino) | Apple Cupertino & Liquid Glass design system kit (`Reflet::Kit::Cupertino`) |
| [`reflet-ota`](https://github.com/reflet-cpp/reflet-ota) | Shorebird-style contract-driven OTA runtime with A/B rollback & Ed25519 verification (`Reflet::Kit::Ota`) |

## Dependency Resolution Cascade

Both the core engine and `reflet-cli` use a conflict-free 4-tier cascade with `if(NOT TARGET ...)` guards:

1. Explicit CMake override (`REFLET_FPAK_DIR`, `REFLET_FMTS_DIR`, `REFLET_KIT_*_DIR`)
2. Initialized git submodule (`third_party/<lib>/` or `reflet_kits/<kit>/`)
3. Local sibling checkout (`../<repo>`)
4. `find_package(... CONFIG QUIET)` → `FetchContent` (disabled with `-DREFLET_OFFLINE=ON`)

## License

Apache License 2.0
