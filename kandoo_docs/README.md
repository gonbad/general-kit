# Kandoo vault

Open this `kandoo_docs/` directory in Obsidian. Everything in this Kandoo runs inside one workspace, one vault, and one version sequence (`0.1`, `0.2`, …).

## How the vault is organized

- **[constitution/](constitution/protocol.md)** — Moom's core rules: [protocol.md](constitution/protocol.md) (analysis, review, provenance, lessons), [workspace.md](constitution/workspace.md) (structure, languages, capabilities, Git), and [examples.md](constitution/examples.md) (work-breakdown sketches).
- **`living/`** — Editable current truth updated by the assistant after analysis converges:
  - [status.md](living/status.md), [profile.md](living/profile.md), and [roadmap.md](living/roadmap.md)
  - **`living/method/`** (`متد`) — Reusable [playbook](living/method/playbook.md), [conventions](living/method/conventions.md), and [references](living/method/references.md)
  - **`living/product/`** — Spec-oriented living documents for *this* product ([overview](living/product/README.md))
- **`versions/X.Y/`** — Append-only, write-once chronological records (`00-`, `01-`, `02-`, …). Only you edit an existing version file after handoff; add `COMMENT:` / `نظر:` notes or answer questions, save, and reply `done` or `نوشتم`.
- **`feedback/`** — Sanitized Moom-level notes for manual handover.
- **`secrets/`** — Git-ignored local credentials (never committed).

## Commands

`/start` (setup, settings, status) · `/new-version` (apply lessons, Moom notes, merge/rollover branch, open next version) · `/issue` (diagnose & fix product, method, or Moom defects).
