# General Kit

Kit version: 1.1.0

The **General Kit** (`کیت عمومی`) is a pure-Markdown workspace template built around an **analysis-first, spec-oriented protocol** for multi-step Projects with AI coding agents. Create a **Project (`پروژه`)** from this General Kit whenever you are building a real product or multi-step body of work — such as a software application, a serialized publication (course, book translation), a creative production, an executive proposal + interactive demo, or a domain-specific **Specialized Kit (`کیت تخصصی`)**.

## Quick start

1. Create a repository from this template (or extract it into a fresh folder).
2. Open the folder in your AI host (Claude Code, Codex, OpenCode, or Antigravity) and open `docs/` as a vault in Obsidian.
3. Run `/start` (Codex CLI: `$start`; desktop hosts: select the `start` skill) to configure languages, environment capabilities, Git backup, and intake.
4. Provide your goal and any existing materials in `existing/` or `docs/versions/v1/v1.0/01-intake/00-idea-input.md`, then follow the stage commands below.

## Commands

Each stage runs focused analysis rounds and writes its living document once converged, so every living spec and every deliverable can run cleanly in its own session:

- **`/start`** — First-time setup (languages, local capabilities, Git backup, `v1.0` branch, protocol overview, and intake) that records your distilled goal and source inventory in `docs/living/sources.md`. Re-run anytime to update settings or check status.
- **`/glossary`** — Extract, align, and converge shared domain vocabulary into `docs/living/glossary.md`.
- **`/method`** — Agree on (or adapt from `existing/`) the working method and the ordered list of required product specs in `docs/living/method/`.
- **`/deliverables`** — Define every external output's audience, thesis, exact format, IN/OUT scope, structure, and verification checks in `docs/living/deliverables.md`.
- **`/specs`** — Analyze and write or update a planned product spec in `docs/living/product/` (accepts an optional name such as `/specs architecture`, or picks the next unfinished spec automatically).
- **`/build`** — Produce or revise one deliverable inside `deliverables/` from a clean-room session reading only `docs/living/` (accepts an optional deliverable name such as `/build proposal`, or picks the next unfinished deliverable).
- **`/new-version`** — Close the active version (curate lessons into `docs/living/method/`, note any Kit feedback, verify, merge and delete the active branch) and open either the next lightweight **Minor** version (`v1.1`, `v1.2`, …) or a new staged **Major** version (`v2.0`, `v3.0`, …) for a new deliverable or major phase. Accepts an optional `major`, version number, or change/defect description.

See the [Project vault overview](docs/README.md) and the [constitution](docs/constitution/protocol.md).
