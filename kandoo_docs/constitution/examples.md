# Work-Breakdown Examples

These short sketches show how a blank Kandoo breaks down different kinds of work into `kandoo_docs/living/product/` (what is built) and `kandoo_docs/living/method/` (how it is built). Treat them as patterns to adapt — never rigid templates.

## 1. Serialized Publication (Course, Blog Series, Book Translation)

- **Product docs (`living/product/`):**
  - `mission.md` — Audience, tone/voice, boundaries, definition of done.
  - `map.md` — Ordered list of chapters/posts with status (`planned | draft | published`).
  - `units/<slug>.md` *(optional, only when a unit needs its own spec/status)* — Notes, outline, or open review items for one chapter.
- **Method (`living/method/`):**
  - `playbook.md` — Fast-path vs. outline-first flow, what to ask per new unit (with prior defaults), verification steps.
  - `conventions.md` — Layout invariants (navigation bar, footer, CTA format), terminology glossary, banned phrasing.
  - `references.md` — `gold` chapters to imitate vs. `avoid` chapters not to copy.
- **Version rhythm:** `0.1` builds the first unit ad hoc until you love it → `/new-version` distills conventions and extracts `shared/` components → `0.2`, `0.3`, … add new units and refine earlier ones.

## 2. Software Product or Specialized Kit (Web App, Bot, Agent, or Kit-Maker)

- **Product docs (`living/product/`):**
  - `prd.md` — Problem, users, core flows, scope and exclusions.
  - `data-model.md` — Business concepts and relationships in plain nouns before SQL/schemas.
  - `ux.md` — Screen or conversation flow inventory, empty/error states, key screens.
  - `architecture.md` & `server.md` — Stack tailored to `profile.md`, deployment layout, allocated ports/services (secrets stay in `kandoo_docs/secrets/`).
  - *For a specialized Kit (e.g., `web-app-kit-maker`):* `kit-spec.md`, command inventory, and verification plan; the Kit repository itself is the product.
- **Method (`living/method/`):**
  - `playbook.md` — Spec-before-code checkpoints, prototype/rehearsal gates, automated + human acceptance checks.
  - `conventions.md` — Coding, design, deployment, and naming preferences.
- **Version rhythm:** `0.1` converges living specs and ships the MVP → `0.2`, `0.3`, … add features or new surfaces (such as a bot or agent interface on the same product) by updating `living/product/` first.

## 3. Creative / Media Production (Animation, Film, Slide Deck)

- **Product docs (`living/product/`):**
  - `story.md` — Complete editable prose story/script and pacing notes.
  - `visual-style.md` — Palette, typography, camera/framing rules, voice choices.
  - `characters/` & `sequences/` — Per-character sheets and per-sequence status/prompts.
- **Method (`living/method/`):**
  - `playbook.md` — Visual/asset approval order, manual external generation handoffs (exact prompt, return folder, resume cue), representative scene/slide test before full production.
  - `conventions.md` — Prompt patterns, aspect ratio, audio timing, export settings.
- **Version rhythm:** `0.1` locks style and proves Sequence 1 (or a representative slide) → `/new-version` captures prompt/asset lessons → `0.2+` produces remaining sequences and final delivery.

## 4. Pure One-Off Task (Custom Script, Analysis Report, Single Landing Page)

- **Product docs (`living/product/`):**
  - `spec.md` — One-page goal, inputs, expected output, and acceptance check.
- **Method (`living/method/`):** Leave minimal or empty — no recurring method needed.
- **Version rhythm:** Everything completes cleanly inside `0.1` through the analysis protocol; no need to run `/new-version`.
