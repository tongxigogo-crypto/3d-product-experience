# 3D Product Experience (`v0.4.0`)

[![ci](https://github.com/tongxigogo-crypto/3d-product-experience/actions/workflows/ci.yml/badge.svg)](https://github.com/tongxigogo-crypto/3d-product-experience/actions/workflows/ci.yml)

**English** | [中文文档 (README.zh-CN.md)](README.zh-CN.md) | [Live 3-Fabric T-Shirt Sample](https://tongxigogo-crypto.github.io/3d-product-experience/showcase/tshirt-v2.html) | [Before / After Showcase Gallery](https://tongxigogo-crypto.github.io/3d-product-experience/showcase/) | [Contract Demo](https://tongxigogo-crypto.github.io/3d-product-experience/)

> **License: [CC BY-NC 4.0](LICENSE) — non-commercial only.**
> Reposting, translating, summarizing or rewriting this content requires **credit + a link back + a note of what you changed**. Commercial use, paid repackaging and platform resale are **not permitted** without written authorization.
> Full terms and the attribution checklist: **[NOTICE.md](NOTICE.md)**
>
> 中文：本项目**禁止商用**，转载/翻译/改写**必须署名并回链**。细则见 [NOTICE.md](NOTICE.md)。

An agent skill, physical production cookbook, and zero-dependency manifest validator for **Three.js / glTF / Blender** product experiences.

It stops an interactive viewer from silently drifting away from an approved product baseline, pairs **direct Three.js web authoring** with **AI 3D + local Blender (MCP & Headless CLI) refinement**, and turns `"looks fine to me"` into a checkable record.

```sh
p3d validate --file manifest.json --strict --strict-privacy
```

---

## Two Core Production Routes

Every 3D project chooses one of two production routes at kickoff—both governed by the same baseline-freeze, provenance separation, and browser visual-acceptance gates:

| Dimension | Route 1: Direct Three.js Web Creation | Route 2: AI 3D / Parametric Modeling → Local Blender (MCP + Headless CLI) → Studio Render & Web Delivery |
| --- | --- | --- |
| **How it is built** | Authored directly in Three.js in the browser (zero external 3D DCC software required) | Generate candidate base mesh via **Hunyuan3D / Tripo3D / parametric CAD** → inspect, clean up, and render inside **local Blender** → deliver clean `.glb`, studio renders, and interactive Web/Mini viewers |
| **Best for** | Procedural geometry, particle & holiday scenes, `InstancedMesh` assemblies, physics simulations, interactive configurators, and 9:16 portrait web video capture | Photorealistic e-commerce products (apparel, garments, wine bottles, glassware, extruded WPC profiles) requiring organic drape, bleed-free dual-sided artwork, multi-material swaps, and Cycles stills/turntables |
| **Tooling stack** | Online multi-CDN `importmap` **or** offline `esbuild` IIFE single-file HTML (`file://` safe), `ACESFilmic`, `HalfFloat` `EffectComposer`, `RoomEnvironment` IBL | **Live Blender MCP** (`get_scene_info` + viewport `look`) + deterministic **Headless Blender CLI** (`--factory-startup --python-exit-code 1`) + Cycles / OptiX / Three.js |
| **Core recipes** | [`references/threejs-cinematic-single-file-recipe.md`](references/threejs-cinematic-single-file-recipe.md)<br>[`references/single-file-bundle-guide.md`](references/single-file-bundle-guide.md)<br>[`references/state-engine-architecture.md`](references/state-engine-architecture.md) | [`references/blender-mcp-and-headless-workflow.md`](references/blender-mcp-and-headless-workflow.md)<br>[`references/image-to-3d-pipeline.md`](references/image-to-3d-pipeline.md)<br>[`references/fabric-apparel-recipe.md`](references/fabric-apparel-recipe.md) |

```text
Route 1 (Direct Three.js Web Creation):
  Visual Spec / Math Rules
    ──► Three.js Scene (Procedural / InstancedMesh / ACESFilmic + High-Threshold Bloom + IBL)
    ──► Desktop & 9:16 Portrait QA (Console 0 errors + ResizeObserver + __CAPTURE__(t))
    ──► Standalone Single-File HTML or Recorded Short Video

Route 2 (AI 3D Base Mesh → Local Blender MCP & Headless CLI → Studio Render & Web/Mini Delivery):
  Product Photos / Prompt
    ──► Hunyuan3D / Tripo3D / Parametric Base Mesh (Raw high-poly / fragmented GLB)
    ──► Local Blender Dual-Track:
          • Live MCP: inspect framing, lights, materials & viewport renders interactively
          • Headless CLI (--factory-startup --python-exit-code 1):
            Watertight VOXEL remesh → 3-slot zero-bleed UV → 4-angle wireframe/macro critic loop
    ├──► Studio Outputs: packed `.blend`, Cycles stills, optional GPU workstation 4K / turntable pack
    └──► Runtime Outputs: lightweight `.glb` + offline single-file HTML (desktop & mobile verified)
```

### Route 1: Direct Three.js Web Creation
Use this when the scene or product can be constructed directly in WebGL without sculpted organic garments:
- **Two clean packaging modes**:
  - *Online interactive / video capture*: multi-CDN `importmap` fallback (`jsdelivr` / `esm.sh` / `unpkg`) with light HTML footprints;
  - *100% offline client handoff*: `esbuild --bundle --format=iife` with inlined Base64 assets so double-clicking `file://` never hits CORS blocks.
- **Filmic rendering discipline**: `ACESFilmicToneMapping`, `HalfFloatType` `EffectComposer`, `UnrealBloomPass` with `threshold > 1.0` (eliminating hazy white-wash on lit surfaces), `RoomEnvironment` PMREM reflections, `layer 1` isolated rim lighting (remember `camera.layers.enable(1)`), `InstancedMesh` batching, and `MediaRecorder` / deterministic `window.__CAPTURE__(t)` hooks.
- **Responsive framing**: `ResizeObserver` container sizing plus automatic portrait (`aspect < 0.85`) camera distance and Y-offset compensation so narrow phones never crop horizontal silhouettes or collide with bottom UI bars.

### Route 2: AI 3D / Parametric Modeling → Local Blender (MCP + Headless CLI) → Render & Web Delivery
Use this when starting from **Hunyuan3D / Tripo3D** or parametric Blender scripts (`blender_headless_lathe.py`, `blender_headless_garment.py`):
- **Dual-track Blender execution** (MCP and CLI complement each other):
  - **Track A — Live Blender MCP** (`mcp-for-blender` or Blender Lab MCP): explore studio lights, camera presets, materials, and viewport diagnostics interactively.
  - **Track B — Headless Blender CLI**: commit every accepted mesh cleanup, UV projection, material setup, and GLB export into versioned `bpy` scripts run with `--factory-startup --python-exit-code 1`.
- **4-angle adversarial visual loop**: always inspect **3/4 overview**, **macro/collar close-up**, **low-angle hem/ground contact**, and **wireframe** renders before trusting a mesh.
- **Portable GPU workstation split**: never degrade mesh density or texture quality for a lighter laptop; preview locally (e.g., `1080px` CPU + OpenImageDenoise), then pack a self-contained `.blend` + portable `OPTIX`/`CUDA` render pack for `2400px–4K` stills or 360° turntables on a dedicated GPU machine.

---

## Live Sample Showcase: 3-Fabric Apparel T-Shirt (v2)

> Iterative Route 2 sample built with Hunyuan3D base mesh → local Blender headless watertight voxel reconstruction (`--factory-startup --python-exit-code 1`) → Cycles studio look-dev → single-file offline Three.js HTML viewer. Current `v2` pass is published as a reference sample; further visual iteration will continue on the next cycle.

- **Try Interactive 3D Viewer**: [Live 3-Fabric T-Shirt v2 (WebGL)](https://tongxigogo-crypto.github.io/3d-product-experience/showcase/tshirt-v2.html)
- **Open Full Comparison Gallery**: [Before / After & Cycles Showcase](https://tongxigogo-crypto.github.io/3d-product-experience/showcase/)

### Measured QA Improvements (`v1` Baseline → `v2` Watertight Rebuild)

| Metric | `v1` Baseline | `v2` Watertight Rebuild | Real-World Impact |
| --- | --- | --- | --- |
| **Triangle count** | `150,000` | `65,000` (`-56.7%`) | Lighter runtime geometry with smoother fabric silhouette |
| **Connected mesh islands** | `12,436` fragments | `1` watertight manifold | Eliminates jagged collar/hem micro-slits and black specks |
| **Open boundary edges** | `166,954` | `0` (`0` non-manifold edges) | Clean bevels and continuous reflections across every seam |
| **Sharp >120° normal flips** | `1,845` | `1` | Smooth shading without folded triangular creases |
| **Material slot isolation** | 2 slots | 3 slots (`Mat_Front` / `Mat_Back` / `Mat_Inner`) | Collar/sleeve interiors isolated from front/back prints |
| **GLB size / Standalone HTML** | `7.47 MB` / `11.20 MB` | `2.45 MB` (`-67.3%`) / `6.64 MB` (`-40.7%`) | Fast single-file load (`0` console errors, `0` warnings) |
| **Fabric options** | Single cotton preset | 3 live-switchable fabrics | Combed 260g / Washed Vintage Slub / Mercerized Silky-Touch |

### 1. Before vs. After Geometry & Clean-Canvas Reconstruction

| Baseline `v1` WebGL (Clipping & Guidelines) | `v2` Blender Cycles 3/4 Studio | `v2` Watertight Wireframe (65k Tris) |
| :---: | :---: | :---: |
| ![v1 baseline clipping](docs/showcase/images/tshirt-v1-baseline.jpg) | ![v2 Cycles 3/4 studio](docs/showcase/images/tshirt-v2-cycles-34.jpg) | ![v2 watertight wireframe](docs/showcase/images/tshirt-v2-wireframe.jpg) |

*Key root-cause fixes demonstrated in `v2`:*
1. **Hem floor-clipping fix**: scale the model **before** computing `Box3` center, then place the ground contact shadow cleanly below `finalBox.min.y - 0.055`.
2. **Dark collar shadow card fix**: keep `castShadow = true` onto the floor while setting `receiveShadow = false` on thin cloth shells.
3. **Watertight recovery**: `VOXEL` remesh (`0.0028m`) → `TRIANGULATE` → `DECIMATE` (`65k`) → mild `CORRECTIVE_SMOOTH`, eliminating collar slits and `1,845` normal flips.
4. **Zero-artifact canvas**: feathered tight graphic crops composited onto `#F6F5F1` remove dashed guidelines and photo fold boxes.

### 2. Three Runtime-Switchable Fabrics (Blender Cycles & Three.js Synchronized)

Using **1 shared watertight GLB** paired with **3 tileable procedural normal maps** (pre-tiled in memory onto `1536×1536` `CanvasTexture` to avoid Three.js shared `uvTransform` conflicts):

| `combed` · 260g Combed Cotton | `slub` · Washed Vintage Slub Cotton | `mercerized` · Mercerized Silky-Touch |
| :---: | :---: | :---: |
| ![260g Combed Cotton](docs/showcase/images/tshirt-fabric-combed.jpg) | ![Washed Slub Cotton](docs/showcase/images/tshirt-fabric-slub.jpg) | ![Mercerized Cotton](docs/showcase/images/tshirt-fabric-mercerized.jpg) |
| `roughness 0.86`, `sheen 0.58`, `normalScale 0.24` | `roughness 0.95`, `sheen 0.80`, `normalScale 0.72` | `roughness 0.38`, `clearcoat 0.24`, `sheen 0.34` |

### 3. Verified Real-Time Three.js Delivery (Desktop, Studio Tuner & Mobile `390×844`)

| Desktop `1280×800` | Interactive Studio Tuner (JSON Export) | Mobile `390×844` Portrait Compensation |
| :---: | :---: | :---: |
| ![WebGL Desktop](docs/showcase/images/tshirt-web-desktop.jpg) | ![WebGL Studio Tuner](docs/showcase/images/tshirt-web-tuner.jpg) | ![WebGL Mobile Portrait](docs/showcase/images/tshirt-web-mobile.jpg) |

All showcase images above were stripped of metadata (`exiftool -all=`) and passed `node src/cli.mjs privacy`.

---

## The Three Failures This Exists to Prevent

| Failure | What it looks like | What this repo gives you |
| --- | --- | --- |
| The asset drifted | Someone re-exported the GLB, the silhouette moved 4%, the build stayed green | A frozen baseline SHA-256 that the manifest must carry and that CI can diff |
| The demo impersonated the product | An AI-generated mesh is shown as a 1:1 digital twin, with invented threads and a guessed opening | Explicit `demo` labelling, a provenance record, and a `capabilities` ladder that forbids shipping assets a product does not have |
| Green tests, broken picture | lint + unit + build all pass; nobody opened the page on a phone | Dual-viewport visual acceptance (`desktop` + `mobile` portrait) is a mandatory hard gate |

---

## What Is in the Box

Three independent layers you can adopt incrementally:

1. **A machine-readable contract** — `references/product-capability-contract.md` defines a renderer-neutral product manifest: semantic node IDs, material IDs, hotspots, camera presets, per-platform asset variants, fallbacks, provenance, and capability flags. Web and Mini Program share the intent, not the loader.
2. **A dependency-free validator & privacy gate (`p3d`, Node >= 20)**:
   ```sh
   npx 3d-product-experience validate --file product.manifest.json --strict --strict-privacy
   npx 3d-product-experience privacy --file assets/preview.jpg
   ```
   Programmatic API:
   ```js
   import { validateManifest } from '3d-product-experience';

   const { valid, errors, summary } = validateManifest(manifest, {
     strict: true,
     strictPrivacy: true,
     requiredCapabilities: ['static', 'interactive'],
   });
   ```
3. **An agent skill, dual-route playbook & headless scripts** — `SKILL.md` + `references/` + `scripts/`:
   - `references/material-attribute-workflow.md` — find out what the material is and which cues are observable first, then choose geometry, maps, shaders and lighting, and verify in the actual delivery form;
   - `references/blender-mcp-and-headless-workflow.md` — live Blender MCP + `--factory-startup --python-exit-code 1` CLI workflow, 4-angle critic loop, `progress.html` galleries, and portable GPU render packs;
   - `references/threejs-cinematic-single-file-recipe.md` — direct Three.js multi-CDN `importmap` vs offline IIFE bundling, `ACESFilmic` + high-threshold Bloom, `layer 1` rim lights, `InstancedMesh`, and portrait framing;
   - `references/image-to-3d-pipeline.md` — watertight Voxel Remesh recovery, 3-slot zero-bleed UV re-projection, and 1-base-GLB batch SKU swapping (`decimate_ai_glb.py`);
   - `references/fabric-apparel-recipe.md` — J-curve armscyes, post-smoothing hairline seams, dark-graphic sheen masking, and 3-fabric runtime architecture;
   - `references/glass-liquid-optics-recipe.md`, `references/single-file-bundle-guide.md`, `references/state-engine-architecture.md`, `references/qa-and-evidence-contract.md`, `references/color-parity-contract.md`, `references/ai-model-provenance-and-recovery.md`, `references/research-integration-matrix.md`, `references/poc-decision-record.md`, `references/product3d-production-boundary.md`.

---

## Using This Skill with AI Coding Agents

1. **Install or symlink** the skill root (`SKILL.md` + `references/` + `scripts/`) into your agent's skill directory (e.g., Antigravity, Codex, Claude Code).
2. **Choose Route 1 or Route 2** once per project (see `SKILL.md` §0).
3. **For Route 2 with local Blender**:
   - Connect your MCP server (community `mcp-for-blender` on port `9877` or Blender Lab MCP) for live interactive look-dev (`get_scene_info` / `look`);
   - Run reproducible builds headlessly with strict error propagation:
     ```sh
     blender --factory-startup -b --python-exit-code 1 \
       --python scripts/decimate_ai_glb.py -- \
       --mode rebuild \
       --in_glb ./raw_ai.glb \
       --front ./front.jpg \
       --back ./back.jpg \
       --out_glb ./shirt-final.glb \
       --faces 65000
     ```
4. **Always close with browser evidence**: verify both desktop (`1280×800`) and mobile portrait (`390×844`) for 0 console errors, intact framing, and working interactions before shipping.

---

## Quick Start

```sh
git clone https://github.com/tongxigogo-crypto/3d-product-experience.git
cd 3d-product-experience
npm test                 # 18 contract tests, zero npm dependencies
npm run validate:examples
npm run demo             # serves docs/ (Contract Demo + /showcase/) at http://localhost:4173
```

---

## Capability Ladder

Additive. A product declares what it actually ships, and nothing more.

| Level | Behaviour | Contract required before it ships |
| --- | --- | --- |
| `static` | one model, camera presets, poster fallback | asset variant, materials, camera, fallback |
| `interactive` | orbit/zoom, hotspots, material or ingredient cards | semantic nodes, hit target, keyboard/touch behaviour, accessible fallback |
| `assembly` | static or animated open/close/reveal states | independent parts, state endpoints, camera snapshot/restore, reduced-motion path |
| `spatial` | linked panoramas or a navigable room | `SceneManifest`, product anchors, `SceneSnapshot`, host overlay, node preloading, device budget |

A static opening demo is not a licence to invent a screw thread. Free walk is not implied by `spatial`.

---

## Live Demos

- **Contract Demo Adapter**: **https://tongxigogo-crypto.github.io/3d-product-experience/** (Khronos *Damaged Helmet*, CC BY 4.0, loaded from CDN)
- **Apparel 3D Sample Viewer (v2, 3 Fabrics)**: **https://tongxigogo-crypto.github.io/3d-product-experience/showcase/tshirt-v2.html**
- **Before / After & Cycles Comparison Gallery**: **https://tongxigogo-crypto.github.io/3d-product-experience/showcase/**

---

## Repository Layout

```text
SKILL.md                    agent workflow & Route 1 / Route 2 selection rules
README.md / README.zh-CN.md detailed documentation with embedded Route 2 sample
references/                 contracts & physical recipes: capability, QA evidence,
                            colour parity, POC decisions, research matrix, provenance,
                            boundary, Blender MCP + headless workflow, Three.js cinematic
                            single-file recipe, apparel 3-fabric & AI recovery recipes
src/                        p3d manifest & EXIF privacy validator (zero dependencies)
scripts/                    headless Blender/GLB automation & local static demo server
examples/                   manifest shapes for static/interactive and spatial
test/                       18 contract tests
docs/                       GitHub Pages contract demo + docs/showcase/ T-shirt v2 sample
```

---

## Status

Honest scope, at `0.4.0`:

- The validator and its test suite are implemented; 18 contract tests pass on Node 20 and 22 (the CI matrix).
- Both **Route 1** (direct Three.js procedural/cinematic single-file web viewers) and **Route 2** (AI 3D base mesh → local Blender MCP + headless CLI watertight recovery, multi-fabric Cycles/WebGL parity, and portable GPU render packs) are documented with reproducible workflows and verified sample outputs (`docs/showcase/`).
- The apparel T-shirt `v2` showcase is published as an iterative visual sample; private raw client projects remain local and are not redistributed.
- The colour-parity pipeline is documented as a contract, not shipped as automated code.
- The privacy checker shells out to `exiftool`; if it is missing the check exits `2` and reports `"not verified"` rather than `"clean"`.

---

## Design Rules

1. Freeze before editing: record path and SHA-256 of every accepted asset.
2. Facts and demo assumptions never share a field.
3. A requested detail must not move the approved silhouette.
4. Source, derivative and runtime assets stay separate.
5. Private references stay local; ship only metadata-stripped derivatives.
6. A GitHub README is not evidence that a package works in your product.
7. Visual acceptance (desktop + mobile) is a hard gate. A passing build is not acceptance.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Sanitized manifests and reproducible before/after visual recipes are welcome.

---

## License & Commercial Restrictions

This project is licensed under the **[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE)**. The `references/` documents are original prose; third-party libraries named in the research matrix are referenced, not vendored.

### ⚠️ Non-Commercial & Platform Redistribution Restrictions

- **Personal & Research Use**: Free for personal learning, testing, and academic research.
- **No Commercial Use**: You may not use this material (prompts, skill manifests, contracts, schemas, or source code) for commercial purposes without explicit prior written authorization.
- **No Paid Marketplace / Platform Resale**: Explicitly prohibited from packaging, repackaging, or listing this project as a paid skill, tool, or MCP on any third-party agent marketplace or platform (including but not limited to Tencent WorkBuddy, Dify, Coze, GPT Store, etc.).

### Attribution is mandatory

CC BY-NC 4.0 requires **three things at once** when you share or adapt this work:

1. **Credit** — name `tongxigogo-crypto` and link back to this repository;
2. **License notice** — link to <https://creativecommons.org/licenses/by-nc/4.0/>;
3. **Indicate changes** — say what you translated, cut, reordered or rewrote.

Translation, summarization and rewriting are legally **adaptations**, not exemptions. Stripping the license block, or naming the author only in SEO metadata while the body carries no credit and no link, does not satisfy any of the three.

The full checklist, the list of recorded non-compliant uses, and how to request commercial permission live in **[NOTICE.md](NOTICE.md)**.
