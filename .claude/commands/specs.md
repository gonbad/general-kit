---
name: specs
description: Analyze and write or update a planned living product spec in docs/living/product/ (optional spec name argument).
---

# /specs

Analyze and converge one planned living product specification inside `docs/living/product/`. Accepts an optional argument naming the target spec (for example, `/specs prd` or `/specs architecture`).

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/deliverables.md`, `docs/living/roadmap.md`, `docs/living/method/`, and any already-written specs in `docs/living/product/`.

## 1. Select the target spec

1. Determine which single spec in `docs/living/product/` this run targets:
   - If the user passed a spec name (for example, `/specs architecture`), normalize to its slug (`architecture.md`).
   - If invoked with no argument, pick the **next unfinished planned spec** listed in `docs/living/method/playbook.md` (and tracked on the Progress Rail in `docs/living/status.md`).
   - If no spec list exists yet in `playbook.md`, pause and invite `/method` (or confirm the single spec name to write).
2. Inspect `docs/living/sources.md`: if any existing product docs or codebase paths are mapped to `/specs`, read them carefully (excluding `secrets/` and `avoid`-tagged items) before drafting analysis.
3. **Example focus:** Keep each spec strictly focused on its own concern — `prd.md` covers users, flows, and scope; `data-model.md` covers plain-noun entities and relationships; `architecture.md` covers components, boundaries, and stack tailored to `docs/living/profile.md` (citing real machine/network facts). Never dump external marketing prose or unrelated specs into one file.

## 2. Run focused review rounds

4. Determine the active record folder:
   - During `initial`: create or reuse the next sequentially numbered stage subfolder **`docs/initial/<NN>-specs-<slug>/`** (for example, `05-specs-prd/`, `06-specs-architecture/`).
   - During post-initial versions (`v1.1`+): use the active **`docs/versions/vX.Y/`** folder.
5. Open the next numbered analysis file (`NN-analysis-<slug>.md`) using exact terminology from `docs/living/glossary.md`:
   - **What I need from you** (2–4 lines)
   - **Analysis** (proposed design/structure, trade-offs, capability fit citing `profile.md`, and any **`⚠️ Concerns`**)
   - **Assumptions** and **Questions** (only non-obvious decisions, each with a recommendation and blank **Answer:** field).
6. Update `docs/living/status.md` (`Pending review:`, `Current focus:`, marking `<slug> 🔵` on the Progress Rail during `initial`, and `Next action:`), commit with `Source: assistant`, push if backup is enabled, link the analysis file, invite inline comments and `done` (`نوشتم`), and show the Progress Rail.
7. On submission, follow `docs/constitution/protocol.md` §5 strictly: checkpoint with `Source: user`, and if **any** new comment, disputed assumption, or unresolved question exists, open `(NN+1)-analysis-<slug>.md` rather than writing `docs/living/product/<slug>.md` prematurely.

## 3. Converge and stop cleanly (Strict No-Jumping Rule)

8. Once converged with zero remaining comments, disputed assumptions, or open questions:
   - Write or update **`docs/living/product/<slug>.md`** cleanly (using exact terms from `docs/living/glossary.md`, zero raw review history).
   - Update `docs/living/product/README.md` index if needed. Update `docs/living/glossary.md`, `docs/living/deliverables.md`, or `docs/living/roadmap.md` only if converged decisions explicitly added terms, adjusted deliverable scope, or deferred future work.
   - Update `docs/living/status.md` (`Pending review: none`, dated history entry; during `initial`, mark `<slug> ✅` on the Progress Rail — and `✅ /specs` once all planned specs are done — and set `Next action:` to the next unfinished `/specs <next>` or `/build <first-deliverable>`; during `v1.1`+, set `Next action:` to the active version's next step).
   - Commit with `Source: assistant` and push if backup is enabled.
9. **Stop cleanly — NEVER jump into building a deliverable under `deliverables/` during `/specs`!** Hand off with:
   - **Comment:** Link `docs/living/product/<slug>.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
   - **Continue:** During `initial`, run **`/specs <next-spec>`** (fresh or same session), OR — once all planned specs are complete — **start a fresh session and run `/build <first-deliverable>`** for clean-room deliverable production; during `v1.1`+, continue the active iteration or run `/build`,
   - Updated Progress Rail and standard command footer.
