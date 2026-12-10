# Blender MCP + Headless CLI Dual-Track Workflow

> **Purpose:** Pair live interactive Blender inspection/refinement (via MCP) with deterministic, version-controlled headless `bpy` scripts for repeatable 3D production, multi-angle adversarial review, and web/mobile GLB delivery.

---

## 1. Dual-Track Execution Model (Not Mutually Exclusive)

| Track | Best Used For | Key Advantage | Key Guardrail |
| --- | --- | --- | --- |
| **Track A: Live Blender MCP** (`mcp-for-blender` or official Blender Lab MCP) | Exploring materials, studio lighting, camera framing, topology diagnostics (`get_scene_info` + multi-angle `look` / wireframe) | Model can **see** viewport renders and inspect live scene state in real time | Never rely on ephemeral GUI clicks as the final build; bake accepted changes into scripts |
| **Track B: Headless Blender CLI** (`blender --factory-startup -b ...`) | Reproducible geometry cleanup, voxel/quad remeshing, UV re-projection, multi-preset studio `.blend` creation, GLB export, batch SKU generation | Deterministic, Git-friendly, parallelizable, immune to user plugin interference | Always enforce strict flags (`--factory-startup`, `--python-exit-code 1`) and parameter order |

---

## 2. Headless Blender CLI Discipline

Always invoke headless Blender scripts with:

```bash
blender --factory-startup -b [optional_scene.blend] \
  -P scripts/build_or_render.py \
  --python-exit-code 1 \
  -- --your-script-flags
```

Three non-negotiable rules:
1. **`--factory-startup`**: Isolates execution from personal user preferences and third-party addons that alter defaults or export dialogs.
2. **`--python-exit-code 1`**: Without this flag, Blender exits with code `0` even when a Python script raises an uncaught exception — causing CI or coding agents to falsely believe a broken step succeeded.
3. **Strict CLI argument order**: Blender executes arguments sequentially from left to right. Always place `-P script.py` **before** `-f 1` or `-a` if rendering directly from the CLI, or invoke `bpy.ops.render.render(write_still=True)` explicitly inside Python.
4. **Explicitly invoke `blender` binary path** (or `PATH` entry) rather than shell aliases, which do not expand inside non-interactive agent subshells.

---

## 3. 4-Angle Adversarial Visual Review Loop

Before accepting any geometry, UV, or material change in Blender, render and inspect **at least 4 diagnostic views**:
1. **3/4 Overview** — checks overall silhouette, proportions, and studio light falloff.
2. **Macro / Material Close-Up** — checks seam alignment, collar/cap/joint interiors, micro-texture grain, and print sharpness.
3. **Low Angle / Contact Check** — verifies the bottom edge sits cleanly above or on its ground shadow with zero clipping, floating artifacts, or stray geometry.
4. **Wireframe View** — verifies clean adaptive topology, zero disconnected splinter islands, and zero non-manifold/folded slivers.

For each review round:
- Treat an independent critic pass as a diagnostic gate listing concrete flaws (e.g., collar micro-slits, floor plane horizon line, dark print washout from sheen).
- Fix flaws in the reproducible Python script (`scripts/`), re-export `.blend` and `.glb`, and re-render to confirm the fix visually.
- Stop and re-evaluate the modeling route (e.g., switch from vertex welding to watertight voxel remesh) after two unsuccessful parameter tweaks rather than iterating blindly.

---

## 4. Progress Gallery (`progress.html`) & Interactive Studio Tuner

When tuning lighting, exposure, fabric sheen, or camera presets across Blender and Three.js:
1. Generate a visual comparison page (`progress.html`) placing **Baseline v1**, **Blender Cycles Renders**, **Wireframe Proof**, and **WebGL Desktop/Mobile Screenshots** side by side with a before/after QA metrics table.
2. Include a collapsible on-screen **Studio Tuner** in the WebGL viewer (exposure, sheen, roughness, normal strength, clearcoat, key/rim/env intensity) with a **"Copy Settings as JSON"** action. Once approved values are chosen interactively, bake them back into the permanent defaults and remove or collapse the tuner for production.

---

## 5. Hardware Split: Local Preview vs. Dedicated GPU Final Renders

- **Never degrade 3D mesh fidelity, texture resolution, or shader realism** to accommodate a lighter laptop GPU during development.
- Use fast local Cycles previews (e.g., `960–1080px`, `32–48` samples with OpenImageDenoise) for rapid agent verification loops — noting if headless GPU backends (such as Metal in sandboxed CLI) stall and falling back to deterministic CPU rendering for verification.
- Package a self-contained `.blend` (`bpy.ops.file.pack_all()`) alongside a dedicated **GPU workstation render script** (e.g., Cycles `OPTIX` / `CUDA` with 6GB-VRAM-safe tiling and `2400px–4K` / turntable output) for final high-sample marketing stills and 360° videos.

---

## 6. Desktop + Mobile Browser Verification Gate

Exporting a valid `.glb` is not completion. Always test the runtime viewer in a real browser across both:
- **Desktop viewport** (e.g., `1280×800`): verify 0 console errors, 0 failed network requests, interactive pointer rotation, preset switching, material switching, and clear separation between the model and UI controls.
- **Mobile viewport** (e.g., `390×844`): verify zero horizontal overflow (`scrollWidth <= clientWidth`), readable wrapped controls, and measured GLB parse/render load time.
