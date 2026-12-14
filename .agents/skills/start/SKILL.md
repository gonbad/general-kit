---
name: start
description: Configure Project languages, environment capabilities, Git backup, and v1.0 branch, then run intake and record docs/living/sources.md.
---

# /start

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, and `docs/living/sources.md`. All paths are relative to the workspace root. Ask setup questions one at a time in chat.

## 1. Resume or update an already configured Project

1. Inspect `docs/living/status.md` and `docs/living/profile.md` before changing anything.
2. If `Lifecycle: intake` (awaiting or completing intake for the active major version `vX.0`), check whether the active intake file (`00-idea-input.md` or `00-input.md`) has been edited or the user supplied chat input: if it is still the untouched placeholder guide and no chat input was provided, remind the user to fill it in (or describe their goal in chat) and reply `done`; otherwise route straight to **Section 5 (Complete intake into `docs/living/sources.md`)** unless the user asked for a settings change.
3. If setup is complete (`Lifecycle: active`):
   - If the user supplied an explicit settings change (conversation language, document language, remote backup, server/environment update), apply it directly, update `profile.md` and `status.md`, commit with `Source: assistant`, and hand back to the saved focus and next action.
   - If invoked with no change, display the current status (version, branch, Progress Rail, languages, backup, key capabilities) and ask what they want to change or resume.
4. If setup is partial (`Lifecycle: fresh` with some fields set), reuse saved choices and continue from the next unanswered question or check.

## 2. Choose languages (one chat question at a time)

5. If `Conversation language` is unset and not already supplied, ask only this bilingual question:

   > Which language would you like to use in chat? **English (recommended)** or **Persian**?
   >
   > زبان گفت‌وگو را چه انتخاب می‌کنید؟ **انگلیسی (پیشنهادی)** یا **فارسی**؟

   Save the answer immediately in `docs/living/profile.md` on disk (do not commit yet until the `v1.0` branch is active in Step 9). From the next reply onward, use the chosen conversation language for every question, explanation, progress summary, and handoff, regardless of the user's input language.
6. Next, if `Document language` is unset, ask which language to use for ordinary notes and analysis (recommend English if comfortable, Persian otherwise). Keep it independent of conversation language. Product audience copy follows the audience's language, and technical API/CLI procedures stay in English. Save immediately in `docs/living/profile.md` on disk.

## 3. Auto-detect local capabilities, Git, and backup

7. Detect and record in `docs/living/profile.md` without asking unnecessary questions:
   - OS, shell, CPU architecture, RAM, virtualization support, key installed tools, and disk space.
   - Network reachability and any active mirrors or proxies when relevant.
   - Current AI host capabilities (such as web search, image generation, subagents, or browser tooling). Never ask which AI host the user prefers; all supported host copies are installed so any host can resume later.
   - Project name derived from the folder name (ask only if genuinely ambiguous).
   - Collect server credentials only when the work actually needs a server (never ask up front unless the user already mentioned one).
8. Inspect Git, default branch (`main` or `master`), effective `user.name`/`user.email`, and all remotes:
   - If extracted from a ZIP without `.git`, initialize Git cleanly on `main` committing the pristine template first (temporarily keeping the pristine template `docs/living/profile.md` for that initial `main` commit, then checking out `v1.0` in Step 9 and re-writing the captured `profile.md` fields on `v1.0` so `main` stays pristine). Preserve existing history and branches. Never push a user Project back to the template's upstream repository.
   - Reuse effective local or inherited Git identity without asking. Write missing identity fields locally only (never edit global Git config); ask only for values still unknown.
   - Reuse working authentication (credential manager or CLI login). Never place passwords or tokens in URLs, prompts, or chat. Keep GitHub and server SSH keys distinct if SSH is configured later.
   - If a verified user-owned push remote already exists, enable milestone backup automatically (respecting any saved deferral/disablement) and verify a real push/ref. If no user-owned remote exists and no decision is saved, ask once whether to connect one now or defer (remind them they can connect later by re-running `/start`).
   - Check ancestor Git roots; if intentionally nested inside an enclosing repo, offer a local Git exclude.
9. Ensure the initial working branch **`v1.0`** exists and is checked out from the default branch (`main`/`master`) so `v1.0` work stays isolated until `/new-version`. Verify `.gitignore` excludes `secrets/`, caches, `/build/`, and `/existing/*` (while keeping `existing/README.md` and `deliverables/` tracked).

## 4. Prepare intake and hand off

10. Inspect `docs/versions/v1/v1.0/01-intake/00-idea-input.md`. If untouched and `Document language` is not English, localize that guide in place while keeping it short and deletable. If the user already described their idea in chat during `/start`, preserve it verbatim as the next sequentially numbered `docs/versions/v1/v1.0/01-intake/NN-user-message.md` (with secret redaction) in a `Source: user` commit.
11. Update `docs/living/profile.md` and `docs/living/status.md` (`Lifecycle: intake`, `Active phase: v1.0`, `Active branch: v1.0`, `Current focus: 01-intake`, `Active input: docs/versions/v1/v1.0/01-intake/00-idea-input.md`, `Progress: 🔵 /start · ⬜ /glossary · ⬜ /method · ⬜ /deliverables · ⬜ /specs · ⬜ /build`, `Next action: provide goal and existing materials, then reply done`), commit with `Source: assistant`, and push `v1.0` if backup is enabled.
12. Hand off in the conversation language with:
    - A **6-line protocol overview** (open `docs/` in Obsidian; work moves through focused stage commands with numbered analysis rounds; leave inline `COMMENT:` / `نظر:` notes or answer questions, save, and reply `done` / `نوشتم`; unanswered recommendations soft-confirm so you are never blocked; every Kit rule can be overridden; Git checkpoints user and assistant edits separately via `Source:`).
    - The **2 intake spots**:
      1. **Existing materials (optional):** Drop prior Kit-based Projects, existing code/specs, or reference samples into `existing/` (git-ignored) — or write their local paths inside `00-idea-input.md` — and clarify what to pull from each (`method`, `glossary`, `deliverables`, `product specs`, `code/assets`, or `style/quality reference`) and what to exclude.
      2. **Idea input:** Edit `docs/versions/v1/v1.0/01-intake/00-idea-input.md` (or describe directly in chat).
    - Invite the user to supply whatever fits and reply `done` (`نوشتم`). Show the Progress Rail and standard command footer.

## 5. Complete intake into `docs/living/sources.md`

13. Determine the active intake folder from `docs/living/status.md` (`docs/versions/vX/vX.0/01-intake/` — `v1/v1.0/01-intake/` during `v1.0`, or `vX/vX.0/01-intake/` during `v2.0+`). When the user submits intake (`done` / `نوشتم`), capture any substantive chat input as the next sequential `NN-user-message.md` inside that folder (with secret redaction), checkpoint with `Source: user`, and inspect the active intake file (`00-idea-input.md` in `v1.0`, or `00-input.md` in `v2.0+`) plus every item inside `existing/` or external paths mentioned (excluding `secrets/` and `avoid`-tagged items unless explicitly instructed).
14. **No blind wholesale copying:**
    - If existing sources were supplied or anything in the goal/source mapping is ambiguous, open the next sequential `NN-analysis-intake.md` inside `docs/versions/vX/vX.0/01-intake/` proposing the distilled goal (or `vX.0` scope expansion) and exact per-source table (what to pull, what to exclude, and which stages use each source), update `docs/living/status.md` (`Pending review:`), commit with `Source: assistant`, and converge through the review protocol.
    - Once converged (or immediately if no new external materials were supplied and the goal is unambiguous):
      - Write or update **`docs/living/sources.md`** (appending/expanding cleanly during `v2.0+` while preserving prior entries).
      - During **`v1.0`**: update `docs/living/status.md` (`Lifecycle: active`, `Pending review: none`, `Progress: ✅ /start · ⬜ /glossary · ⬜ /method · ⬜ /deliverables · ⬜ /specs · ⬜ /build`, `Next action: /glossary`, dated history entry), commit with `Source: assistant`, push if backup is enabled, stop cleanly, and hand off offering both routes:
        - **Comment:** Link `docs/living/sources.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
        - **Continue:** Run **`/glossary`** (showing the updated Progress Rail and standard command footer).
      - During **`v2.0+`** (delta intake & stage triage): compare the new `vX.0` goal against existing `docs/living/glossary.md`, `docs/living/method/`, and `docs/living/deliverables.md`; explicitly recommend which stages need updates vs. can be skipped cleanly (`⏭️`, e.g., skipping `/glossary` when no new terms are introduced); update `docs/living/status.md` (`Lifecycle: active`, `Pending review: none`, marking `✅ 01-intake` and the recommended `Next action:`), commit with `Source: assistant`, push if backup is enabled, stop cleanly, and hand off offering both routes (comment on `sources.md` or run the recommended next stage command).
