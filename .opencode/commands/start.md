---
name: start
description: Set up a fresh Kandoo or update languages, environment capabilities, and Git backup, then prepare version 0.1 intake.
---

# /start

From the Kandoo root read `kandoo_docs/constitution/` (`protocol.md`, `workspace.md`, `examples.md`), `kandoo_docs/living/profile.md`, and `kandoo_docs/living/status.md`. All paths are relative to the workspace root. Ask setup questions one at a time in chat — never assign a setup questionnaire file.

## 1. Resume or update an already configured Kandoo

1. Inspect `kandoo_docs/living/status.md` and `profile.md` before changing anything.
2. If setup is already complete (`Lifecycle: active`), never restart over existing work:
   - If the user supplied an explicit change (conversation language, document language, remote backup, server/environment update), apply it directly, update `profile.md` and `status.md`, commit with `Moom-Source: assistant`, and hand back to the saved focus and next action.
   - If invoked with no change, show the current status (version, branch, focus, languages, backup, key capabilities) and ask what they want to change or resume.
3. If setup is partial, reuse saved choices and continue from the next unanswered question or check.

## 2. Choose languages (one chat question at a time)

4. If `Conversation language` is unset and not already supplied, ask only this bilingual question:

   > Which language would you like to use in chat? **English (recommended)** or **Persian**?
   >
   > زبان گفت‌وگو را چه انتخاب می‌کنید؟ **انگلیسی (پیشنهادی)** یا **فارسی**؟

   Save the answer immediately in `kandoo_docs/living/profile.md`. From the next reply onward, use the chosen conversation language for every question, explanation, progress summary, and handoff, regardless of the user's input language.
5. Next, if `Document language` is unset, ask which language to use for ordinary notes and analysis (recommend English if comfortable, Persian otherwise). Keep it independent of conversation language. Product audience copy follows the audience's language, and technical API/CLI procedures stay in English. Save immediately in `profile.md`.

## 3. Auto-detect local capabilities, Git, and backup

6. Detect and record in `profile.md` without asking unnecessary questions:
   - OS, shell, CPU architecture, RAM, virtualization support, key installed tools, and disk space.
   - Network reachability and any active mirrors or proxies when relevant.
   - Current AI host capabilities (such as web search, image generation, or browser tooling). Never ask which AI host the user prefers; all supported host copies are installed so any host can resume later.
   - Workspace name derived from the folder name (ask only if genuinely ambiguous).
   - Do not ask for server credentials up front unless the user already mentioned a server; collect server details only when the work actually needs one.
7. Inspect Git, default branch (`main` or `master`), effective `user.name`/`user.email`, and all remotes:
   - If extracted from a ZIP without `.git`, initialize Git cleanly on `main` when Git is available. Preserve existing history and branches. Never push a user Kandoo to `gonbad/moom`.
   - Reuse effective local or inherited Git identity without asking. Write missing identity fields locally only (never edit global Git config); ask only for values still unknown.
   - Reuse working authentication (credential manager or CLI login). Never place passwords or tokens in URLs, prompts, or chat. Keep GitHub and server SSH keys distinct if SSH is configured later.
   - If a verified user-owned push remote already exists, enable milestone backup automatically (respecting any saved deferral/disablement) and verify a real push/ref. If no user-owned remote exists and no decision is saved, ask once whether to connect one now or defer (remind them they can connect later by re-running `/start`).
   - Check ancestor Git roots; if intentionally nested inside an enclosing repo, offer a local Git exclude.
8. Ensure the initial version branch **`kandoo/v0.1`** exists and is checked out from the default branch (`main`/`master`) so version `0.1` work stays isolated until `/new-version`. Verify `.gitignore` excludes `secrets/`, caches, `samples/*`, and `existing-kandoo/*`.

## 4. Prepare version `0.1` intake and hand off

9. Inspect `kandoo_docs/versions/0.1/00-idea-input.md`. If untouched and `Document language` is not English, localize that guide in place while keeping it short and deletable. If the user already described their idea in chat during `/start`, preserve it verbatim as `kandoo_docs/versions/0.1/01-user-message.md` (with secret redaction) in a `Moom-Source: user` commit.
10. Update `kandoo_docs/living/profile.md` and `kandoo_docs/living/status.md` (`Lifecycle: active`, `Open Kandoo version: 0.1`, `Active branch: kandoo/v0.1`, `Current focus: 0.1 intake`, `Next action: provide intake materials and reply done`), commit with `Moom-Source: assistant`, and push `kandoo/v0.1` if backup is enabled.
11. Hand off in the conversation language with:
    - A **6-line protocol overview** (open `kandoo_docs/` in Obsidian; work moves through concise numbered analysis rounds; leave inline `COMMENT:` / `نظر:` notes or answer questions, save, and reply `done` / `نوشتم`; unanswered recommendations soft-confirm so you are never blocked; every Moom rule can be overridden; Git records user and assistant edits separately).
    - The **4 intake drop-spots** (telling the user they may drop files in the folders **or** write external local paths inside `00-idea-input.md` or chat):
      1. **Existing Kandoo (optional):** `existing-kandoo/` (git-ignored) or its local path — to inherit its reusable `living/method/` and lessons (ignoring its `secrets/`, `living/product/`, and `avoid`-tagged items unless you explicitly tell me otherwise).
      2. **Existing product (optional):** `existing/` or its local path — code, specs, or assets to adopt or evolve.
      3. **Samples (optional):** `samples/` (git-ignored) — example inputs or reference outputs.
      4. **Idea input:** `kandoo_docs/versions/0.1/00-idea-input.md` (or describe directly in chat).
    - Invite the user to supply whatever fits and reply `done` (`نوشتم`) to open the first analysis round in `0.1`. Show the standard command footer (`/start`, `/new-version`, `/issue`).
