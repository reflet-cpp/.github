<p align="right">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/reflet-cpp/.github/main/profile/assets/reflet-title-dark.svg" />
    <img align="left" src="https://raw.githubusercontent.com/reflet-cpp/.github/main/profile/assets/reflet-title-light.svg" width="175" height="84" alt="Reflet" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/reflet-cpp/.github/main/profile/assets/reflet-mark-dark.svg" />
    <img src="https://raw.githubusercontent.com/reflet-cpp/.github/main/profile/assets/reflet-mark-light.svg" width="66" height="84" alt="Reflet logo" />
  </picture>
</p>

Reflet is an open-source C++ UI framework and 2D graphics engine for crafting expressive, GPU-accelerated applications across desktop, mobile, web, and embedded devices from one codebase.

## Get started with Reflet!

Start with our [getting started guide](https://github.com/reflet-cpp/reflet/blob/main/reflet_docs/guides/en/getting-started/get-started.md) for both the lightweight CMake + `refletc` setup and the full `reflet` CLI.

To browse all guides, see the [documentation index](https://github.com/reflet-cpp/reflet/blob/main/reflet_docs/guides/en/index.md).

## Get involved!

🍧 Come build with us! Start with our [contributing guide](https://github.com/reflet-cpp/.github/blob/main/CONTRIBUTING.md) and [security policy](https://github.com/reflet-cpp/.github/blob/main/SECURITY.md).

## Repositories

### Framework & samples

- [reflet](https://github.com/reflet-cpp/reflet): the core C++ UI framework and 2D graphics engine (`Canvas`, retained `Frame` tree, SDF/MTSDF, compute pipelines, windowing, host attaching, and built-in kits). Start here.
- [samples](https://github.com/reflet-cpp/samples): standalone example apps and demos (full showcase, Material studio, Cupertino gallery, VFX morph, `.fpak` bundles, Linux overlay hook, and cross-platform CLI showcase).

### Toolchain & registry

- [reflet-buildtools](https://github.com/reflet-cpp/reflet-buildtools): native C++23 CLI (`reflet`) and lightweight standalone compiler (`refletc`) for shaders, fonts, assets, icons, `.fpak` bundles, and OTA patches, plus prebuilt `bin/` host tools (`shaderc`, `msdf-atlas-gen`) and JSON `schemas/`.
- [reflet-registry](https://github.com/reflet-cpp/reflet-registry): official kit and toolchain catalogs (`kits.json`, `toolchains.json`) powering `reflet kit` and `reflet setup`.

### Official kits

- [reflet-standard](https://github.com/reflet-cpp/reflet-standard): default cross-platform UI controls, containers, menus, tables, virtual lists, charts, and transitions.
- [reflet-material](https://github.com/reflet-cpp/reflet-material): Material 2, Material 3, and Expressive design system kit with HCT dynamic color and Material Symbols.
- [reflet-cupertino](https://github.com/reflet-cpp/reflet-cupertino): Apple Cupertino and Liquid Glass design system kit for iOS, iPadOS, and macOS profiles.
- [reflet-vfx](https://github.com/reflet-cpp/reflet-vfx): GPU visual effects, backdrop compositing, Dual Kawase / Frosted / Gaussian / progressive blur, bloom, glass and morph materials, CAS sharpening, and tone mapping.
- [reflet-media](https://github.com/reflet-cpp/reflet-media): animated GIF, QOI, and TinyVG image and vector decoders.
- [reflet-ota](https://github.com/reflet-cpp/reflet-ota): contract-driven OTA patch runtime with A/B rollback, LZ4/Zstd/LZMA deltas, and Ed25519 verification.

### Libraries & services

- [fpak](https://github.com/reflet-cpp/fpak): header-only `.fpak` v1 archive library (built-in LZ4, optional Zstd/LZMA compression & binary delta, CRC-32, SHA-256/HMAC, Ed25519, `OverlayStack`).
- [fmts](https://github.com/reflet-cpp/fmts): header-only `.fmts` v1 MTSDF font atlas reader and serializer.
- [reflet-ota-server](https://github.com/reflet-cpp/reflet-ota-server): self-hostable TypeScript/Bun OTA patch server with Ed25519 verification and staged rollouts.
