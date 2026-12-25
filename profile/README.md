# Welcome to Reflet

Reflet is a creative-coding 2D UI and vector graphics engine in modern C++ — built for expressive visual interfaces, GPU post-processing, and predictable real-time performance across desktop, mobile, and embedded targets.

## Repositories

- **[`reflet`](https://github.com/reflet-cpp/reflet)** — Core 2D UI & vector graphics engine (Canvas, SDF/MTSDF, render nodes, VFX, compute, animation, windowing, and built-in kits).
- **[`reflet-material`](https://github.com/reflet-cpp/reflet-material)** — Material 2, Material 3 & Expressive design system kit with HCT dynamic color and variable icons/fonts.
- **[`reflet-cupertino`](https://github.com/reflet-cpp/reflet-cupertino)** — Apple Cupertino & Liquid Glass design system kit.
- **[`reflet-ota`](https://github.com/reflet-cpp/reflet-ota)** — Contract-driven OTA updates with A/B rollback, Zstd/LZMA delta patching, and Ed25519 signature verification.
- **[`reflet-ota-server`](https://github.com/reflet-cpp/reflet-ota-server)** — Self-hostable TypeScript/Bun OTA patch server with Ed25519 verification, staged rollouts, and GitHub Releases storage.
- **[`reflet-cli`](https://github.com/reflet-cpp/reflet-cli)** — Developer CLI for scaffolding, asset stripping, font baking, bundling, and OTA patch releases.
- **[`reflet-registry`](https://github.com/reflet-cpp/reflet-registry)** — Official kit catalog powering `reflet kit`.

## About the Reflet engine

Reflet combines developer ergonomics with low-level GPU control on top of BGFX, FreeType, and msdfgen — compiling cleanly under C++20, C++23, and C++26 with precompiled offline shaders and zero runtime shader compilation.

```cpp
canvas.color("#12151f"_color)
    .shadow({0.0f, 12.0f}, 28.0f, "#00000055"_color)
    .roundedRect(bounds, 20.0f)
    .color("#ffffff"_color)
    .text("Reflet", font, bounds, Alignment::Center);
```

### Highlights

- **Creative coding & fluent `Canvas`** — chain SDF shapes, gradients, shadows, custom shaders, clipping, and text directly into batched GPU draws without temporary allocations.
- **Render nodes & GPU post-processing** — composable render passes, Dual Kawase / Frosted / Gaussian blur, bloom, glass & morph materials, tone mapping, CAS sharpening, and temporal upsampling.
- **Crisp SDF & MTSDF graphics** — corner-symmetry SDF fast paths, variable-font MTSDF atlases, CPU scissor/frustum culling, damage-rect pruning, and cached static subtrees for steady-state rendering.
- **Motion & physics** — spring animations, smooth transitions, gesture & focus routing, and retained `Frame` hierarchies built for interactive tools and visual apps.
- **Modular design kits & cross-platform reach** — link only what you use (`Material`, `Cupertino`, `VFX`, `Compute`, `Platform`, `OTA`). Run standalone windows or attach directly to existing host applications across Linux, Windows, macOS, Android, and WebAssembly.

## License

Apache License 2.0
