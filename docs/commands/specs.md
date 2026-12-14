---
name: specs
description: Analyze and write or update a planned living product spec in docs/living/product/ (optional spec name argument).
---

# /specs

Analyze and converge one planned living product specification inside `docs/living/product/`. Accepts an optional argument naming the target spec (for example, `/specs prd` or `/specs architecture`).

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/deliverables.md`, `docs/living/roadmap.md`, `docs/living/method/`, and any already-written specs in `docs/living/product/`.

## 1. Select the target spec

1. Determine which single spec in `docs/living/product/` this run targets:
   - If the user passed a spec name (for example, `/specs architecture` or `/specs units/ch01`), normalize to its path (`architecture.md` or `units/ch01.md`).
   - If invoked with no argument:
     - During a **Major version (`vX.0`)**, pick the **next unfinished spec scheduled for the active major version** in `docs/living/method/playbook.md` (and tracked on the Progress Rail in `docs/living/status.md`). If `v2.0+` explicitly schedules zero new or revised specs in `playbook.md`, mark any bypassed earlier `⬜` stages and `/specs` as `⏭️` without creating an empty folder, commit with `Source: assistant`, and hand off to fresh-session `/build`. If all scheduled specs are already `✅`, report completion and invite fresh-session `/build <first-deliverable>`. If no spec list exists yet for `v1.0` in `playbook.md`, pause and invite `/method` (or confirm the single spec name to write).
     - During a **Minor version (`vX.Y`, `Y > 0`)**, ask which existing spec in `docs/living/product/` to revise (or which new spec to add).
2. Inspect `docs/living/sources.md`: if any existing product docs or codebase paths are mapped to `/specs`, read them carefully (excluding `secrets/` and `avoid`-tagged items) before drafting analysis.
3. **Example focus:** Keep each spec strictly focused on its own concern — `prd.md` covers users, flows, and scope; `data-model.md` covers plain-noun entities and relationships; `architecture.md` covers components, boundaries, and stack tailored to `docs/living/profile.md` (citing real machine/network facts). Never dump external marketing prose or unrelated specs into one file.

## 2. Run focused review rounds

4. Determine the active record folder from `Active phase` (`vX.Y`) in `docs/living/status.md` (flattening `/` to `-` in nested spec paths such as `units/ch01.md` → `units-ch01`):
   - **Major version (`vX.0`):** create or reuse the next sequentially numbered stage subfolder **`docs/versions/vX/vX.0/<NN>-specs-<slug>/`** (for example, `05-specs-prd/`, `06-specs-architecture/`).
   - **Minor version (`vX.Y`, `Y > 0`):** use the active flat folder **`docs/versions/vX/vX.Y/`**.
5. Open the next numbered analysis file (`NN-analysis-<slug>.md`) using exact terminology from `docs/living/glossary.md` (when revising an existing spec in `v2.0+` or a Minor version, preserve unchanged sections and focus analysis on the deltas):
   - **What I need from you** (2–4 lines)
   - **Analysis** (proposed design/structure, trade-offs, capability fit citing `profile.md`, and any **`⚠️ Concerns`**)
   - **Assumptions** and **Questions** (only non-obvious decisions, each with a recommendation and blank **Answer:** field).
6. Update `docs/living/status.md` (`Pending review:`, `Current focus:`, during Major versions `vX.0` marking any bypassed earlier `⬜` stages as `⏭️` in `v2.0+` and marking `🔵 /specs` with `<slug> 🔵` on the Progress Rail, and `Next action:`), commit with `Source: assistant`, push if backup is enabled, link the analysis file, invite inline comments and `done` (`نوشتم`), and show the Progress Rail.
7. On submission, follow `docs/constitution/protocol.md` §5 strictly: checkpoint with `Source: user`, and if **any** new comment, disputed assumption, or unresolved question exists, open the next sequentially numbered `NN-analysis-<slug>.md` rather than writing `docs/living/product/<slug>.md` prematurely.

## 3. Converge and stop cleanly (Strict No-Jumping Rule)

8. Once converged with zero remaining comments, disputed assumptions, or open questions:
   - Write or update **`docs/living/product/<slug>.md`** cleanly (using exact terms from `docs/living/glossary.md`, zero raw review history).
   - Update `docs/living/product/README.md` index if needed. Update `docs/living/glossary.md`, `docs/living/deliverables.md`, or `docs/living/roadmap.md` only if converged decisions explicitly added terms, adjusted deliverable scope, or deferred future work.
   - Update `docs/living/status.md` (`Pending review: none`, dated history entry; during Major versions `vX.0`, mark `<slug> ✅` on the Progress Rail — and `✅ /specs` once all specs scheduled for this major version are done — and set `Next action:` to the next unfinished `/specs <next>` or `/build <first-deliverable>`; during Minor versions `vX.Y`, set `Next action:` to the active iteration's next step).
   - Commit with `Source: assistant` and push if backup is enabled.
9. **Stop cleanly — NEVER jump into building a deliverable under `deliverables/` during `/specs`!** Hand off with:
   - **Comment:** Link `docs/living/product/<slug>.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
   - **Continue:** During Major versions `vX.0`, run **`/specs <next-spec>`** (fresh or same session), OR — once all scheduled specs for this major version are complete — **start a fresh session and run `/build <first-deliverable>`** for clean-room deliverable production; during Minor versions `vX.Y`, continue the active iteration or run `/build`,
   - Updated Progress Rail and standard command footer.
