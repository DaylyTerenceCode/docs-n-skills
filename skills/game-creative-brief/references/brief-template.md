# `docs/GAME_BRIEF.md` Output Template

Use this structure when writing the finalized `GAME_BRIEF.md`. Keep the entire document concise (roughly 1 page) so downstream skills (`game-art-spec`, `to-spec`) can consume every constraint without noise.

```markdown
# Game Creative Brief — <Project Name>

- **Scope Tier**: `Lite` | `Standard` | `Production`
- **Target Platform**: <e.g., Desktop Web (1280x720) / Mobile Portrait>
- **Genre & Pace**: <e.g., 2D Side-Scrolling Action — Fast / Kinetic>
- **Emotional Tone**: <e.g., Energetic, crisp, slightly melancholic rain-soaked neon>

---

## 1. Premise, Theme & Setting
- **One-Line Hook**: <1 sentence summarizing who the player is, what they do, and why it's fun>
- **World & Era**: <concrete setting, time of day / weather mood, technological or fantasy level>
- **Player Fantasy**: <what the player should feel moment-to-moment>

---

## 2. Genre, Core Loop & Gameplay Pace
- **Core 30-Second Loop**: <Input / Action> -> <Challenge / Reaction> -> <Reward / State Change>
- **Pace & Session Structure**: <e.g., Fast reflex combat, 3-5 min runs / Relaxed turn-based, 15 min sessions>
- **Gameplay-to-Visual Implications** *(Direct constraints for `game-art-spec`)*:
  - **Silhouette & Readability**: <e.g., Hero and hazards must read cleanly in < 150ms at full speed>
  - **Background Noise Budget**: <e.g., Low-frequency muted backdrop so moving actors pop immediately>
  - **Motion / Feedback Priority**: <e.g., Clear anticipation + impact frames for attacks; crisp hit-flash>

---

## 3. Tone & Visual Granularity
- **Stylization & Proportions**: <e.g., 3.5-head stylized anime proportions, clean ink outlines>
- **Detail Density**: <e.g., Low-to-medium surface detail; bold shapes over micro-textures>
- **Narrative Delivery**: <e.g., Environmental storytelling + minimal HUD callouts; no dialogue boxes>

---

## 4. Vertical Slice Cast & World Anchor
*(Direct seed for `game-art-spec` Vertical Slice Asset Roster & Path B prompts)*

| Role | Name / Concept | Silhouette & Visual Keywords | Core States / Actions |
| :--- | :--- | :--- | :--- |
| **Hero** | <name> | <3-5 concrete visual traits, outfit, signature prop> | <e.g., idle, run, slash> |
| **Primary Foe / Hazard** | <name> | <distinctive shape/color contrast vs hero> | <e.g., patrol, telegraph, attack> |
| **Arena / Ground** | <name> | <surface material, atmosphere, landmark cues> | <static / tileable / parallax> |
| **Interactive Prop** | <name> | <clear affordance shape, glow/accent cue> | <idle, triggered/collected> |
| **Core FX** | <name> | <visual shape of attack, hit, or pickup burst> | <burst / trail> |

---

## 5. Non-Goals (Milestone 1 Guardrails)
- <Explicit exclusion 1, e.g., No multi-biome world map in Milestone 1>
- <Explicit exclusion 2, e.g., No dialogue tree or cutscene system>
- <Explicit exclusion 3, e.g., No complex equipment/skin customization>
```
