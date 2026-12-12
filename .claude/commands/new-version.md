---
name: new-version
description: Close the active phase or version (curate lessons, Kit feedback, verify, merge/delete branch) and open the next lightweight version (optional change or defect description).
---

# /new-version

Close out the active phase (`initial` representing v1.0, or `vX.Y`) cleanly — curating reusable lessons into `docs/living/method/`, recording any sanitized Kit feedback, merging and deleting the active branch — and open the next lightweight version (`v1.1`, `v1.2`, …).

Accepts an optional argument describing a change request, new feature, or defect/issue (for example, `/new-version fix RTL alignment in header` or `/new-version add export filter`).

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/deliverables.md`, `docs/living/roadmap.md`, and `docs/living/method/`.

## 1. Preflight check

1. Confirm the active phase/version (`initial` or `vX.Y`), active working branch (`initial` or `vX.Y`), and default branch (`main` or `master`).
2. If the user passed a `[description]` argument alongside `/new-version` AND Step 1 or Step 2 needs to pause for review before rollover, preserve that description verbatim (with secret redaction) right away — either inside `docs/initial/<NN>-closeout/00-pending-next-version.md` (during `initial`) or `docs/versions/vX.Y/NN-pending-next-version.md` (during `vX.Y`) committed with `Source: user`, and reference its path in `docs/living/status.md` (`Waiting for user:` / `Next action:`) so it survives across turns or fresh sessions.
3. Check for any pending review files, unresolved inline `COMMENT:` / `نظر:` markers in `docs/initial/`, `docs/versions/vX.Y/`, `docs/living/`, or `deliverables/`, or uncommitted user edits.
   - Resolve any unresolved comments through the review protocol before closing the active phase/version.
4. Verify no untracked secrets or credentials are staged or exposed (`git status`, `git check-ignore`).

## 2. Constitutional lessons curation (bottom-up method improvement)

5. Gather all **Lesson candidates** recorded across the active phase (`docs/initial/`) or version (`docs/versions/vX.Y/`), plus any method updates requested by the user.
6. If candidates or method updates exist:
   - Determine the closeout analysis folder: during `initial`, create or reuse the next sequentially numbered stage subfolder **`docs/initial/<NN>-closeout/`**; during `vX.Y`, use the active `docs/versions/vX.Y/` folder.
   - Open the next numbered analysis file (`NN-analysis-lessons.md`) proposing updates to:
     - `docs/living/method/playbook.md` (planned spec blueprint, intake defaults, workflow, verification checks),
     - `docs/living/method/conventions.md` (standing preferences `[observed once]` vs. `[confirmed]`, anti-patterns, repetition misses, verbosity/pace, pre-authorizations),
     - `docs/living/method/references.md` (`gold` exemplars to imitate vs. `avoid` outputs not to copy),
     - shared helpers or automated tests when repetition justifies refactoring.
   - Include a brief sanity replay (*"would this updated playbook have caught the issues in this version?"*).
   - Update `docs/living/status.md` (`Pending review:`), commit (`Source: assistant`), and converge through the normal review protocol before modifying `docs/living/method/`.
7. If there are no lesson candidates (or the user asks to skip lessons), confirm and proceed directly.

## 3. Sanitized Kit feedback check

8. Review whether the closing phase/version exposed any General Kit protocol or command friction.
9. If applicable (or requested by the user), create a uniquely named Markdown note under `docs/feedback/` (for example, `YYYY-MM-DD-<slug>.md`) recording: Kit version from `docs/constitution/workspace.md`, affected rule or command, expected vs. observed behavior, impact, and a sanitized example (zero secrets, tokens, personal paths, or private product data). Return the file path for manual handover.

## 4. Final verification and Git branch rollover

10. Run the agreed final verification checks listed in `docs/living/method/playbook.md` and `docs/living/deliverables.md`. Report real evidence honestly; never claim checks that did not run.
11. Commit all converged closeout changes on the active branch with trailer `Source: assistant`.
12. Determine the next version identifier:
    - Right after `initial` (v1.0): default to **`v1.1`** (or an explicit version requested by the user, such as `v2.0`).
    - After `vX.Y`: default to **`vX.(Y+1)`** (or user-specified version).
13. **Irreversibility check:** If merging/pushing the default branch (`main`/`master`) triggers a live deployment or external publication, confirm explicitly once unless pre-authorized in `docs/living/method/conventions.md`.
14. Execute the branch transition cleanly:
    - Switch to the default branch (`main`/`master`), merge the active branch (`initial` or `vX.Y`), push the default branch to the verified user-owned remote when backup is enabled (verifying the remote ref), and delete the merged working branch locally (and on the remote if it was pushed).
    - Create and switch to the new working branch **`v<NEXT>`** (for example `v1.1`) from the updated default branch.
    - Create the flat version folder **`docs/versions/v<NEXT>/`**.

## 5. Open the next lightweight version (with or without argument)

Post-initial versions (`v1.1`, `v1.2`, …) are lightweight change iterations inside a single flat folder — they do not force re-running the full `initial` stage pipeline, while `/specs <name>` and `/build <name>` remain available whenever needed.

15. **If a description/defect argument was supplied (directly or preserved in Step 2):**
    - Save the description verbatim (with secret redaction) as **`docs/versions/v<NEXT>/00-input.md`** and commit with `Source: user`.
    - Inspect the affected files, specs, deliverables, or failing outputs.
    - Immediately open **`docs/versions/v<NEXT>/01-analysis-<slug>.md`** — if the input reports a defect or friction, classify its root cause honestly (**product defect** vs. **Project method gap** vs. **Kit issue**) before proposing the fix.
    - Update `docs/living/status.md` (`Active phase: v<NEXT>`, `Active branch: v<NEXT>`, `Current focus: v<NEXT> analysis`, `Active input: docs/versions/v<NEXT>/00-input.md`, `Pending review: docs/versions/v<NEXT>/01-analysis-<slug>.md`, `Next action: review 01-analysis-<slug>.md and reply done`, replace `## Progress` with the post-initial version summary, append dated closeout entry in `## History`), commit with `Source: assistant`, push `v<NEXT>` if backup enabled, and hand off for review.
16. **If invoked with NO argument:**
    - Create a short deletable **`docs/versions/v<NEXT>/00-input.md`** (written in `Document language` from `docs/living/profile.md`) asking the user to delete the guide and describe what they want to change, add, or fix in `v<NEXT>` (or paste a voice transcript), then save and reply `done` (`نوشتم`).
    - Update `docs/living/status.md` (`Active phase: v<NEXT>`, `Active branch: v<NEXT>`, `Current focus: v<NEXT> input`, `Active input: docs/versions/v<NEXT>/00-input.md`, `Pending review: none`, `Next action: describe v<NEXT> changes in 00-input.md and reply done`, replace `## Progress` with the post-initial version summary, append dated closeout entry in `## History`), commit with `Source: assistant`, push `v<NEXT>` if backup enabled, and hand off summarizing what closed, any lessons applied, any Kit feedback note path, the verified merge/rollover, and inviting input in `docs/versions/v<NEXT>/00-input.md`. Show the standard command footer.
