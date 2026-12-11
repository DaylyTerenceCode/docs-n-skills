# `docs/ART_ASSET_SPEC.md` Output Template

Use this structure when writing the finalized `ART_ASSET_SPEC.md`. Omit only sections explicitly skipped by `Lite` granularity, and keep the `Pipeline Contract (JSON)` block valid JSON so `game-asset-pipeline` can parse it deterministically.

```markdown
# Art & Asset Spec — <Project Name>

- **Source Creative Brief**: `docs/GAME_BRIEF.md` *(or N/A if skipped)*
- **Granularity Tier**: `Lite` | `Standard` | `Production`
- **Rendering Paradigm**: <e.g., 2D Stylized Vector / 2D Pixel Art / 3D Low-Poly Toon>
- **Asset Sourcing Path**: `Path A` | `Path B` | `Path C`
- **Visual Anchor / References**: <reference notes or file links>

---

## 1. Visual Grammar

### Camera & World Scale
- **Projection**: <e.g., 2D 3/4 oblique ~45° / 3D Perspective FOV 42°, pitch 38°>
- **World Unit & Scale**: <e.g., 1 tile = 64x64 px / 1 unit = 1m, hero height = 1.8m>
- **Framing & Safe Readability**: <target display size on 1280x720 viewport>

### Master Color Palette (5-8 Colors)
| Role | Name | Hex | Value Layer | Usage Rules |
| :--- | :--- | :--- | :--- | :--- |
| Ground / BG | ... | `#......` | Low contrast / muted | Base terrain, backdrop |
| Environment | ... | `#......` | Mid value | Walls, static props |
| Hero / Interactive | ... | `#......` | High contrast / focal | Player, pickups, active affordances |
| Danger / FX | ... | `#......` | High luminance accent | Enemies, hazards, projectiles |
| UI Neutral / Ink | ... | `#......` | Outline / typography | Outlines, shadows, HUD text |

- **Value Hierarchy Rule**: <explicit statement of background vs foreground luminance separation>

### Global Lighting, Shadows & Compositing
- **Key Light Direction**: <e.g., Top-left 45° / Azimuth 35°, Elevation 55°>
- **Ambient / Environment Tint**: <hex + intensity>
- **Shadow Ownership**: Engine-rendered only (raw assets carry zero cast floor shadows). <specify contact shadow blob or directional shadow map>
- **Unification / Post-Processing**: <e.g., ACES tone mapping, subtle vignette, uniform 1px ink outline, palette grading>

---

## 2. Asset Technical Contract

<!-- Include ONLY the active dimension (2D or 3D, or both for 2.5D hybrid) -->

### 2D Standards (if 2D / 2.5D)
- **Source Generation Size**: <e.g., 1024x1024 px>
- **Target Canvas Sizes**: <by class, e.g., actor 64x64, prop 64x64, tile 64x64, icon 32x32>
- **Resampling Filter**: `nearest` | `lanczos`
- **Alpha & Cutout**: <binary threshold 128 vs anti-aliased + defringe radius>
- **Chroma Extraction Background**: `<#HEX>` (guaranteed absent from Master Palette)
- **Safe Content Fill & Margin**: <e.g., 86% max dimension inside canvas, >= 7% margin>
- **Pivot / Anchor Rules**: Grounded actors/props `(0.5, 1.0)`; tiles/projectiles/icons `(0.5, 0.5)`
- **Palette Unification Mode**: `strict-quantize` | `soft-pull` (strength `0.0-1.0`, dithering `none|bayer|floyd`)
- **Outline Pass**: `none` | `1px` / `2px` in `<#INK_HEX>`

### 3D Standards (if 3D)
- **Format**: `.glb` (binary glTF 2.0)
- **Axis & Orientation**: `+Y` up, `+Z` forward
- **Origin Rule**: Bottom-center `(0, 0, 0)` resting on `Y = 0`
- **Triangle Budget**: <by class, e.g., hero <= 2500 tris, prop <= 800 tris>
- **Textures & Materials**: <e.g., 512x512 WebP/PNG albedo, matte clamp roughness 0.85, metalness 0.0, zero baked directional lighting>

### Animation & UI Cohesion
- **Animation Strategy**: <e.g., single clean pose + procedural bobbing/squash-stretch/hit-flash, OR explicit sprite sheet frame spec>
- **UI Grammar**: <font style, corner radius, border width, palette slots>

---

## 3. Vertical Slice Asset Roster (`AssetManifest` Seed)

| `assetId` | Class | Raw Source Path | Processed Path | Target Size / Height | Pivot | Tileable | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `hero_idle` | `actor` | `assets/raw/hero_idle.png` | `assets/processed/hero_idle.png` | `64x64` | `0.5,1.0` | `false` | Main player |
| `enemy_basic` | `actor` | `assets/raw/enemy_basic.png` | `assets/processed/enemy_basic.png` | `64x64` | `0.5,1.0` | `false` | Vertical slice foe |
| `ground_base` | `tile` | `assets/raw/ground_base.png` | `assets/processed/ground_base.png` | `64x64` | `0.5,0.5` | `true` | Seamless floor |
| `prop_obstacle` | `prop` | `assets/raw/prop_obstacle.png` | `assets/processed/prop_obstacle.png` | `64x64` | `0.5,1.0` | `false` | Environment cover |
| `fx_projectile` | `fx` | `assets/raw/fx_projectile.png` | `assets/processed/fx_projectile.png` | `32x32` | `0.5,0.5` | `false` | Core attack visual |

---

## 4. Pipeline Contract (Machine-Readable for `game-asset-pipeline`)

```json
{
  "dimension": "2d",
  "rawDir": "assets/raw",
  "processedDir": "assets/processed",
  "qaDir": "assets/qa",
  "manifestPath": "assets/asset-manifest.json",
  "palette": ["#1A1C2C", "#333C57", "#566C86", "#94B0C2", "#F4F4F4", "#FFCD75", "#EF7D57"],
  "bgPreviewHex": "#333C57",
  "chromaBgHex": "#FF00FF",
  "processing2d": {
    "resample": "lanczos",
    "alphaMode": "antialiased-defringe",
    "contentFillRatio": 0.86,
    "paletteMode": "soft-pull",
    "palettePullStrength": 0.65,
    "dither": "none",
    "outlinePx": 0,
    "outlineHex": "#1A1C2C",
    "autoHealSeams": false
  },
  "processing3d": null,
  "assets": [
    {
      "id": "hero_idle",
      "class": "actor",
      "raw": "hero_idle.png",
      "output": "hero_idle.png",
      "size": [64, 64],
      "pivot": [0.5, 1.0],
      "tileable": false
    }
  ]
}
```

When `"dimension": "3d"`, set `"processing2d": null` and populate `"processing3d"` and 3D `assets` entries with these exact keys:

```json
{
  "processing3d": {
    "origin": "bottom-center",
    "facingAxis": "+Z",
    "textureSize": 512,
    "palettePullStrength": 0.6,
    "delightFloorL": 0.14,
    "roughnessFactor": 0.85,
    "metallicFactor": 0.0,
    "flatShading": false
  },
  "assets": [
    {
      "id": "hero_mesh",
      "class": "actor",
      "raw": "hero_mesh.glb",
      "output": "hero_mesh.glb",
      "targetHeight": 1.8,
      "maxTris": 2500,
      "yawOffsetDeg": 0
    }
  ]
}
```

---

## 5. Path B AI Generation Prompts *(Include when Asset Sourcing Path is `Path B`)*

- Filled **Style Anchor Sheet Prompt**
- Filled **Per-Asset Generation Prompt Table** for every item in the Vertical Slice Roster
```
