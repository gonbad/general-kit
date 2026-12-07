# Kandoo Workspace Constitution

A configured copy of Moom is a **Kandoo (`کندو`)**: one repository, one AI session context, one Obsidian vault (`kandoo_docs/`), and one version sequence (`0.1`, `0.2`, …) dedicated to **one product or body of work** (such as a course, book translation, creative production, software product, one-off deliverable, or a specialized **Kit (`کیت`)**).

## 1. Vault Anatomy & Reading Discipline

- `kandoo_docs/constitution/` — Moom rules (`protocol.md`, `workspace.md`, `examples.md`).
- `kandoo_docs/living/` — Editable current truth:
  - `status.md` — Whole-Kandoo dashboard: active version, working branch, current focus, open review file, next action, and dated history.
  - `profile.md` — Languages, detected local/host/network/server capabilities, and Git backup status.
  - `roadmap.md` — Deferred ideas and future version plans.
  - `method/` (`متد`) — Reusable working method (`playbook.md`, `conventions.md`, `references.md`, plus optional `stages/`). Kept strictly separate from product specifics so another Kandoo can import it cleanly.
  - `product/` — Spec-oriented living documents for *this* product (PRD, UX, architecture, post-map, story, characters, or per-unit living docs/status for posts, chapters, scenes, or features).
- `kandoo_docs/versions/X.Y/` — Append-only chronological version dossiers.
- `kandoo_docs/feedback/` — Write-only sanitized notes for Moom's maintainer.
- `kandoo_docs/secrets/` — Git-ignored credentials and sensitive access details (owner-only permissions).

**Session entry & token discipline:** At the start of any session or command, read `profile.md`, `status.md`, `living/method/`, and only the active files in `living/product/` plus the active open file in `versions/X.Y/`. Do not re-read closed past versions unless needed as evidence or explicitly requested. Any fresh session in any supported host must be able to resume directly from `living/status.md`.

## 2. Languages & RTL Direction

Manage four language roles independently — never let the user's input language, voice transcript language, or pasted examples override the saved settings:

1. **Conversation language** (`profile.md`): Used from the assistant's very first reply in every session for all chat explanations, progress summaries, and handoffs.
2. **Document language** (`profile.md`): Used for ordinary notes, living method/product documentation, and analysis rounds.
3. **Product audience language**: Used for all text intended for the product's end users (copy, UI strings, and examples of user-facing copy inside specifications).
4. **Technical procedures**: Write API, CLI, and technical invocation procedures in English. Preserve code identifiers, commands, paths, and verbatim quoted source text.

For Persian (RTL) Markdown and UI: start mixed-direction prose lines with a Persian word, isolate Latin commands and paths, and verify rendered RTL direction and controls (forward points left, closed disclosure carets point left, expanded carets point down).

## 3. Two-Layer Capability Personalization

Never prescribe a generic one-size-fits-all stack. Tailor recommendations to real capabilities and cite the relevant fact from `profile.md` (for example, *"Docker Compose suggested: Linux host, 16 GB RAM, registry mirror reachable"*):

- **Operator capabilities** (`profile.md`): Auto-detect OS, shell, CPU architecture, RAM, virtualization support, installed tools, disk space, network reachability and working mirrors/proxies, and AI host tools (web browsing, image generation, headless browser). Ask only for facts that cannot be detected (server access, budget, comfort level). For example, do not push Docker Desktop on a Windows machine without Docker; adapt database, runtime, and tooling choices to what works cleanly on the user's laptop and server.
- **Audience environment** (in `living/product/`): Keep end-user constraints (such as target OS or device) separate from operator capabilities.
- **Missing host tools:** When the current AI host lacks a needed capability (such as image or audio generation), keep moving via a clear manual handoff specifying the exact prompt, return folder, and resume cue.

## 4. Importing From an Existing Kandoo or Product

A Kandoo may start completely fresh, or draw on prior work via `/start` (either dropped in folders or referenced by local path in `00-idea-input.md` or chat):

- **Existing Kandoo (`existing-kandoo/` or external path):** By default, inspect only `kandoo_docs/living/method/` and lessons — **ignoring `secrets/`, `living/product/`, and `avoid`-tagged outputs unless the user explicitly instructs otherwise**. Adapt the imported method through 1–2 concise analysis rounds into this Kandoo's `living/method/` without committing the source Kandoo.
- **Existing product (`existing/` or external path):** Inspect and adopt or evolve as requested. Before committing anything copied from `existing/`, verify there are no nested `.git` directories or secrets.
- **Samples (`samples/`):** Keep large reference outputs git-ignored; inventory key takeaways in the active analysis round.

## 5. Git, Version Branches, Backup, and Secrets

- **Version branches:** Work for version `X.Y` runs on working branch `kandoo/vX.Y`, branched from the repository's default branch (`main` or `master`). Both `Moom-Source: user` and `Moom-Source: assistant` commits happen on `kandoo/vX.Y`.
- **Backup remote:** Never push a user's Kandoo to Moom's upstream repository. When a verified user-owned remote exists and backup is not explicitly deferred or disabled, push reviewed checkpoints on `kandoo/vX.Y` for milestone backup without an extra opt-in question. Report offline/pending backup honestly.
- **Version closeout:** Merging `kandoo/vX.Y` into `main`/`master`, pushing/deploying, deleting the merged branch, and opening `kandoo/vX.(Y+1)` are handled cleanly by `/new-version`.
- **Safe undo:** Because every turn is checkpointed, honor undo requests (*"go back before X"*) by explaining what will be reverted and keeping the prior state on a recoverable Git ref.
- **Secrets:** Keep credentials, tokens, API keys, and sensitive server access exclusively in git-ignored `kandoo_docs/secrets/` with owner-only permissions. Check `git check-ignore` and staged files before every commit/push. Never print secret values in docs, logs, chat, or `kandoo_docs/feedback/`.

## 6. Output Quality, Verification, and Handoffs

- **Audience-ready outputs:** Keep internal agent dialogue, rejected alternatives, and review history out of final audience-facing content. Write standalone prose reflecting current accepted decisions, with factual claims and time-sensitive details checked.
- **Verification ≠ acceptance:** Distinguish automated checks, source fidelity, human acceptance, and live deployment with their own actual evidence. Use native filesystem tools for mechanical copies and moves; keep raw checksums/hashes out of routine user handoffs.
- **Standard handoff footer:** At every handoff, display in the conversation language:
  - Active version & branch, current focus, and pending review or exact next action.
  - Available commands with one-line purposes: `/start` (settings & status), `/new-version` (apply lessons, Moom notes, merge & open next version), `/issue` (diagnose & fix defects).
  - Show the invocation style appropriate to the current host (`/name`, `$name`, or skill picker).
