# Path B Prompt Kit (Single-Style AI Base Asset Generation)

Read this reference when `Path B` is chosen in `game-art-spec`. Fill every `{{...}}` slot from the locked `ART_ASSET_SPEC.md` — leave zero unresolved placeholders in the final emitted spec.

## Rules for High-Consistency Path B Prompts

1. **Anchor First**: Always emit a **Style Anchor Sheet Prompt** first so the user generates `assets/raw/_style_anchor.png` and passes it as a visual style reference (`--sref` / image reference) for all subsequent single-asset generations.
2. **Chroma Separation**: Pick `CHROMA_BG_COLOR` as a pure high-contrast color absent from the Master Palette (e.g., `#FF00FF` pure magenta when palette contains green/white, or `#00FF00` pure chroma green when palette contains warm magenta/red).
3. **Unbaked Shadows**: Explicitly require flat/even illumination and zero ground shadows so engine-rendered shadows unify the scene.
4. **English Prompts**: Emit the final generation prompts in crisp English regardless of conversation language — image and 3D diffusion models follow English art-direction terminology far more accurately.

---

## Template A: 2D Style Anchor Sheet Prompt

```text
Game art style bible sheet for a {{GENRE}} game, {{ART_STYLE}} style.
Strict camera view: {{CAMERA_ANGLE}} (identical projection across every item).
Strict limited color palette using ONLY these hex colors and their direct tints/shades: {{PALETTE_HEX_LIST}}.
Lighting: soft uniform diffused light from {{LIGHTING_DIR}}, clean readable shading, NO cast ground shadows, NO ambient occlusion floor smudge.
Layout: cleanly arranged on a flat, untextured solid {{CHROMA_BG_COLOR}} background with wide empty spacing between items:
{{NUMBERED_VERTICAL_SLICE_ITEMS}}
Consistent line weight ({{LINE_STYLE}}), crisp silhouette readability at {{TARGET_DISPLAY_SIZE}}, cohesive indie game art direction.
Avoid: text, labels, grid lines, frames, borders, UI boxes, cast floor shadows, background gradients, photorealistic noise, cropped edges.
```

## Template B: 2D Isolated Sprite / Prop / Actor Prompt

Generate one tailored prompt per non-tileable item in the Vertical Slice Roster (instructing the user to attach `assets/raw/_style_anchor.png` as style reference):

```text
Single isolated 2D game sprite asset of {{SUBJECT_DESC}}, {{POSE_OR_ORIENTATION}}.
Match the exact art style, detail density, line weight ({{LINE_STYLE}}), and proportions of the reference style sheet.
Camera perspective: strict {{CAMERA_ANGLE}}, entire subject fully visible from top to base, centered with 15% empty margin on all four sides.
Color palette strictly restricted to: {{PALETTE_HEX_LIST}}.
Lighting: soft uniform light from {{LIGHTING_DIR}}, ZERO cast shadow on the ground, ZERO pedestal or floor plane.
Background: completely flat, uniform, untextured solid {{CHROMA_BG_COLOR}} background for clean alpha extraction.
Bold readable silhouette at {{TARGET_DISPLAY_SIZE}}.
Avoid: multiple objects, ground shadow, aura glow bleeding into background, text, watermark, frame, vignette, background gradient.
```

## Template C: 2D Seamless Tileable Ground / Backdrop Prompt

```text
Seamless tileable 2D game surface texture of {{GROUND_DESC}}, {{ART_STYLE}} style.
Strict top-down flat orthographic view (90 degrees straight down), zero perspective distortion, seamlessly repeatable across all four edges.
Muted low-frequency background value hierarchy so foreground characters pop clearly over it.
Color palette strictly restricted to ground/environment subset: {{GROUND_PALETTE_HEX_LIST}}.
Uniform flat illumination with zero directional vignette and zero dark corners.
Avoid: large focal landmarks revealing tile seams, harsh shadows, borders, frames, text, characters, perspective slant.
```

## Template D: 3D Base Asset Prompt (Text-to-3D / Turnaround-to-3D)

```text
Single isolated 3D game asset of {{SUBJECT_DESC}}, {{ART_STYLE_3D}} style.
Upright neutral symmetrical pose ({{POSE_3D}}), facing straight forward, base resting flat on an invisible horizontal ground plane.
Clean, bold, watertight simplified geometry with chunky silhouette readable from {{CAMERA_ANGLE}} game camera.
Material & texture: matte stylized surface, clean unlit/flat albedo color map strictly using palette {{PALETTE_HEX_LIST}}, NO baked directional shadows, NO baked specular highlights, NO heavy metallic reflections.
Plain solid neutral background, centered with generous margin, zero floor plane, zero pedestal, zero floating detached debris.
Avoid: photorealistic micro-noise, thin fragile strands, baked dark cast shadows, studio rim lights, asymmetrical tilted base, text.
```
