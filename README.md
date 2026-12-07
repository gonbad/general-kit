# Moom

Moom version: 1.0.0-rc1

Moom (`موم`) is a pure-Markdown workspace template built around an **analysis-first, spec-oriented protocol** for working with AI coding agents. Shape a fresh copy of Moom into a **Kandoo (`کندو`)** for one product or body of work — whether it is a one-off deliverable, a serialized publication (course posts, book chapters), a creative production, a software product, or even a specialized **Kit (`کیت`)**.

## Quick start

1. Create a repository from this template (or extract it into its own folder).
2. Open the folder in your AI host (Claude Code, Codex, OpenCode, or Antigravity) and open `kandoo_docs/` as a vault in Obsidian.
3. Run `/start` (Codex CLI: `$start`; desktop hosts: select the `start` skill).
4. Supply any existing Kandoo, existing product, samples, and your initial idea — then reply `done` (`نوشتم`).

## Commands

Moom keeps only **three commands** — ordinary chat handles day-to-day product work under the same constitution:

- **`/start`** — First-time setup (languages, local capabilities, Git backup, initial branch `kandoo/v0.1`, protocol overview, and intake). Re-run anytime to change settings, update environment/server details, or check status.
- **`/new-version`** — Close the active version cleanly: curate lessons into `kandoo_docs/living/method/`, draft any sanitized Moom note in `kandoo_docs/feedback/`, run final checks, merge `kandoo/vX.Y` into the default branch, delete the merged branch, and open `kandoo/vX.(Y+1)` with `kandoo_docs/versions/X.(Y+1)/`.
- **`/issue`** — Report a defect or workflow friction, diagnose whether the cause is the product, the Kandoo method, or Moom itself, and resolve it through the analysis protocol.

See the [Kandoo vault overview](kandoo_docs/README.md) and the [constitution](kandoo_docs/constitution/protocol.md).
