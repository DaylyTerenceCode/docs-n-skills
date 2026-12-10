# 3D Asset Preprocessing Reference (`.glb` / `.gltf`)

Preferred runtimes (pick the lightest available):
1. **Node.js (`@gltf-transform/core` + `@gltf-transform/functions` + `@gltf-transform/extensions` + `sharp`)** — ideal for Web game repos (Three.js / Babylon.js), zero Blender install required, supports mesh simplification (`meshoptimizer`) and embedded texture processing.
2. **Python (`trimesh` + `Pillow` + `numpy`)** — fast geometry bounds/centering/re-scaling + embedded texture palette pulling.
3. **Headless Blender (`blender --background --python`)** — use when skeletal rigging checks, `.fbx`/`.obj` conversion, or headless orthographic turntable screenshots are needed.

---

## Stage 1: Format Intake & Cleanup

1. Convert non-`.glb` raw files (`.gltf`, `.obj`, `.fbx`) to binary `.glb` first.
2. Run lossless cleanup transforms (`dedup`, `prune`, `weld`) to remove orphan nodes, duplicate accessors, and unindexed loose vertices.
3. Record pre-processing metrics: triangle count, raw bounding box `[w, h, d]`, raw origin offset, embedded texture sizes, and file size.

---

## Stage 2: Transform, Scale & Axis Normalization (Baked into Geometry)

Never leave scale or pivot hacks to runtime game code — bake clean transforms directly into mesh vertex positions so every `.glb` loads at `(0, 0, 0)` with scale `(1, 1, 1)`:

1. **Axis Orientation**: Enforce `+Y` up and `+Z` forward. Apply per-asset `yawOffsetDeg` from config if an AI 3D generator output faces `-Z` or `+X`.
2. **Origin / Pivot Lock**:
   - Compute exact world-space bounding box across all mesh primitives.
   - For grounded assets (`origin: "bottom-center"`): translate all vertices by `(-centerX, -minY, -centerZ)` so the base sits flush on `Y = 0`.
   - For centered assets (`origin: "center"`, e.g., projectiles/pickups): translate by `(-centerX, -centerY, -centerZ)`.
3. **Uniform Scale Normalization**:
   - Scale all vertices uniformly by `targetHeight / currentHeight` (or `targetMaxExtent / max(w, h, d)`) in world meters (`1 unit = 1m`). Never apply non-uniform scale unless explicitly specified.
4. **Reset Scene Node Transforms**: Collapse/flatten node matrices into geometry so root nodes have identity translation/rotation/scale.

---

## Stage 3: Triangle Budget & Texture / Material Harmonization

AI 3D generators frequently output dense triangulated meshes (30k-100k tris) with noisy 2K-4K albedo maps containing baked dark shadows and uncalibrated glossy roughness. Normalize all three:

1. **Decimation**: If total triangles exceed the class budget in `ART_ASSET_SPEC.md` (e.g., hero `<= 2500`, prop `<= 800`), run `simplify` (via `meshoptimizer` in `@gltf-transform` or Blender `DECIMATE` modifier) while preserving UV seams and silhouettes.
2. **Texture Resize & Palette Unification**:
   - Extract embedded `baseColorTexture` images.
   - Resize to spec power-of-two (`512x512` or `1024x1024`).
   - Run **OKLab soft palette pull** (same perceptual math as `2d-processing.md`, default strength `0.55-0.70`) toward the locked 5-8 Master Palette so every 3D asset shares unified color temperature.
   - Apply gentle **shadow-floor lift / delighting** (lift extreme crushed blacks in albedo above `L >= 0.14`) so baked AI shadows do not fight Three.js real-time directional lights.
   - Re-encode as WebP or compressed PNG for fast web delivery.
3. **Stylized PBR Material Clamp**:
   - Clamp `roughnessFactor` and `metallicFactor` to spec values (for stylized matte/low-poly web games, default `roughnessFactor >= 0.82`, `metallicFactor = 0.0`, strip noisy AI-hallucinated metallic/roughness maps unless explicitly requested).
   - Enable `flatShading` (unshared normals) only if spec calls for faceted Low-Poly.

---

## Stage 4: 3D QA Audit & Visual Lineup Preview

1. Write `assets/qa/3d-audit.json` containing for every `assetId`:
   - `before` vs `after`: triangle count, bounding box `[w, h, d]`, `minY` (must be `~0.0` for grounded assets), texture resolution, and output KB size.
   - `pass` boolean against triangle budget and scale tolerance (`<= 1%` error).
2. Generate a zero-build standalone `assets/qa/preview-3d.html` using Three.js ESM CDN (or project's local Three.js) that loads `assets/asset-manifest.json`, lines all `.glb` models up side-by-side on a `1m` reference grid over `bgPreviewHex` with the spec's exact directional light + ambient tint + ACES tone mapping + ground contact shadow plane.
3. If headless Blender or browser screenshot capability is available, render `assets/qa/contact-sheet-3d.png` from the lineup scene and inspect it directly via `read_file` to verify unified scale, orientation (`+Z` facing camera), lighting cohesion, and absence of dark baked artifacts.
