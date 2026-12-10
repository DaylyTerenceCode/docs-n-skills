# 2D Asset Preprocessing Reference

Default runtime: **Python (`Pillow` + `numpy`)** — fast, deterministic, zero native build friction on Windows, and handles perceptual OKLab math cleanly without heavy dependencies. (`sharp` is fine for resizing/packing when Node is preferred, though `Pillow` + `numpy` is simpler for flood-fill keying, defringing, and OKLab palette mapping.)

---

## Stage 1: Background Extraction & Alpha Defringe

Never use naive global color replacement (it punches holes inside sprites that share similar hues).

1. **Already-transparent PNG check**: If border pixels already have `alpha == 0`, skip keying and jump straight to defringe/alpha-cleanup.
2. **Border Flood-Fill Chroma Keying**:
   - Sample the target `chromaBgHex` (or auto-sample the median of the 4 image corners if `chromaBgHex` is unspecified).
   - Run a 4-connected BFS flood fill starting from all border pixels whose perceptual color distance to `chromaBgHex` is within `tol_hard` (e.g., Euclidean RGB distance `<= 38` or OKLab distance `<= 0.14`), setting `alpha = 0`.
   - For the 1-3px transition band adjacent to flooded background (`tol_hard < dist <= tol_soft`), assign smooth partial alpha `a = clamp((dist - tol_hard) / (tol_soft - tol_hard), 0, 1)`.
   - Also check enclosed holes (e.g., gap between legs/handles) ONLY if a pixel closely matches `chromaBgHex` (`dist <= tol_hard * 0.65`) and `chromaBgHex` is confirmed absent from the Master Palette.
   - If the raw image has a complex/textured non-flat background, fall back to `rembg` (if available) or flag the raw asset for regeneration on a flat chroma background.
3. **Alpha Defringe / Color Decontamination (Eliminates White/Chroma Halos)**:
   - For `antialiased-defringe` mode: for every semi-transparent pixel (`0 < alpha < 255`), either un-mix background color `C_fg = clamp((C_obs - (1 - a) * C_bg) / max(a, 0.15), 0, 255)` OR dilate RGB values outward from nearest fully-opaque neighbor pixels (`alpha >= 240`) by 2-3px while keeping the computed alpha channel intact. RGB edge dilation completely prevents dark/chroma fringe halos during linear texture filtering in WebGL/Canvas!
   - For `binary` (pixel art) mode: apply a 1px alpha trim on faint fringes (`alpha < 140 -> 0`, else `255`) so every pixel is crisp binary alpha.

---

## Stage 2: Trim, Uniform Scale & Pivot-Aligned Placement

- **Tileable textures (`tileable: true`)**: Skip transparent trim! Center-crop to target aspect ratio and resample directly to exact `WxH` so zero margin gaps appear when tiled.
- **Sprites / Actors / Props / FX (`tileable: false`)**:
  1. Compute tight bounding box of pixels with `alpha > 16`.
  2. Compute uniform scale factor `s = min((W * fillRatio) / bbox_w, (H * fillRatio) / bbox_h)` (default `fillRatio = 0.86`). Never stretch aspect ratio!
  3. Resize cropped content using `Image.Resampling.NEAREST` (pixel art) or `Image.Resampling.LANCZOS` (stylized/painterly). When using `LANCZOS` on RGBA, resample premultiplied RGB or re-run 1px defringe after resize to keep edges clean.
  4. Place onto transparent `WxH` canvas using the spec's `pivot = [px, py]`:
     - Grounded `[0.5, 1.0]`: `x = round((W - new_w) * 0.5)`, `y = round(H * (1 - bottomMargin) - new_h)` where `bottomMargin = (1 - fillRatio) / 2` (so every character and prop shares the exact same ground baseline!).
     - Centered `[0.5, 0.5]`: `x = round((W - new_w) * 0.5)`, `y = round((H - new_h) * 0.5)`.

---

## Stage 3: Perceptual OKLab Palette Unification

Compute color distance and blending in **OKLab** (not raw RGB) to preserve perceptual lightness and prevent muddy hues. Standard sRGB -> linear RGB -> LMS -> OKLab takes ~15 lines of vectorized `numpy`.

1. **Optional Pre-Normalization**: Gently normalize luminance percentiles (e.g., map 2nd-98th percentile of opaque pixels within `[0.12, 0.92]` OKLab `L`) so over-dark or washed-out raw generations enter the palette mapper on equal footing.
2. **Palette Mode**:
   - **`strict-quantize`** (Pixel art / flat graphic styles):
     - Build lookup table directly from the 5-8 Master Palette hexes (optionally adding 1 derived mid-shade per master color toward the darkest ink hex if `paletteAllowTints` is enabled).
     - Optionally add subtle 4x4 Bayer matrix threshold offset before nearest-OKLab snap when `dither == "bayer"`.
   - **`soft-pull`** (Stylized painterly / hand-drawn / vector styles — default for Path B HD sprites):
     - For each opaque pixel `p = (L, a, b)`, find its nearest Master Palette anchor `q = (Lq, aq, bq)` in OKLab (weighting chroma `(a, b)` slightly higher than `L` so matching hue families attract cleanly).
     - Pull chroma strongly and lightness moderately:
       - `a' = a + strength * (aq - a)`
       - `b' = b + strength * (bq - b)`
       - `L' = L + (strength * 0.45) * (Lq - L)`
     - Default `strength = 0.65`. This preserves smooth internal shading gradients while forcing every independently generated AI asset into one unified color family!

---

## Stage 4: Optional Uniform Outline & Seamless Tile Check

- **Uniform Ink Outline** (when `outlinePx > 0`):
  - Take binary opaque mask (`alpha >= 128`), dilate by `outlinePx` (4-connected cross kernel for clean 1px pixel-art outlines; circular disk for `>= 2px`), fill dilated ring with `outlineHex`, composite the original sprite on top.
- **Seamless Tile Seam Audit** (when `tileable: true`):
  - Measure mean OKLab seam delta across the horizontal wrap boundary (`col 0` vs `col W-1`) and vertical wrap boundary (`row 0` vs `row H-1`).
  - If delta is high and `autoHealSeams` is enabled, apply a subtle edge cross-blend (e.g., 10% border overlap blend after rolling image by `(W//2, H//2)`) and render a `2x2` tiled block on the QA contact sheet for visual verification.

---

## Stage 5: Visual QA Contact Sheets

Always generate BOTH diagnostic PNGs in `qaDir`:

1. **`contact-sheet.png`** (Visual Cohesion Review):
   - Top header bar: swatches of all 5-8 Master Palette hexes with labels.
   - Three horizontal strips showing every non-tileable asset side-by-side at **`4x` nearest-neighbor zoom** (plus a **`1x` actual-size strip** below):
     - Strip 1: on actual `bgPreviewHex` (real game feel check).
     - Strip 2: on dark `#141414` (exposes white/light alpha halos immediately).
     - Strip 3: on light `#EAEAEA` (exposes dark fringe/smudges immediately).
   - Bottom row: `2x2` repeated tile preview for every `tileable: true` asset so tiling seams jump out immediately.
2. **`contact-sheet-debug.png`** (Alignment & Scale Audit):
   - Show every asset at `4x` on dark neutral background with:
     - Thin cyan canvas boundary box.
     - Horizontal magenta ground baseline across the entire row.
     - Green crosshair at each asset's declared `pivot` coordinate + `assetId` and `WxH` label underneath.
