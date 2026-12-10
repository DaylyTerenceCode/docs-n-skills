---
name: game-asset-pipeline
description: Preprocess raw AI-generated 2D/3D game assets into unified, game-ready assets using an Art & Asset Spec. Use when normalizing raw sprites, tiles, or .glb models, enforcing palette/scale/pivot consistency, generating asset-manifest.json, or running visual QA contact sheets.
---

Transform raw AI-generated art assets into a cohesive, game-ready asset pack strictly conforming to the project's **Art & Asset Spec** (`docs/ART_ASSET_SPEC.md`). Treat the raw input directory as **immutable**: every transformation lives in a reusable, idempotent project script so future asset batches re-run cleanly in one command.

## Step 1: Audit Spec, Raw Assets & Toolchain

1. Locate and read `docs/ART_ASSET_SPEC.md` (or the path supplied by the user). Parse its `Pipeline Contract` JSON block (palette hexes, target sizes/heights, pivots, alpha/chroma settings, unification mode, paths). If the spec lacks a machine-readable JSON block, extract the parameters from prose and confirm any missing values with the user before writing scripts.
2. Scan `rawDir`, classify files by type (`2D`: `.png/.jpg/.webp`; `3D`: `.glb/.gltf/.obj/.fbx`), and map each raw file to its `assetId` in the spec roster. Report any unmapped raw files or missing spec assets immediately.
3. Silently probe available local runtimes (`python` + `PIL`/`numpy`/`trimesh`, `node` + `sharp`/`@gltf-transform/core`, `magick`, `blender`) so the script uses the lightest reliable toolchain already available (install only minimal project-local dependencies if none are present).

**Completion criterion**: Every spec parameter is resolved, raw-to-manifest file mapping is unambiguous, and the processing runtime is confirmed.

## Step 2: Load Branch Processing Reference

Load only the reference matching the active asset dimension(s):
- For 2D sprites, tiles, backgrounds, or UI icons: read [`references/2d-processing.md`](references/2d-processing.md).
- For 3D `.glb` / `.gltf` meshes and textures: read [`references/3d-processing.md`](references/3d-processing.md).

## Step 3: Build & Run Idempotent Preprocessing Script

Write a reusable script in the project (`scripts/process-assets.py` for Python/2D-heavy pipelines or `scripts/process-assets.mjs` for Node/glTF pipelines) driven by the spec contract (never hardcode per-file magic numbers outside config).

Execute all applicable stages into `processedDir`:
- **2D**: background/chroma extraction + alpha defringe -> tight content trim + uniform scaling + pivot-aligned canvas placement -> perceptual OKLab palette unification (`strict-quantize` or `soft-pull`) -> optional uniform ink outline -> seamless tile verification (for `tileable: true`) -> sprite sheet packing (if specified).
- **3D**: `.glb` validation & vertex weld/prune -> bake transform normalization (origin at spec anchor, `+Y` up / `+Z` forward, uniform scale to spec height) -> triangle budget decimation -> embedded albedo texture resize & OKLab palette harmonization -> stylized PBR material clamp (`roughness`/`metalness`).

**Completion criterion**: Script runs cleanly from repo root with exit code 0, raw files remain untouched, and every mapped `assetId` has a freshly written output in `processedDir`.

## Step 4: Emit `asset-manifest.json`

Write `manifestPath` (default `assets/asset-manifest.json`) directly from the preprocessing script so game code consumes assets strictly by `assetId`. Include for every entry: `id`, `class`, `path` (relative to web public root), `size` (`[w, h]`) or `bounds` (`[x, y, z]`), `pivot`, `tileable`, frame metadata (if animated), and content hash.

**Completion criterion**: `asset-manifest.json` is valid JSON matching every file in `processedDir` 1:1.

## Step 5: Visual QA Gate (Mandatory)

Exit code 0 proves the script ran; it never proves visual cohesion. Always generate and inspect QA artifacts before declaring done:

1. **Generate QA Artifacts** in `qaDir` (default `assets/qa/`):
   - **2D**: `contact-sheet.png` (all processed assets side-by-side at both `1x` actual size and `4x` nearest-neighbor zoom across three strips: `bgPreviewHex`, dark `#141414`, and light `#EAEAEA`, plus a `2x2` repeat block for tileable textures and Master Palette swatches at top) AND `contact-sheet-debug.png` (canvas borders, shared ground baseline, and pivot crosshairs).
   - **3D**: `3d-audit.json` (pre/post triangle counts, exact bounding box, origin offset, texture resolution, file size) AND a standalone `preview-3d.html` lineup viewer (plus rendered contact screenshot when a headless renderer is available).
2. **Inspect QA Contact Sheet** directly using `read_file` and verify every item on the **5-Point Cohesion Bar**:
   - **Edge cleanliness**: zero background residue, chroma tint bleed, or white/dark edge halo on both light and dark strips.
   - **Scale & baseline lock**: consistent visual weight across peer assets; grounded actors/props rest cleanly on the exact same baseline.
   - **Palette & value cohesion**: all assets share one color temperature and clear value hierarchy (ground muted, interactive elements distinct).
   - **In-game legibility**: silhouettes read cleanly on the `1x` strip at target gameplay size.
   - **Manifest & tiling integrity**: zero visible seams in `2x2` tile previews; 1:1 alignment with `asset-manifest.json`.
3. **Iterate or Triage**:
   - If a defect is pipeline-fixable (edge halo, palette drift, margin imbalance, outline thickness), adjust pipeline config, re-run, and re-inspect until all 5 checks pass.
   - If a defect is baked into raw generation (wrong camera perspective, cropped body part, heavy baked shadow fused into silhouette), leave it flagged explicitly in the final report with the exact `assetId`, visual diagnosis, and targeted prompt fix for regeneration.

**Completion criterion**: Every QA check is verified via visual inspection of the latest contact sheet, the reusable re-run command is documented, and any unsalvageable raw assets are called out with concrete regeneration guidance.
