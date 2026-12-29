<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/reflet-cpp/.github/main/profile/assets/reflet-wordmark-dark.svg" />
    <img src="https://raw.githubusercontent.com/reflet-cpp/.github/main/profile/assets/reflet-wordmark-light.svg" width="230" height="70" alt="Reflet" />
  </picture>
</p>

Reflet is a modern C++ (C++20/23/26/29) 2D UI and vector graphics engine for building natively compiled, cross-platform applications for desktop, mobile, web, and embedded devices from a single codebase — built on bgfx, FreeType, and msdfgen.

## Get started

To explore the engine and documentation, see [reflet](https://github.com/reflet-cpp/reflet) and the [documentation index](https://github.com/reflet-cpp/reflet/blob/main/reflet_docs/guides/en/index.md).

To scaffold a project, manage fonts/assets, or build cross-platform bundles, start with [reflet-buildtools](https://github.com/reflet-cpp/reflet-buildtools) and the [projects guide](https://github.com/reflet-cpp/reflet-buildtools/blob/main/docs/projects-and-platforms.md).

## Get involved

Contributions and bug reports are welcome — see the [contributing guide](https://github.com/reflet-cpp/.github/blob/main/CONTRIBUTING.md) and [security policy](https://github.com/reflet-cpp/.github/blob/main/SECURITY.md).

## Repositories

### Engine

- [reflet](https://github.com/reflet-cpp/reflet): core 2D UI and vector graphics engine (`Canvas`, retained `Frame` tree, SDF/MTSDF, compute pipelines, windowing, host attaching, and built-in `Foundation`, `Interaction`, `Diagnostics`, and `Compute` kits). Start here.

### Toolchain & registry

- [reflet-buildtools](https://github.com/reflet-cpp/reflet-buildtools): native C++23 developer CLI (`reflet`) and offline build compiler (`refletc`) for shaders, fonts, assets, icons, `.fpak` bundles, and OTA patches — also ships prebuilt `bin/` host tools (`shaderc`, `msdf-atlas-gen`) and JSON `schemas/`.
- [reflet-registry](https://github.com/reflet-cpp/reflet-registry): official kit and toolchain catalogs (`kits.json`, `toolchains.json`) powering `reflet kit` and `reflet setup`.

### Official kits

- [reflet-standard](https://github.com/reflet-cpp/reflet-standard): default cross-platform UI controls, containers, menus, tables, virtual lists, charts, and transitions.
- [reflet-material](https://github.com/reflet-cpp/reflet-material): Material 2, Material 3, and Expressive design system kit with HCT dynamic color and Material Symbols.
- [reflet-cupertino](https://github.com/reflet-cpp/reflet-cupertino): Apple Cupertino and Liquid Glass design system kit for iOS, iPadOS, and macOS profiles.
- [reflet-vfx](https://github.com/reflet-cpp/reflet-vfx): GPU visual effects, backdrop compositing, Dual Kawase / Frosted / Gaussian / progressive blur, bloom, glass and morph materials, CAS sharpening, and tone mapping.
- [reflet-media](https://github.com/reflet-cpp/reflet-media): animated GIF, QOI, and TinyVG image and vector decoders.
- [reflet-ota](https://github.com/reflet-cpp/reflet-ota): contract-driven over-the-air patch runtime with A/B rollback, LZ4/Zstd/LZMA delta decoding, and Ed25519 verification.

### Libraries & services

- [fpak](https://github.com/reflet-cpp/fpak): header-only C++20/23/26 `.fpak` v1 archive library with built-in LZ4, optional Zstd/LZMA compression and binary delta, CRC-32, SHA-256/HMAC, Ed25519, and `OverlayStack`.
- [fmts](https://github.com/reflet-cpp/fmts): header-only C++20/23/26 `.fmts` v1 MTSDF font atlas reader and serializer.
- [reflet-ota-server](https://github.com/reflet-cpp/reflet-ota-server): self-hostable TypeScript/Bun OTA patch server with Ed25519 verification, staged rollouts, and GitHub Releases storage.
