# Welcome to Reflet

Reflet is a creative-coding 2D UI and vector graphics engine in modern C++ — built for expressive visual interfaces, GPU post-processing, and predictable real-time performance across desktop, mobile, and embedded targets.

## What makes Reflet different

- **Creative coding & fluent Canvas** — chain SDF shapes, gradients, shadows, custom shaders, clipping, and text directly into batched GPU draws.
- **Render nodes & visual effects** — composable render passes, Dual Kawase / Frosted / Gaussian blur, bloom, glass & morph materials, tone mapping, CAS sharpening, and temporal upsampling.
- **Crisp vector typography** — offline and runtime MTSDF text atlases with variable fonts and subpixel clarity at any scale.
- **Real-time performance** — corner-symmetry SDF fast paths, CPU culling, damage-rect pruning, spring animations, cached static subtrees, and precompiled shaders on BGFX.
- **Modular kits** — link only what you use: design systems (`Material`, `Cupertino`), VFX, compute, media, platform shell, and signed OTA updates.

## Repositories

- **[`reflet`](https://github.com/reflet-cpp/reflet)** — Core 2D UI & vector graphics engine (Canvas, SDF/MTSDF, render nodes, VFX, compute, animation, windowing, and built-in kits).
- **[`reflet-material`](https://github.com/reflet-cpp/reflet-material)** — Material 2, Material 3 & Expressive design system kit with HCT dynamic color and variable icons/fonts.
- **[`reflet-cupertino`](https://github.com/reflet-cpp/reflet-cupertino)** — Apple Cupertino & Liquid Glass design system kit.
- **[`reflet-ota`](https://github.com/reflet-cpp/reflet-ota)** — Contract-driven OTA updates with A/B rollback and Ed25519 signature verification.
- **[`reflet-cli`](https://github.com/reflet-cpp/reflet-cli)** — Developer CLI for scaffolding, asset stripping, font baking, bundling, and OTA patch releases.
- **[`reflet-registry`](https://github.com/reflet-cpp/reflet-registry)** — Official kit catalog powering `reflet kit`.
- **[`fpak`](https://github.com/reflet-cpp/fpak)** — Standalone header-only `.fpak` archive library (CRC-32, SHA-256/HMAC, Ed25519, layered overlays).
- **[`fmts`](https://github.com/reflet-cpp/fmts)** — Standalone header-only `.fmts` MTSDF font atlas reader and writer.

## License

Apache License 2.0
