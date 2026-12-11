---
name: game-art-spec
description: Lock down a game's Art & Asset Spec via structured grilling before architecture specs or asset generation. Use when aligning visual granularity, rendering style, camera, 5-8 color palette, lighting, asset standards, or Path B AI asset prompts.
---

Interview the user in rounds to lock down a game's **Art & Asset Spec** (`docs/ART_ASSET_SPEC.md`) before writing architecture specs (`to-spec`) or generating visual assets. Map every visual and technical-art decision as a **design tree** and work it strictly by **frontier** — ask only decisions whose prerequisites are settled, give a concrete recommendation for each, and wait for the user's reply before advancing.

## Round Format

Format every round like `grilling`, wording each question so "yes" accepts your recommended answer:

```markdown
❓ **Q1** - **<decision title>**: <concise context and options>

➡️ <your concrete recommended answer>

---

❓ **Q2** - **<decision title>**: <concise context and options>

➡️ <your concrete recommended answer>
```

Inspect environment facts before asking:
- First check for `docs/GAME_BRIEF.md` (produced by `game-creative-brief`). If present, read it and inherit its Theme, Setting, Gameplay Pace, Scope Tier, Visual Granularity, and Vertical Slice Cast directly — never re-ask settled facts, and derive palette, camera, lighting, and roster entries from it.
- If `docs/GAME_BRIEF.md` is missing, offer to run `game-creative-brief` first (recommended when theme/pace are not yet locked), or capture a 1-sentence theme + gameplay pace anchor in Round 1 before choosing palette and roster.
- If the user supplies reference screenshots, read them via `read_file` to extract actual palette hexes, camera angle, lighting, and density; if a prototype or codebase exists, inspect its engine/renderer silently first. Never ask the user for facts already visible in files or images.

## The Art & Asset Design Tree

### Round 1 — Root Frontier (Always First)
Ask all four root decisions together before branching:
1. **Granularity Tier**: Align depth first so later rounds match project weight:
   - `Lite`: small web experiment (core visual grammar + 4-6 asset contracts; skips biome/shader/animation matrices).
   - `Standard` *(default recommendation)*: indie web game with Vertical Slice -> scalable expansion (full visual grammar, asset standards, pipeline config, UI cohesion, Vertical Slice roster).
   - `Production`: multi-biome / animation state matrix / shader & post-processing pass breakdown.
2. **Rendering Paradigm & Dimension**: e.g., 2D Pixel Art, 2D Stylized Vector/Painterly, 2.5D Oblique/Isometric, 3D Stylized Low-Poly/Toon, 3D Stylized PBR, or Procedural/Shader-Driven.
3. **Visual Reference Anchor**: Ask if the user has 1-3 reference screenshots/games or a desired aesthetic mood (offer concrete pairings if none provided).
4. **Asset Sourcing Path**:
   - `Path A`: Single-author curated pack (e.g., Kenney / Quaternius / KayKit) + custom shader/lighting unification.
   - `Path B`: AI-generated single-style base assets + automated preprocessing (`game-asset-pipeline`).
   - `Path C`: Procedural + custom shaders + live tuning panel.

### Branch 2 — Visual Grammar (Unblocked by Paradigm + Reference)
Settle every item before moving to Asset Contract:
- **Camera & World Scale**:
  - 2D: exact projection (strict 90° top-down, 3/4 oblique, 2:1 isometric, side-scroller) and display scale / base tile unit.
  - 3D: orthographic vs perspective FOV, camera pitch/yaw, world unit (`1 unit = 1m`) and hero height.
- **Master Color Palette (Strictly 5-8 Colors)**: Propose concrete `#RRGGBB` hex codes partitioned by semantic role and **value hierarchy** (background muted/low-contrast -> environment mid -> hero/interactive high-contrast -> danger/FX accent -> UI text/frame). Enforce the 5-8 color cap; shades/tints derive from these master anchors.
- **Global Lighting & Shadow Ownership**: Lock one global key-light direction (e.g., top-left 45° or 3D azimuth/elevation) plus ambient tint. Default recommendation: **unbaked raw assets** (zero floor shadows in raw art; engine renders unified contact/directional shadows).
- **Compositing & Unification Layer**: Post-processing / fusion rules that bind assets together (e.g., contact shadows, ACES tone mapping, color grading/palette LUT, uniform outline, pixelation pass, fog/vignette). *(Skip deep shader passes in `Lite`.)*

### Branch 3 — Asset Standards & Vertical Slice Roster (Unblocked by Branch 2 + Path)
Settle concrete machine-checkable contracts consumed downstream by `to-spec` and `game-asset-pipeline`:
- **2D Contract** *(when 2D / 2.5D)*: Target sprite/tile dimensions (`WxH` px), upscale/downscale sampling (`nearest` vs `lanczos`), safe margin %, pivot/anchor convention (e.g., `(0.5, 1.0)` bottom-center for grounded actors/props; `(0.5, 0.5)` center for projectiles/icons/tiles), alpha rule (binary cutout vs anti-aliased defringe), chroma extraction background hex (chosen outside the master palette), seamless tiling targets, and palette unification strength (`strict-quantize` vs `soft-pull`).
- **3D Contract** *(when 3D)*: Format (`.glb`), unit scale & exact bounding-box height per asset class, origin placement (`bottom-center (0, 0, 0)`), facing axis (`+Z` forward, `+Y` up), triangle budget per class, texture size (power-of-two) and material range (e.g., unlit/matte roughness clamp, zero baked directional shadows).
- **Animation & Juice Strategy**: Recommend minimal static/key-pose assets paired with procedural code animation (bobbing, squash & stretch, tilt, hit-flash) for solo `Path B` workflows unless the user specifically requires multi-frame sprite sheets or rigged skeletal clips.
- **UI Cohesion Contract**: Font family/style, border/corner grammar, and strict reuse of Master Palette slots.
- **Vertical Slice Asset Roster**: Lock the minimal 4-6 concrete `assetId` entries needed for Milestone 1 (typically: hero, 1 enemy/obstacle, tileable ground/backdrop, 1 interactive prop/pickup, 1 FX/projectile, 1 HUD frame), with exact target sizes/scales and output paths.

## Completion & Output

Stop interviewing only when the frontier is empty for the chosen granularity tier and the user explicitly confirms shared understanding.

Once confirmed:
1. Read [`references/spec-template.md`](references/spec-template.md) for the exact document schema and machine-readable `Pipeline Contract` block.
2. If `Path B` was selected, also read [`references/path-b-prompt-kit.md`](references/path-b-prompt-kit.md) to assemble project-ready English generation prompts filled with the locked palette, camera, lighting, chroma background, and Vertical Slice roster.
3. Write `docs/ART_ASSET_SPEC.md` (or the user's chosen path) with zero placeholder tokens (`{{...}}`) remaining. Verify every hex code, dimension, pivot, and `assetId` is internally consistent across Visual Grammar, Roster, Pipeline Config, and Prompts before reporting completion.
