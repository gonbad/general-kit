# Deliverables Registry

Populated and updated via `/deliverables` once deliverable contracts converge. Each entry defines the brief that `/build` builds and verifies against. External outputs themselves live under root `deliverables/`, never inside `docs/living/`.

## Deliverable template

For each deliverable, record:
- **Path & Exact Format:** target path under `deliverables/` and exact output format (for example: Markdown, interactive HTML, web application, or a requested export format).
- **Audience & Voice:** who consumes it, language/direction, expected tone, and technical depth or jargon limits.
- **Core Value / Thesis:** the 1–3 outcomes or messages that must land clearly.
- **Explicit IN / OUT Scope:** what belongs inside and what stays out.
- **Structure / Key Components:** expected sections, screens, or modules.
- **Agreed Verification Checks:** semantic verification criteria first, plus any explicitly agreed automated tests, builds, or visual checks.
- **Build References (optional):** clean sample files or code paths from `docs/living/sources.md` mapped to this deliverable.
- **Status:** `planned | built | verified`
