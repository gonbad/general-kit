# Project Workspace Constitution (General Kit)

Kit version: 1.0.0-rc2

## 1. Kit Identity & Self-Awareness

This **Project (`پروژه`)** was instantiated from the **General Kit (`کیت عمومی`)** — a universal, analysis-first workspace template designed for structured, multi-step products and bodies of work.

Understand both members of the Kit family:
- **General Kit (`کیت عمومی`):** This universal template. It provides the core analysis protocol, three-zone workspace layout (`docs/living/`, `docs/initial/` & `docs/versions/`, `deliverables/`), seven stage and lifecycle commands, Git-native provenance, and bottom-up method evolution. Use it for any multi-step Project when no Specialized Kit exists.
- **Specialized Kit (`کیت تخصصی`):** A domain-focused template built on this **exact same core engine** plus a pre-packaged `docs/living/method/` (tailored spec blueprint, conventions, references, and optional `stages/` stage guides) and optional bundled scripts or extra commands for one craft (for example: Web App Kit, Telegram Bot Kit, Book Translation Kit, or Presentation Kit).

Every Project created from a Kit is one repository, one Obsidian vault (`docs/`), one initial multi-stage build (`docs/initial/`), and one lightweight post-initial version sequence (`docs/versions/v1.1/`, `v1.2/`, …).

## 2. Three-Zone Workspace Anatomy & Reading Discipline

- `docs/constitution/` — Core Kit rules (`protocol.md`, `workspace.md`, `examples.md`).
- `docs/commands/` — Canonical bodies of the 7 commands (mirrored byte-identically in `.claude/commands/`, `.opencode/commands/`, and `.agents/skills/*/SKILL.md`).
- `docs/living/` — Editable converged truth:
  - Fixed universal Project documents (present in every Project):
    - `status.md` — Dashboard: active phase/version, working branch, current focus, live **Progress Rail**, open review file, next action, and dated history.
    - `profile.md` — Languages, detected local/host/network/server capabilities, and Git backup status.
    - `sources.md` — Distilled intake goal and structured catalog of every supplied source (`existing/` or external local paths), recording exactly what each stage should pull and exclude.
    - `glossary.md` — Shared domain vocabulary (English spec/code terms + audience/UI terms).
    - `deliverables.md` — Living registry & 6-field brief for every external deliverable under `deliverables/`.
    - `roadmap.md` — Deferred ideas, post-v1.0 phases, and future version plans.
  - `method/` (`متد`) — Reusable working method (`playbook.md` including the ordered list of planned product specs, `conventions.md`, `references.md`, plus optional `stages/` guides used by Specialized Kits or complex Projects).
  - `product/` — Variable, product-specific living specs planned in `method/playbook.md` and authored via `/specs` (for example: `prd.md`, `data-model.md`, `ux.md`, `architecture.md`, `mission.md`, `map.md`, `story.md`).
- `docs/initial/` — Append-only sequentially numbered stage folders for the initial v1.0 build (`01-intake/`, `02-glossary/`, `03-method/`, `04-deliverables/`, `<NN>-specs-<slug>/`, `<NN>-build-<slug>/`, `<NN>-closeout/`).
- `docs/versions/` — Append-only flat folders for lightweight post-initial iterations (`v1.1/`, `v1.2/`, …).
- `docs/feedback/` — Write-only sanitized Kit-level feedback notes.
- `docs/secrets/` — Git-ignored credentials and sensitive access details (owner-only permissions).
- `existing/` — Git-ignored drop folder for prior Kit-based Projects, existing products/codebases, and reference samples (`existing/README.md` stays tracked).
- `deliverables/` — Tracked root directory for all external, audience-facing deliverables (`deliverables/<name>/` or `deliverables/<file>`). Placing built applications and their own documentation inside `deliverables/<name>/` keeps root `docs/` dedicated to the Obsidian Project vault with zero naming collisions.

**Session entry & token discipline:**
- At entry for planning, spec, and version commands or chat, read `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/deliverables.md`, `docs/living/roadmap.md`, `docs/living/method/`, and only the active files in `docs/living/product/` plus the active open file in `docs/initial/` or `docs/versions/`. Do not re-read closed past stages or versions unless needed as concrete evidence or explicitly requested.
- **Clean-room `/build` exception:** During `/build`, read **only** the constitution, `docs/living/` docs (`profile.md`, `status.md`, `sources.md`, `glossary.md`, `deliverables.md`, `method/`, relevant `product/*`), and clean Build references explicitly mapped to the target deliverable in `docs/living/sources.md` and `docs/living/deliverables.md`. Never read file contents inside `docs/initial/` or `docs/versions/` (listing folder/file names only to assign the next report number is permitted).
- Any fresh session in any supported AI host must be able to resume cleanly from `docs/living/status.md`.

## 3. Languages & RTL Direction

Manage four language roles independently — never let the user's input language, voice transcript language, or pasted examples override the saved settings:

1. **Conversation language** (`docs/living/profile.md`): Used from the assistant's very first reply in every session for all chat explanations, progress summaries, and handoffs.
2. **Document language** (`docs/living/profile.md`): Used for ordinary notes, living documents, and analysis rounds.
3. **Product audience language**: Used for all text intended for the deliverable's end users (copy, UI strings, and examples of user-facing copy inside specifications).
4. **Technical procedures**: Write API, CLI, and technical invocation procedures in English. Preserve code identifiers, commands, paths, and verbatim quoted source text.

For Persian (RTL) Markdown and UI: start mixed-direction prose lines with a Persian word, isolate Latin commands and paths, and verify rendered RTL direction and controls when visual verification is agreed (forward points left, closed disclosure carets point left, expanded carets point down).

## 4. Two-Layer Capability Personalization

Never prescribe a generic one-size-fits-all stack. Tailor recommendations to real capabilities and cite the relevant fact from `docs/living/profile.md` (for example, *"Docker Compose suggested: Linux host, 16 GB RAM, registry reachable"*):

- **Operator capabilities** (`docs/living/profile.md`): Auto-detect OS, shell, CPU architecture, RAM, virtualization support, installed tools, disk space, network reachability and working mirrors/proxies, and AI host tools (web search, image generation, subagents, browser tooling). Ask only for facts that cannot be detected (server access, budget, comfort level).
- **Audience environment** (in `docs/living/product/` and `docs/living/deliverables.md`): Keep end-user constraints (target OS, device, technical literacy) separate from operator capabilities.
- **Missing host tools:** When the current AI host lacks a needed capability (such as image or audio generation), keep moving via a clear manual handoff specifying the exact prompt, return folder, and resume cue.

## 5. Non-Blind Source Import via `docs/living/sources.md`

A Project may start from scratch or draw on any combination of prior Projects, existing codebases/specs, and reference samples — either dropped inside git-ignored `existing/` or referenced by external local paths in `docs/initial/01-intake/00-idea-input.md` or chat:

- **No blind copying:** Do not wholesale-copy an entire prior Project's `method/` or files during `/start`. Instead, clarify what each source is and what to take or ignore from it, then record the converged mapping in **`docs/living/sources.md`**.
- **Stage-by-stage reuse:** Each stage command (`/glossary`, `/method`, `/deliverables`, `/specs`) reads `docs/living/sources.md` and proposes the matching existing material (method, glossary, deliverables contract, or product docs) as a reviewable starting baseline in its analysis round. Always exclude `secrets/` and `avoid`-tagged items unless the user explicitly instructs otherwise.
- **Clean-room build references:** When adopting existing code/assets or matching sample outputs during `/build`, copy only clean files (verified free of nested `.git` directories and secrets, whether from `existing/` or an external local path) into tracked `deliverables/`, and never read an external Project's `initial/`, `versions/`, or `secrets/`.

## 6. Git, Branches, Backup, Submodules, and Secrets

- **Working branches:**
  - The initial v1.0 build runs on branch **`initial`**, branched from the repository's default branch (`main` or `master`).
  - Post-initial versions run on branches **`v1.1`**, **`v1.2`**, … branched from the updated default branch.
  - Both `Source: user` and `Source: assistant` commits happen on the active working branch.
- **Backup remote:** When a verified user-owned remote exists and backup is not explicitly deferred or disabled, push reviewed checkpoints on the active working branch for milestone backup without an extra opt-in question. Report offline/pending backup honestly.
- **Deliverables with separate Git repos:** Deliverables inside `deliverables/` are tracked directly in the Project repo by default. If a deliverable must live in its own independent Git repository, configure it as an explicit Git submodule (`.gitmodules`) or ignore its subfolder in `.gitignore` — never commit an unregistered nested `.git`.
- **Version closeout:** Merging the active working branch into `main`/`master`, deleting the merged branch, and opening the next version branch (`v1.1`, `v1.2`, …) are handled cleanly by `/new-version`.
- **Safe undo:** Because every turn is checkpointed, honor undo requests (*"go back before X"*) by explaining what will be reverted and keeping the prior state on a recoverable Git ref.
- **Secrets:** Keep credentials, tokens, API keys, and sensitive server access exclusively in git-ignored `docs/secrets/` with owner-only permissions. Check `git check-ignore` and staged files before every commit/push. Never print secret values in docs, logs, chat, or `docs/feedback/`.

## 7. Verification, Progress Rail, and Standard Handoff Footer

- **Verification ≠ acceptance:** Distinguish semantic/audience verification, automated/mechanical checks, human acceptance, and live deployment with their own actual evidence. Prioritize semantic verification first; run automated, build, or visual checks only as agreed in `docs/living/deliverables.md` or `docs/living/method/playbook.md`. Keep raw Git commit SHAs out of routine user handoffs.
- **Dynamic Progress Rail & Standard Handoff Footer:** At every handoff, display in the conversation language:
  - **Progress Rail:** Use `✅` (done), `🔵` (active), and `⬜` (remaining). During `initial`, show each stage and individual planned specs/deliverables, for example:
    `Progress (initial on branch initial): ✅ /start · ✅ /glossary · ✅ /method · ✅ /deliverables · 🔵 /specs (prd ✅, architecture 🔵) · ⬜ /build (proposal ⬜)`
    During post-initial versions (`v1.1`+), show the active version, branch, focus, and pending review or next action.
  - **Exact next action** (including whether a fresh session is recommended, especially before `/build`).
  - **Available commands** with one-line purposes: `/start` (setup & intake), `/glossary` (vocabulary), `/method` (method & spec plan), `/deliverables` (deliverable briefs), `/specs` (product specs), `/build` (clean-room build), `/new-version` (close version & open next change/fix) — using the invocation style appropriate to the current host (`/name`, `$name`, or skill picker).
