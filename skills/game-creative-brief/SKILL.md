---
name: game-creative-brief
description: Lock down a game's theme, setting, genre, gameplay pace, core loop, tone, and vertical-slice cast into docs/GAME_BRIEF.md via structured grilling before game-art-spec or prototyping. Use when starting a game concept, aligning visual/narrative granularity, or establishing creative direction before visual specs.
---

Interview the user in rounds to produce a concise, actionable **Game Creative Brief** (`docs/GAME_BRIEF.md`) that feeds directly into `game-art-spec` and `to-spec`. Keep it tight and concrete (a 1-page creative anchor, never a bloated GDD). Map decisions as a **design tree** and work strictly by **frontier** — ask only decisions whose prerequisites are settled, give a concrete recommendation for each, and wait for the user's reply before advancing.

## Round Format

Format every round like `grilling`, wording each question so "yes" accepts your recommended answer:

```markdown
❓ **Q1** - **<decision title>**: <concise context and options>

➡️ <your concrete recommended answer>

---

❓ **Q2** - **<decision title>**: <concise context and options>

➡️ <your concrete recommended answer>
```

Inspect the workspace silently before asking: if a prototype, README, pitch notes, or existing code already establishes genre, controls, or setting, extract those facts first and never re-ask settled facts.

## The Creative Brief Design Tree

### Round 1 — Premise, Theme & Gameplay Pace (Always First)
Settle all four root anchors together before branching:
1. **Theme & Setting**: Era, world, and 1-sentence premise (e.g., rain-soaked near-future courier city, cozy coastal island, clockwork dungeon).
2. **Genre, Core Loop & Gameplay Pace**: Game genre, core 30-second loop (`action -> feedback -> progression`), and pace (`twitch/fast`, `moderate/tactical`, or `relaxed/deliberate`).
3. **Player Fantasy & Emotional Tone**: The core feeling the player should experience (e.g., kinetic heroics, cozy mastery, tense survival) and target audience vibe.
4. **Scope & Platform Tier**: Target platform (desktop web / mobile web) and project weight:
   - `Lite`: small web experiment / single-screen toy.
   - `Standard` *(default recommendation)*: indie web game starting with a playable Vertical Slice.
   - `Production`: multi-stage / multi-biome expansion.

### Round 2 — Visual & Narrative Granularity (Unblocked by Round 1)
Translate the premise and pace into concrete granularity bounds so `game-art-spec` has an unambiguous foundation:
1. **Stylization & Proportion Scale**: e.g., chibi/cute (`2-3` heads tall), anime/stylized (`3.5-4.5` heads), realistic/grounded, or abstract geometric.
2. **Visual Density & Readability Priority**: Derive directly from gameplay pace — e.g., high-contrast clean silhouettes over low-noise backgrounds (fast action) vs rich environmental storytelling and dense props (exploration / sim).
3. **Narrative Delivery**: Environmental storytelling only (zero dialogue), bite-sized HUD/item flavor text, or character portrait dialogues.

### Round 3 — Vertical Slice Cast & World Anchor (Unblocked by Round 2)
Ground the brief in concrete subjects so downstream `game-art-spec` can populate its Vertical Slice Asset Roster and Path B prompts without generic placeholders:
1. **Protagonist / Player Entity**: Role, 3-5 visual silhouette keywords (distinctive outfit, signature prop/color cue), and core animation states needed (e.g., idle, run, attack).
2. **Primary Antagonist / Hazard**: 1-2 representative enemies or obstacles for the Vertical Slice, with unmistakable visual contrast against the hero.
3. **Signature Arena / Environment**: Concrete setting of the first playable screen/stage (ground surface, landmarks, backdrop mood).
4. **Key Interactive Prop & Feedback**: 1-2 pickups/interactables and signature visual feedback moments (e.g., slash arc, hit flash, pickup burst).
5. **Non-Goals (Scope Guardrails)**: 2-3 explicit things excluded from Milestone 1 to prevent scope creep.

## Completion & Output

Stop interviewing only when all three rounds' frontiers are settled and the user explicitly confirms shared understanding.

Once confirmed:
1. Read [`references/brief-template.md`](references/brief-template.md) for the exact document schema.
2. Write `docs/GAME_BRIEF.md` (or the user's chosen path) with zero placeholder tokens (`{{...}}`) remaining. Ensure **Gameplay-to-Visual Implications** explicitly connect pace/genre to readability, motion, and detail density.
3. Report completion and note that `game-art-spec` can now consume `docs/GAME_BRIEF.md` directly to lock down camera, 5-8 color palette, lighting, and asset contracts.
