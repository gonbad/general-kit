# Work-Breakdown Examples

The General Kit is built for structured, multi-step Projects (quick one-off questions or small ad-hoc tasks belong in direct AI chat). These four sketches calibrate how `/method`, `/deliverables`, and `/specs` break different kinds of Projects into proportional living specs under `docs/living/product/` and clean-room outputs under `deliverables/`. Treat them as granularity baselines to adapt — never rigid templates.

## 1. Software Product (Web App, Bot, Desktop App, Agent)

- **Typical planned specs in `docs/living/product/` (4–5 docs, in order):**
  1. `prd.md` — Problem, users, core flows, scope and exclusions.
  2. `data-model.md` — Business concepts and relationships in plain nouns before schemas.
  3. `ux.md` — Screen or conversation flow inventory, empty/error states, key interactions.
  4. `edge-cases.md` *(optional, for high-reliability systems)* — Failure modes, permissions, concurrency, recovery.
  5. `architecture.md` *(+ `server.md` when self-hosted)* — Stack tailored to `docs/living/profile.md`, deployment layout, ports/services (secrets stay in `docs/secrets/`).
- **Typical `deliverables/`:** `deliverables/app/` or `deliverables/bot/`.
- **Typical `docs/living/method/`:** Spec-before-code checkpoints, prototype/rehearsal gates, automated test + acceptance checks.
- **Version rhythm:** `initial` converges living specs and ships v1.0 → `/new-version` curates method lessons and opens `v1.1`, `v1.2`, … for features, fixes, or new surfaces.

## 2. Serialized Publication (Course, Blog Series, Book Translation)

- **Typical planned specs in `docs/living/product/` (2–3 docs):**
  1. `mission.md` — Audience, tone/voice, boundaries, quality standard.
  2. `map.md` — Ordered list of chapters or posts with status (`planned | draft | published`).
  3. `units/<slug>.md` *(optional, only when a unit needs its own outline/notes)* — Per-chapter spec.
- **Typical `deliverables/`:** `deliverables/book/` or `deliverables/posts/<slug>/`.
- **Typical `docs/living/method/`:** Playbook (outline-first vs. draft-first per unit, recurring intake defaults), conventions (layout invariants, terminology glossary, banned phrasing), references (`gold` vs. `avoid` chapters).
- **Version rhythm:** `initial` nails the first representative unit → `/new-version` distills conventions and shared layout helpers → `v1.1`, `v1.2`, … add new units and refine earlier ones.

## 3. Creative / Media Production (Animation, Film, Slide Deck)

- **Typical planned specs in `docs/living/product/` (2–3 docs):**
  1. `story.md` — Complete editable prose story/script and pacing notes.
  2. `visual-style.md` — Palette, typography, camera/framing rules, voice choices.
  3. `characters/` or `sequences/` *(when multi-scene)* — Per-character sheets and per-sequence status/prompts.
- **Typical `deliverables/`:** `deliverables/deck/` or `deliverables/film/` (HTML/slides/MP4 exports).
- **Typical `docs/living/method/`:** Visual/asset approval order, manual external generation handoffs (exact prompt, return folder, resume cue), representative scene/slide test before full production.
- **Version rhythm:** `initial` locks style and proves Sequence 1 (or a representative slide) → `/new-version` captures prompt/asset lessons → `v1.1+` produces remaining sequences and final export.

## 4. Major Standalone Deliverable or Specialized Kit (Executive Proposal + Demo, Research Report, Domain Kit)

- **Typical planned specs in `docs/living/product/` (1–2 docs):**
  1. `architecture.md` (or `concept.md` / `kit-spec.md`) — Internal technical or domain truth, components, and boundaries.
  2. `ux.md` *(optional, if an interactive demo accompanies the deliverable)* — Key user journeys and screens.
- **Typical `deliverables/`:** `deliverables/proposal/`, `deliverables/demo/`, or `deliverables/<kit-name>/`.
- **Typical `docs/living/method/`:** Audience/jargon discipline, semantic fresh-eyes audit rules, explicit format and verification agreements in `docs/living/deliverables.md`.
- **Version rhythm:** `initial` builds and verifies the deliverables clean-room → `/new-version` handles stakeholder revisions cleanly.
