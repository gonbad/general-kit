---
name: new-version
description: Close the active version (curate lessons, Kit feedback, verify, merge/delete branch) and open the next Minor (vX.Y) or Major (vX.0) version.
---

# /new-version

Close out the active version (`vX.Y`) cleanly — curating reusable lessons into `docs/living/method/`, recording any sanitized Kit feedback, merging and deleting the active branch — and open either:
- **Next Minor version (`vX.(Y+1)`, e.g., `v1.1`, `v1.2`, `v2.1`):** Lightweight flat folder `docs/versions/vX/vX.(Y+1)/` for fixes, incremental features on existing deliverables, or method refinements.
- **Next Major version (`v(X+1).0`, e.g., `v2.0`, `v3.0`):** Staged folder `docs/versions/v(X+1)/v(X+1).0/` for introducing a brand-new external deliverable or major phase that requires its own spec set and verification workflow (running faster in delta mode with skippable stages `⏭️`).

Accepts an optional argument:
- Minor change or defect description (for example, `/new-version fix RTL alignment in header`),
- Explicit Major kickoff or target version (for example, `/new-version major`, `/new-version v2.0`, or `/new-version major build interactive demo`).

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/deliverables.md`, `docs/living/roadmap.md`, and `docs/living/method/`.

## 1. Preflight check

1. Confirm the active version (`vX.Y`), active version folder (`docs/versions/vX/vX.0/` for Major or `docs/versions/vX/vX.Y/` for Minor), active working branch (`vX.Y`), and default branch (`main` or `master`).
2. If the user passed a `[description]` or `major`/`v(X+1).0` argument alongside `/new-version` AND Step 1 or Step 2 needs to pause for review before rollover, preserve that request verbatim (with secret redaction) right away — as the next sequentially numbered `NN-pending-next-version.md` inside `docs/versions/vX/vX.0/<NN>-closeout/` (when closing Major `vX.0`) or `docs/versions/vX/vX.Y/` (when closing Minor `vX.Y`) committed with `Source: user`, and reference its path in `docs/living/status.md` (`Waiting for user:` / `Next action:`) so it survives across turns or fresh sessions.
3. Check for any pending review files, unresolved inline `COMMENT:` / `نظر:` markers in the active version folder, `docs/living/`, or `deliverables/`, or uncommitted user edits.
   - Resolve any unresolved comments through the review protocol before closing the active version.
4. Verify no untracked secrets or credentials are staged or exposed (`git status`, `git check-ignore`).

## 2. Constitutional lessons curation (bottom-up method improvement)

5. Gather all **Lesson candidates** recorded across the active version folder (`docs/versions/vX/vX.0/` or `docs/versions/vX/vX.Y/`), plus any method updates requested by the user.
6. If uncurated candidates or method updates exist:
   - Determine the closeout analysis folder: when closing Major `vX.0`, create or reuse the next sequentially numbered stage subfolder **`docs/versions/vX/vX.0/<NN>-closeout/`**; when closing Minor `vX.Y` (`Y > 0`), use the active **`docs/versions/vX/vX.Y/`** folder.
   - Open the next numbered analysis file (`NN-analysis-lessons.md`) proposing updates to:
     - `docs/living/method/playbook.md` (planned spec blueprint, intake defaults, workflow, verification checks),
     - `docs/living/method/conventions.md` (standing preferences `[observed once]` vs. `[confirmed]`, anti-patterns, repetition misses, verbosity/pace, pre-authorizations),
     - `docs/living/method/references.md` (`gold` exemplars to imitate vs. `avoid` outputs not to copy),
     - shared helpers or automated tests when repetition justifies refactoring.
   - Include a brief sanity replay (*"would this updated playbook have caught the issues in this version?"*).
   - Update `docs/living/status.md` (`Pending review:`), commit (`Source: assistant`), and converge through the normal review protocol before modifying `docs/living/method/`. Once `NN-analysis-lessons.md` converges and `docs/living/method/` is updated and committed, continue cleanly into Steps 3–5 (resolving any inline comments left on `docs/living/method/` first if applicable).
7. If there are no uncurated lesson candidates (or the user asks to skip lessons), confirm and proceed directly.

## 3. Sanitized Kit feedback check

8. Review whether the closing version exposed any General Kit protocol or command friction.
9. If applicable (or requested by the user), create a uniquely named Markdown note under `docs/feedback/` (for example, `YYYY-MM-DD-<slug>.md`) recording: Kit version from `docs/constitution/workspace.md`, affected rule or command, expected vs. observed behavior, impact, and a sanitized example (zero secrets, tokens, personal paths, or private product data). Return the file path for manual handover.

## 4. Final verification, Minor vs. Major selection, and Git branch rollover

10. Run the agreed final verification checks listed in `docs/living/method/playbook.md` and `docs/living/deliverables.md`. Report real evidence honestly; never claim checks that did not run.
11. Commit all converged closeout changes on the active branch with trailer `Source: assistant`.
12. Determine the next version identifier (`vNEXT`) and type (**Minor** vs. **Major**) before switching branches, inspecting any argument supplied directly or preserved in Step 2's `*-pending-next-version.md`:
    - **Explicit Major:** If the user passed `major` or an explicit `v(X+1).0` (for example, `/new-version major` or `/new-version v2.0 build demo`), select **Major `v(X+1).0`**.
    - **Explicit description implying a new deliverable:** If the user passed a description without `major` that clearly introduces a brand-new external deliverable or matches a queued next-phase deliverable in `docs/living/roadmap.md`, ask once in chat recommending **Major `v(X+1).0`** (vs. **Minor `vX.(Y+1)`**) before branch rollover.
    - **Explicit Minor fix/change description:** If the user passed a clear fix or incremental adjustment to an existing deliverable (for example, `/new-version fix header alignment`), select **Minor `vX.(Y+1)`** directly.
    - **Invoked with NO argument:** Ask **one crisp question in chat** before branch rollover: whether to open **Minor `vX.(Y+1)`** (recommended default for fixes/updates to existing deliverables) or **Major `v(X+1).0`** (for a new external deliverable or major phase — citing any queued next-phase deliverable in `docs/living/roadmap.md`).
13. **Irreversibility check:** If merging/pushing the default branch (`main`/`master`) triggers a live deployment or external publication, confirm explicitly once unless pre-authorized in `docs/living/method/conventions.md`.
14. Execute the branch transition cleanly:
    - Switch to the default branch (`main`/`master`), merge the active branch (`vX.Y`), push the default branch to the verified user-owned remote when backup is enabled (verifying the remote ref), and delete the merged working branch locally (and on the remote if it was pushed).
    - Create and switch to the new working branch **`vNEXT`** (`vX.(Y+1)` for Minor, or `v(X+1).0` for Major) from the updated default branch.
    - Create the matching version folder:
      - **Minor (`vX.(Y+1)`):** flat folder **`docs/versions/vX/vX.(Y+1)/`**.
      - **Major (`v(X+1).0`):** staged folder **`docs/versions/v(X+1)/v(X+1).0/01-intake/`**.

## 5. Open the next version (Minor or Major)

### A. Opening a Minor version (`vX.(Y+1)` — flat lightweight iteration)

Minor versions handle fixes, revisions, and incremental changes inside one flat folder without re-running the full stage pipeline. Any spec, contract, or convention change is updated in `docs/living/` before running clean-room `/build <name>`; for a pure implementation bug fix converged in `docs/versions/vX/vX.(Y+1)/` where no living spec changes, either add the regression invariant to `docs/living/` before `/build` or apply the converged fix directly during the Minor iteration, running the same fresh-eyes semantic audit + agreed verification checks and recording `NN-build-report-<slug>.md`:

15. **If a description/defect argument was supplied (directly or preserved in Step 2's `*-pending-next-version.md`):**
    - Save the description verbatim (with secret redaction) as **`docs/versions/vX/vX.(Y+1)/00-input.md`** and commit with `Source: user`.
    - Inspect the affected files, specs, deliverables, or failing outputs.
    - Immediately open **`docs/versions/vX/vX.(Y+1)/01-analysis-<slug>.md`** — if the input reports a defect or friction, classify its root cause honestly (**product defect** vs. **Project method gap** vs. **Kit issue**) before proposing the fix.
    - Update `docs/living/status.md` (`Lifecycle: active`, `Active phase: vX.(Y+1)`, `Active branch: vX.(Y+1)`, `Current focus: vX.(Y+1) analysis`, `Active input: docs/versions/vX/vX.(Y+1)/00-input.md`, `Pending review: docs/versions/vX/vX.(Y+1)/01-analysis-<slug>.md`, `Waiting for user: none`, `Next action: review 01-analysis-<slug>.md and reply done`, replace `## Progress` with the Minor version summary, append dated closeout entry in `## History`), commit with `Source: assistant`, push `vX.(Y+1)` if backup enabled, and hand off summarizing what closed, any lessons applied, any Kit feedback note path, the verified merge/rollover, and linking `01-analysis-<slug>.md` for review. Show the standard command footer.
16. **If opened with NO description:**
    - Create a short deletable **`docs/versions/vX/vX.(Y+1)/00-input.md`** (written in `Document language` from `docs/living/profile.md`) asking the user to delete the guide and describe what they want to change, add, or fix in `vX.(Y+1)` (or paste a voice transcript), then save and reply `done` (`نوشتم`).
    - Update `docs/living/status.md` (`Lifecycle: active`, `Active phase: vX.(Y+1)`, `Active branch: vX.(Y+1)`, `Current focus: vX.(Y+1) input`, `Active input: docs/versions/vX/vX.(Y+1)/00-input.md`, `Pending review: none`, `Waiting for user: none`, `Next action: describe vX.(Y+1) changes in 00-input.md and reply done`, replace `## Progress` with the Minor version summary, append dated closeout entry in `## History`), commit with `Source: assistant`, push `vX.(Y+1)` if backup enabled, and hand off summarizing what closed, any lessons applied, any Kit feedback note path, the verified merge/rollover, and inviting input in `docs/versions/vX/vX.(Y+1)/00-input.md`. Show the standard command footer.

### B. Opening a Major version (`v(X+1).0` — staged delta-aware kickoff)

Major versions reuse existing languages, `profile.md`, Git backup, and converged `docs/living/` documents — running faster by focusing only on new or revised deliverables, specs, and checks, and allowing unchanged stages to be skipped cleanly (`⏭️`):

17. **If a goal/deliverable description was supplied alongside `major` / `v(X+1).0` (directly or preserved in Step 2's `*-pending-next-version.md`):**
    - Save the description verbatim (with secret redaction) as **`docs/versions/v(X+1)/v(X+1).0/01-intake/00-input.md`** and commit with `Source: user`.
    - Run delta intake immediately (following `/start` §5 Steps 13–14 for `v2.0+`, including inspecting any newly dropped materials in `existing/` or external paths):
      - If new external sources or scope require clarification, open `docs/versions/v(X+1)/v(X+1).0/01-intake/01-analysis-intake.md` and update `docs/living/status.md` (`Lifecycle: intake`, `Active phase: v(X+1).0`, `Active branch: v(X+1).0`, `Current focus: 01-intake`, `Active input: docs/versions/v(X+1)/v(X+1).0/01-intake/00-input.md`, `Pending review: docs/versions/v(X+1)/v(X+1).0/01-intake/01-analysis-intake.md`, `Waiting for user: none`, `Progress: 🔵 01-intake · ⬜ /glossary · ⬜ /method · ⬜ /deliverables · ⬜ /specs · ⬜ /build`, `Next action: review 01-analysis-intake.md and reply done`, append dated closeout entry in `## History`).
      - If delta intake converges immediately, update `docs/living/sources.md` if goals or sources expanded, compare against existing `docs/living/glossary.md`, `docs/living/method/`, and `docs/living/deliverables.md` to recommend which stages need updates vs. can be skipped (`⏭️`), and update `docs/living/status.md` (`Lifecycle: active`, `Active phase: v(X+1).0`, `Active branch: v(X+1).0`, `Current focus: 01-intake complete`, `Active input: docs/versions/v(X+1)/v(X+1).0/01-intake/00-input.md`, `Pending review: none`, `Waiting for user: none`, `Progress: ✅ 01-intake · ⬜ /glossary · ⬜ /method · ⬜ /deliverables · ⬜ /specs · ⬜ /build`, `Next action: <recommended next stage command>`, append dated closeout entry in `## History`).
    - Commit with `Source: assistant`, push `v(X+1).0` if backup enabled, and hand off summarizing what closed, any lessons applied, any Kit feedback note path, the verified merge/rollover, and the intake outcome / next stage. Show the standard command footer.
18. **If opened with NO description:**
    - Create a short deletable **`docs/versions/v(X+1)/v(X+1).0/01-intake/00-input.md`** (written in `Document language` from `docs/living/profile.md`) asking the user to delete the guide and describe the new external deliverable(s) or major phase goal for `v(X+1).0` — plus any new existing materials added to `existing/` or external local paths — then save and reply `done` (`نوشتم`).
    - Update `docs/living/status.md` (`Lifecycle: intake`, `Active phase: v(X+1).0`, `Active branch: v(X+1).0`, `Current focus: 01-intake`, `Active input: docs/versions/v(X+1)/v(X+1).0/01-intake/00-input.md`, `Pending review: none`, `Waiting for user: none`, `Progress: 🔵 01-intake · ⬜ /glossary · ⬜ /method · ⬜ /deliverables · ⬜ /specs · ⬜ /build`, `Next action: describe v(X+1).0 deliverable/phase goal in 01-intake/00-input.md and reply done`, append dated closeout entry in `## History`), commit with `Source: assistant`, push `v(X+1).0` if backup enabled, and hand off summarizing what closed, any lessons applied, any Kit feedback note path, the verified merge/rollover, and inviting input in `docs/versions/v(X+1)/v(X+1).0/01-intake/00-input.md`. When the user replies `done`, complete delta intake and stage triage per `/start` §5 (`v2.0+`). Show the standard command footer.
