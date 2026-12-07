---
name: new-version
description: Curate lessons into the method, record any Moom feedback, verify and merge the active version branch, delete it, and open the next version.
---

# /new-version

Close out the active Kandoo version `X.Y` cleanly — applying reusable lessons, capturing any Moom feedback note, merging and cleaning up the version branch, and opening `X.(Y+1)`.

From the Kandoo root read `kandoo_docs/constitution/` (`protocol.md`, `workspace.md`), `kandoo_docs/living/profile.md`, `kandoo_docs/living/status.md`, and `kandoo_docs/living/method/`.

## 1. Preflight check

1. Confirm the active `Open Kandoo version` (`X.Y`), default branch (`main` or `master`), and active working branch (normally `kandoo/vX.Y`).
2. Check for any pending review files, unresolved inline `COMMENT:` / `نظر:` markers in `kandoo_docs/versions/X.Y/` or open living docs, or unverified/uncommitted user edits.
   - If the user edited files or sent substantive chat instructions alongside `/new-version`, capture chat input (`NN-user-message.md` with secret redaction) and make the `Moom-Source: user` checkpoint first.
   - Resolve any unresolved comments through the review protocol before closing `X.Y`.
3. Verify no untracked secrets or credentials are staged or exposed (`git status`, `git check-ignore`).

## 2. Constitutional lessons curation (bottom-up method improvement)

4. Gather all **Lesson candidates** recorded across `kandoo_docs/versions/X.Y/` plus any method improvements requested by the user.
5. If candidates or method updates exist:
   - Open a concise numbered analysis round (`NN-analysis-lessons.md`) in `kandoo_docs/versions/X.Y/` proposing updates to:
     - `kandoo_docs/living/method/playbook.md` (intake questions/defaults, steps, living-spec blueprint, verification checks),
     - `kandoo_docs/living/method/conventions.md` (standing preferences `[observed once]` vs. `[confirmed]`, anti-patterns, repetition misses, verbosity/pace, pre-authorizations),
     - `kandoo_docs/living/method/references.md` (`gold` exemplars to imitate vs. `avoid` outputs not to copy),
     - shared code, starters, or automated tests in the repository when repetition justifies refactoring.
   - Include a brief sanity replay ("would this updated playbook have asked the right questions and prevented corrections in `X.Y`?").
   - Converge via the normal review protocol before modifying `living/method/` or shared code.
6. If there are no lesson candidates and the user wants a clean version rollover (or explicitly asks to skip lessons), confirm and proceed directly.

## 3. Sanitized Moom feedback check

7. Review whether `X.Y` exposed any Moom-level protocol or command friction or reusable improvement for Moom itself.
8. If applicable (or requested by the user), append a uniquely named Markdown note under `kandoo_docs/feedback/` recording: Moom version from root `README.md`, affected rule or command, expected vs. observed behavior, impact, and a sanitized example. Exclude all secrets, tokens, personal paths, and private product content. Provide the file path for manual handover.

## 4. Final verification

9. Run the agreed verification and acceptance checks defined in `kandoo_docs/living/method/playbook.md` (or applicable product checks/tests). Report real evidence honestly; do not claim passing checks that did not run.

## 5. Git branch ceremony and next version initialization

10. Commit all converged `X.Y` changes on the active branch (`kandoo/vX.Y`) with trailer `Moom-Source: assistant`.
11. Determine the next version number (default minor increment `X.(Y+1)`, or an explicit version requested by the user such as `1.0`).
12. **Irreversibility check:** If merging/pushing the default branch (`main`/`master`) triggers a live deployment or external publication, confirm explicitly once unless pre-authorized in `kandoo_docs/living/method/conventions.md`.
13. Execute the branch transition cleanly:
    - If currently on a version branch (`kandoo/vX.Y`): switch to the default branch (`main`/`master`), merge `kandoo/vX.Y`, push the default branch to the verified user-owned remote when backup is enabled (verifying the remote ref and any live deployment check), and delete the merged `kandoo/vX.Y` branch locally (and on the remote if it was pushed).
    - If `X.Y` was worked directly on the default branch, push the verified checkpoint when backup is enabled.
    - Create and switch to the new working branch **`kandoo/v<NEXT>`** from the updated default branch.
14. Create `kandoo_docs/versions/<NEXT>/` (add an empty `.gitkeep` inside it so Git tracks the directory cleanly until `00-*` arrives).
15. Update `kandoo_docs/living/status.md` (`Open Kandoo version: <NEXT>`, `Active branch: kandoo/v<NEXT>`, `Current focus: ready for <NEXT>`, `Pending review: none`, append a dated closeout entry in `## History`), commit with `Moom-Source: assistant`, and push `kandoo/v<NEXT>` if backup is enabled.
16. Hand off in the conversation language summarizing what closed in `X.Y`, any lessons applied, any Moom feedback note path, the verified merge/branch rollover, and inviting input for version `<NEXT>`. Show the standard command footer (`/start`, `/new-version`, `/issue`).
