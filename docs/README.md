# Project vault

Open this `docs/` directory in Obsidian. Everything in this Project runs inside one workspace, one vault, an initial multi-stage build (`docs/initial/`), and lightweight subsequent versions (`docs/versions/v1.1/`, `v1.2/`, …).

## How the vault is organized

- **[constitution/](constitution/protocol.md)** — Core rules: [protocol.md](constitution/protocol.md) (analysis rounds, clean-room deliverables, provenance, lessons, defect triage), [workspace.md](constitution/workspace.md) (General vs. Specialized Kits, three-zone layout, languages, capabilities, Git), and [examples.md](constitution/examples.md) (multi-step Project sketches).
- **`living/`** — Editable converged truth updated after each stage's analysis converges:
  - Fixed Project docs: [status.md](living/status.md), [profile.md](living/profile.md), [sources.md](living/sources.md), [glossary.md](living/glossary.md), [deliverables.md](living/deliverables.md), and [roadmap.md](living/roadmap.md)
  - **`living/method/`** (`متد`) — Reusable [playbook](living/method/playbook.md), [conventions](living/method/conventions.md), and [references](living/method/references.md)
  - **`living/product/`** — Variable product specs planned in `living/method/playbook.md` and authored via `/specs` ([overview](living/product/README.md))
- **`initial/`** — Append-only sequentially numbered stage folders for the initial v1.0 build (`01-intake/`, `02-glossary/`, `03-method/`, `04-deliverables/`, `<NN>-specs-<slug>/`, `<NN>-build-<slug>/`, `<NN>-closeout/`).
- **`versions/`** — Append-only flat records for post-initial iterations (`v1.1/`, `v1.2/`, …) ([overview](versions/README.md)).
- **`feedback/`** — Write-only sanitized Kit-level feedback notes ([overview](feedback/README.md)).
- **`secrets/`** — Git-ignored local credentials (never committed).

External audience-facing outputs live outside `docs/` in root **[deliverables/](../deliverables/README.md)**.

## Commands

`/start` (setup & intake) · `/glossary` (shared vocabulary) · `/method` (working method & spec order) · `/deliverables` (deliverable briefs) · `/specs` (product living docs) · `/build` (clean-room deliverable build) · `/new-version` (close version & open next change/fix)
