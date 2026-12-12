---
name: deliverables
description: Define every external deliverable's audience, format, scope, structure, and verification contract in docs/living/deliverables.md.
---

# /deliverables

Specify every external, audience-facing output that will live under root `deliverables/` before writing detailed specs or building anything.

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/deliverables.md`, `docs/living/roadmap.md`, and `docs/living/method/`.

## 1. Draft each deliverable's 6-field contract

1. Check `docs/living/sources.md` for any prior `deliverables.md` baseline or `sample` reference outputs mapped to `/deliverables`.
2. For every external deliverable this Project will produce (for example: an executive proposal, an interactive demo, a web application, a translated book, or a Specialized Kit), propose a crisp **6-field brief**:
   - **Path & Exact Format:** target path under `deliverables/` and exact output format (for example: Markdown, standalone HTML, web application, or an explicitly requested export format).
   - **Audience & Voice:** who reads or uses it, language/direction (LTR/RTL), expected tone, and technical depth or jargon limits.
   - **Core Value / Thesis:** the 1–3 messages or outcomes that must land clearly.
   - **Explicit IN / OUT Scope:** what belongs inside and what stays strictly out (recording deferred items in `docs/living/roadmap.md`).
   - **Structure / Key Components:** ordered sections, screens, or modules tailored to the audience.
   - **Agreed Verification Checks:** **semantic verification criteria first** (how a fresh reader judges audience fit, clarity, and zero leakage), followed by **only** the automated tests, builds, or visual checks explicitly agreed with the user.
   - *(Optional)* **Build References:** clean sample files or existing code/asset paths from `docs/living/sources.md` that `/build` may consult for this deliverable.
3. **Compact example:**
   - *Deliverable: `guide`* → Path & Exact Format: `deliverables/guide/onboarding-guide.md` (Markdown) · Audience & Voice: new team members, plain everyday English, minimal internal jargon · Core Value: get a new hire productive in 15 minutes · IN: quick setup, key concepts, first task walkthrough · OUT: internal architecture history, HR policies · Structure: 1-minute overview → key concepts → step-by-step setup → first task · Verification: fresh-eyes semantic audit plus link check.

## 2. Run focused review rounds

4. Determine the active record folder:
   - During `initial`: create or reuse the next sequentially numbered stage folder **`docs/initial/<NN>-deliverables/`** (typically `04-deliverables/`).
   - During post-initial versions (`v1.1`+): use the active **`docs/versions/vX.Y/`** folder.
5. Open the next numbered analysis file (`NN-analysis-deliverables.md`) presenting each proposed deliverable brief, any **`⚠️ Concerns`** (for example, conflicting audiences packed into one document or unclear format expectations), **Assumptions**, and **Questions** (each with a recommendation and blank **Answer:** field).
6. Update `docs/living/status.md` (`Pending review:`, `Current focus:`, `🔵 /deliverables` on the Progress Rail during `initial`, and `Next action:`), commit with `Source: assistant`, push if backup is enabled, link the analysis file, invite inline comments and `done` (`نوشتم`), and show the Progress Rail.
7. On submission, checkpoint with `Source: user`. If **any** new comment, disputed assumption, or unresolved question exists, open `(NN+1)-analysis-deliverables.md` rather than writing `docs/living/deliverables.md` early.

## 3. Converge and hand off

8. Once converged with zero remaining comments, disputed assumptions, or open questions:
   - Write the converged contracts cleanly into **`docs/living/deliverables.md`** (marking each new deliverable `Status: planned`) and update `docs/living/roadmap.md` if future-phase items were deferred.
   - Update `docs/living/status.md` (`Pending review: none`, dated history entry; during `initial`, mark `✅ /deliverables`, populate each deliverable inside `/build (<slug> ⬜, ...)` on the Progress Rail, and set `Next action: /specs <first-planned-spec>`; during `v1.1`+, set `Next action:` to the active version's next step).
   - Commit with `Source: assistant` and push if backup is enabled.
9. Stop cleanly — never jump ahead into `/specs` or `/build`. Hand off with:
   - **Comment:** Link `docs/living/deliverables.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
   - **Continue:** During `initial`, run **`/specs`** (or **`/specs <first-spec>`**), noting a fresh session is welcome; during `v1.1`+, continue the active iteration or run `/build`,
   - Updated Progress Rail and standard command footer.
