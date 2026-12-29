<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/reflet-cpp/.github/main/profile/assets/reflet-wordmark-dark.svg" />
    <img src="https://raw.githubusercontent.com/reflet-cpp/.github/main/profile/assets/reflet-wordmark-light.svg" width="230" height="70" alt="Reflet" />
  </picture>
</p>

[![C++20/23/26/29](https://img.shields.io/badge/C%2B%2B-20%2F23%2F26%2F29-blue.svg)](https://en.cppreference.com/w/cpp/26)
[![Platforms](https://img.shields.io/badge/Platforms-Linux%20%7C%20Windows%20%7C%20macOS%20%7C%20Android%20%7C%20Web-lightgrey.svg)](https://github.com/reflet-cpp/reflet)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/reflet-cpp/.github/blob/main/LICENSE)

Cross-platform 2D UI and vector graphics engine in modern C++ (C++20/23/26/29), built on bgfx, FreeType, and msdfgen for desktop, mobile, web, and embedded targets.

## Engine

| Repository | Description |
| --- | --- |
| [`reflet`](https://github.com/reflet-cpp/reflet) | Core 2D UI and vector graphics engine (`Canvas`, `Frame`, SDF/MTSDF, compute pipelines, windowing, host attaching) plus built-in `Foundation`, `Interaction`, `Diagnostics`, and `Compute` kits. |

## Compiler, CLI & Registry

| Repository | Description |
| --- | --- |
| [`reflet-buildtools`](https://github.com/reflet-cpp/reflet-buildtools) | Cross-platform C++23 developer CLI (`reflet`) and offline build compiler (`refletc`) for shaders, MSDF `.fmts` baking, image atlases, LZ4/Zstd/LZMA `.fpak` bundles, OTA patches, companion binaries (`bin/shaderc`, `bin/msdf-atlas-gen`), and Draft 2020-12 JSON Schemas (`schemas/`). |
| [`reflet-registry`](https://github.com/reflet-cpp/reflet-registry) | Official kit and toolchain catalogs (`kits.json`, `toolchains.json`) and validating JSON Schemas powering `reflet kit` and `reflet setup`. |

## UI & Design System Kits

| Repository | Target | Description |
| --- | --- | --- |
| [`reflet-standard`](https://github.com/reflet-cpp/reflet-standard) | `Reflet::Kit::Standard` | Default UI controls, containers, menus, tables, virtual lists, charts, and alpha transitions. |
| [`reflet-material`](https://github.com/reflet-cpp/reflet-material) | `Reflet::Kit::Material` | Material 2, Material 3, and Expressive design systems with HCT dynamic color and Material Symbols icons. |
| [`reflet-cupertino`](https://github.com/reflet-cpp/reflet-cupertino) | `Reflet::Kit::Cupertino` | Apple Cupertino and Liquid Glass design system profiles (`iOS`, `iPadOS`, `macOS`). |

## Graphics, Media & OTA Kits

| Repository | Target | Description |
| --- | --- | --- |
| [`reflet-vfx`](https://github.com/reflet-cpp/reflet-vfx) | `Reflet::Kit::Vfx` | Dual Kawase, Frosted, Gaussian, Box, and progressive blur, bloom, glass/morph materials, CAS sharpening, tone mapping, and temporal pipelines. |
| [`reflet-media`](https://github.com/reflet-cpp/reflet-media) | `Reflet::Kit::Media` | Animated GIF, QOI, and TinyVG binary vector decoders. |
| [`reflet-ota`](https://github.com/reflet-cpp/reflet-ota) | `Reflet::Kit::Ota` | Contract-driven OTA runtime with A/B rollback, LZ4/Zstd/LZMA delta decoding, pluggable transports, and Ed25519 verification. |

## Libraries & Services

| Repository | Description |
| --- | --- |
| [`fpak`](https://github.com/reflet-cpp/fpak) | Header-only C++20/23/26 `.fpak` v1 archive library (built-in LZ4, optional Zstd/LZMA, binary delta, CRC-32, SHA-256/HMAC, Ed25519, `OverlayStack`). |
| [`fmts`](https://github.com/reflet-cpp/fmts) | Header-only C++20/23/26 `.fmts` v1 MTSDF font atlas reader and serializer. |
| [`reflet-ota-server`](https://github.com/reflet-cpp/reflet-ota-server) | Self-hostable TypeScript/Bun OTA patch server with Ed25519 verification, staged rollouts, and GitHub Releases storage. |

## Quick taste

```cpp
canvas.color("#12151f"_color)
    .shadow({0.0f, 12.0f}, 28.0f, "#00000055"_color)
    .roundedRect(bounds, 20.0f)
    .color("#ffffff"_color)
    .text("Reflet", font, bounds, Alignment::Center);
```

Scaffold a cross-platform app and connect kits with `reflet`:

```bash
reflet create my_app --kits standard,vfx --kit-source github --platforms desktop
cd my_app
reflet kit add material --source github
reflet build --preset release
```

## Highlights

- **Fluent `Canvas` and retained `Frame` hierarchy** — chain SDF shapes, gradients, shadows, clipping, custom shaders, and text into batched GPU draws without steady-state allocations.
- **Offline `refletc` pipeline** — precompiled shaders, depfile-tracked parallel batching, LZ4 compression, external JSON manifests, and stripped release names (`REFLET_ENABLE_ASSET_NAMES`).
- **Self-registering modular kits** — link only the kits you need; external kits register their own CMake options, tests, and benchmarks without coupling the core engine.
- **Cross-platform runtime** — run standalone windows or attach directly to existing host applications across Linux, Windows, macOS, Android, and WebAssembly.

## License

Organization repositories are licensed under Apache License 2.0 unless a repository's `LICENSE` states otherwise (for example, PolyForm Small Business License 1.0.0).
