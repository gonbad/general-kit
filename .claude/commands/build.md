---
name: build
description: Build or revise one deliverable inside deliverables/ from a clean-room session reading only docs/living/ (optional deliverable name).
---

# /build

Produce or revise **one external, audience-facing deliverable** inside root `deliverables/`. Accepts an optional deliverable name (for example, `/build proposal` or `/build app`); if omitted, picks the next deliverable in `docs/living/deliverables.md` whose status is not `verified`.

**Recommended:** Run `/build` in a **fresh chat session** so prior planning debates cannot leak into the deliverable.

## 1. Strict Clean-Room Reading Boundary

1. Read **ONLY** the following files:
   - `docs/constitution/` (`protocol.md`, `workspace.md`)
   - `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/deliverables.md`, and `docs/living/method/`
   - Relevant converged product specs under `docs/living/product/`
   - **Build references ONLY:** clean sample outputs or existing code/asset paths explicitly mapped to this target deliverable in `docs/living/deliverables.md` and `docs/living/sources.md`.
2. **STRICT PROHIBITION:** Do **NOT** read file contents inside `docs/initial/` or `docs/versions/` (and never read any external Project's `initial/`, `versions/`, or `secrets/`). Listing directory or file names inside `docs/initial/` or `docs/versions/` solely to assign the next sequential report number in Step 8 is permitted.

## 2. Select target deliverable and validate brief

3. Identify the target deliverable:
   - If the user passed a name (for example, `/build proposal`), match its entry in `docs/living/deliverables.md`.
   - If invoked with no argument, select the first deliverable in `docs/living/deliverables.md` whose `Status:` is not `verified` (`planned` or `built`).
4. Confirm its 6-field contract in `docs/living/deliverables.md` is complete (`Path & Exact Format`, `Audience & Voice`, `Core Value / Thesis`, `Explicit IN / OUT Scope`, `Structure / Key Components`, `Agreed Verification Checks`).
   - If the deliverable has no converged brief yet, **do not guess** — pause and invite the user to run `/deliverables` first.
   - If the user previously left comments on an earlier build (`I commented` / `نظر گذاشتم`), ensure those comments were first reconciled into `docs/living/deliverables.md` and/or `docs/living/product/` before rebuilding clean-room.
   - If any undefaultable fact is missing (brand name, pricing figures, credentials), proceed using clearly marked placeholders and list them under **Waiting for you** in the build report.

## 3. Build cleanly into `deliverables/`

5. Produce or update the deliverable strictly at its agreed path inside **`deliverables/`** (never inside `docs/living/`), following the **Clean-Room Deliverable Rule** (`docs/constitution/protocol.md` §3):
   - Honor the **exact output format** agreed in `docs/living/deliverables.md` — do not add unrequested export formats or extra build toolchains.
   - Write in the target audience's language, voice, and technical depth. Treat `docs/living/product/` strictly as factual references — write naturally for the audience rather than copying internal engineering notes verbatim.
   - **Zero history or negation leakage:** Never state what something is not, what it does not need, or why an alternative was rejected unless `docs/living/deliverables.md` or the user explicitly instructed to include that exclusion for the audience.
   - When adopting code or assets from an existing source (whether inside `existing/` or at an external local path mapped in `docs/living/sources.md`), copy only clean files verified free of nested `.git` directories and secrets.
   - If the deliverable is an independent Git repository registered as a submodule, respect its own repository boundaries and standing pre-authorizations in `docs/living/method/conventions.md`.

## 4. Semantic verification first; agreed checks only

6. **Step A — Mandatory Semantic Fresh-Eyes Audit:**
   - On AI hosts that support subagents, launch a **read-only fresh subagent** given **ONLY** the built deliverable file(s) and its brief from `docs/living/deliverables.md` (zero architecture/history context) asking it to flag:
     1. Audience, tone, or technical-depth mismatches,
     2. Any concept used without reader context (for prose, presentations, or user docs),
     3. Any suspicious negation ("without X", "never Y", "not Z") hinting at hidden debates,
     4. Any section or feature violating explicit IN/OUT scope or missing the core thesis.
   - On AI hosts without subagents, execute that exact same 4-point cold-read audit explicitly.
   - Repair every real defect caught by the audit before proceeding.
7. **Step B — Agreed Mechanical / Automated Checks Only:**
   - Run **only** the automated tests, linters, builds, or visual checks explicitly listed in `docs/living/deliverables.md` (and `docs/living/method/playbook.md`).
   - Record real observed evidence honestly; never claim checks that did not run.

## 5. Record report and hand off

8. Determine the active report folder (listing folder/file names only to compute `NN`):
   - During `initial`: create or reuse the next sequentially numbered stage subfolder **`docs/initial/<NN>-build-<slug>/`** and write the next numbered `NN-build-report.md` summarizing output paths, semantic audit findings, agreed check evidence, and any **Waiting for you** placeholders.
   - During post-initial versions (`v1.1`+): write the next numbered `NN-build-report-<slug>.md` in the active `docs/versions/vX.Y/` folder.
9. Update the deliverable's status in `docs/living/deliverables.md` (`Status: verified` when Step 4 passed with zero unresolved blockers; `Status: built` if placeholders or pending manual checks remain) and update `docs/living/status.md` (`Pending review: none`, dated history entry; during `initial`, mark `<slug> ✅` on the Progress Rail when `verified` or `<slug> 🔵` when `built`, and `✅ /build` once every deliverable is `verified`). Commit with `Source: assistant` and push if backup is enabled.
10. Hand off in the conversation language offering both routes:
    - **Comment:** Link the built deliverable under `deliverables/` (and the build report) inviting feedback (`I commented` / `نظر گذاشتم`). Any comment reopens analysis to update `docs/living/` before re-running clean-room `/build`.
    - **Continue:** Name the next unfinished `/build <next>` (recommended in a fresh session) or `/new-version` once all initial deliverables are accepted.
    - Show the updated Progress Rail and standard command footer.
