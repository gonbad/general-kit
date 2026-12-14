# Project versions

All append-only version history lives here, grouped by **Major line** (`v1/`, `v2/`, `v3/`, …), with every version folder matching its Git branch (`v1.0`, `v1.1`, `v2.0`, `v2.1`, …):

- **Major versions (`vX/vX.0/`, e.g., `v1/v1.0/`, `v2/v2.0/`):** Staged releases used when starting the Project or introducing a new external deliverable or major phase that requires its own spec set and verification method. Contains sequentially numbered stage subfolders (`01-intake/`, `<NN>-glossary/`, `<NN>-method/`, `<NN>-deliverables/`, `<NN>-specs-<slug>/`, `<NN>-build-<slug>/`, `<NN>-closeout/`). In `v2.0+`, unchanged stages can be skipped cleanly (`⏭️`) without creating empty folders.
- **Minor versions (`vX/vX.Y/` where `Y > 0`, e.g., `v1/v1.1/`, `v1/v1.2/`, `v2/v2.1/`):** Lightweight flat folders for fixes, incremental features on existing deliverables, or method refinements. Each folder holds `00-input.md`, a few numbered analysis rounds (`01-analysis-*.md`, …), and a concise build or execution report.
