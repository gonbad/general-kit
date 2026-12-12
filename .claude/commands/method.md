---
name: method
description: Agree on the working method and the ordered list of required living product specs in docs/living/method/.
---

# /method

Define (or adapt from `docs/living/sources.md`) how this Project works — especially the **ordered list of living product specs** under `docs/living/product/` that will appear on the Progress Rail — plus standing conventions and verification baselines.

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, and `docs/living/method/`.

## 1. Check existing sources or calibrate from examples

1. Inspect `docs/living/sources.md`:
   - If a prior Kit-based Project supplies `living/method/` (`playbook.md`, `conventions.md`, `references.md`) for `/method`, read it (strictly excluding `secrets/` and `avoid`-tagged outputs unless explicitly instructed) and propose adapting its spec list, conventions, and checks as the starting default for this Project.
   - If no prior method is supplied, calibrate the planned product spec list from `docs/constitution/examples.md` and the concise baselines below (typically **2–5 focused living specs**, each owning one clear concern):
     - **Software Product (4–5 specs):** `prd.md` → `data-model.md` → `ux.md` → `edge-cases.md` → `architecture.md` *(fewer for a compact tool; add `server.md` if self-hosted).*
     - **Serialized Course / Book / Blog Series (2–3 specs):** `mission.md` → `map.md` *(plus optional per-unit specs under `product/units/`).*
     - **Creative / Media Production (2–3 specs):** `story.md` → `visual-style.md` *(plus `characters/` or `sequences/` when multi-scene).*
     - **Major Standalone Deliverable or Specialized Kit (1–2 specs):** `architecture.md` *(or `kit-spec.md`; plus `ux.md` if an interactive demo accompanies the deliverable).*
2. Tailor tooling, testing, and deployment defaults to the real capabilities recorded in `docs/living/profile.md` (citing the relevant machine/network/host fact).

## 2. Run focused review rounds

3. Determine the active record folder:
   - During `initial`: create or reuse the next sequentially numbered stage folder **`docs/initial/<NN>-method/`** (typically `03-method/`).
   - During post-initial versions (`v1.1`+): use the active **`docs/versions/vX.Y/`** folder.
4. Open the next numbered analysis file (`NN-analysis-method.md`) proposing:
   - **Planned product specs & order** (exact filenames under `docs/living/product/` and a one-line scope for each, which will populate the Progress Rail),
   - **Standing conventions, anti-patterns, verbosity/pace, and any pre-authorizations** (`conventions.md`),
   - **Reference exemplars** (`gold` / `avoid` items from `docs/living/sources.md`, if any, for `references.md`),
   - **Workflow & verification defaults** (`playbook.md`),
   - Any **`⚠️ Concerns`**, **Assumptions**, and **Questions** (only non-obvious decisions, each with a recommendation and blank **Answer:** field).
5. Update `docs/living/status.md` (`Pending review:`, `Current focus:`, `🔵 /method` on the Progress Rail during `initial`, and `Next action:`), commit with `Source: assistant`, push if backup is enabled, link the analysis file, invite inline comments and `done` (`نوشتم`), and show the Progress Rail.
6. On submission, checkpoint with `Source: user`. If **any** new comment, disputed assumption, or unresolved question exists, open `(NN+1)-analysis-method.md` before updating `docs/living/method/`.

## 3. Converge and hand off

7. Once converged with zero remaining comments, disputed assumptions, or open questions:
   - Write the converged method cleanly into **`docs/living/method/playbook.md`**, **`docs/living/method/conventions.md`**, and **`docs/living/method/references.md`** (keeping `living/method/` reusable and free of secrets).
   - Update `docs/living/status.md` (`Pending review: none`, dated history entry; during `initial`, mark `✅ /method`, populate each planned spec inside `/specs (<slug> ⬜, ...)` on the Progress Rail, and set `Next action: /deliverables`; during `v1.1`+, set `Next action:` to the active version's next step).
   - Commit with `Source: assistant` and push if backup is enabled.
8. Stop cleanly — never jump ahead into another stage. Hand off with:
   - **Comment:** Links to `docs/living/method/playbook.md`, `conventions.md`, and `references.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
   - **Continue:** During `initial`, run **`/deliverables`** (fresh or same session); during `v1.1`+, continue the active iteration,
   - Updated Progress Rail and standard command footer.
