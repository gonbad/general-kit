---
name: method
description: Agree on the working method and the ordered list of required living product specs in docs/living/method/.
---

# /method

Define (or adapt from `docs/living/sources.md` or earlier major versions) how this Project works — especially the **ordered list of living product specs** under `docs/living/product/` scheduled for the active major version and tracked on the Progress Rail — plus standing conventions and verification baselines.

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/deliverables.md`, `docs/living/method/`, and `docs/living/product/README.md`.

## 1. Check existing sources, prior method, or calibrate from examples

1. Check `Active phase` in `docs/living/status.md`:
   - **During `v1.0`:** Inspect `docs/living/sources.md`. If a prior Kit-based Project supplies `living/method/` (`playbook.md`, `conventions.md`, `references.md`) for `/method`, read it (strictly excluding `secrets/` and `avoid`-tagged outputs unless explicitly instructed) and propose adapting its spec list, conventions, and checks as the starting default. If no prior method is supplied, calibrate the planned product spec list from `docs/constitution/examples.md` and the concise baselines below (typically **2–5 focused living specs**, each owning one clear concern):
     - **Software Product (4–5 specs):** `prd.md` → `data-model.md` → `ux.md` → `edge-cases.md` → `architecture.md` *(fewer for a compact tool; add `server.md` if self-hosted).*
     - **Serialized Course / Book / Blog Series (2–3 specs):** `mission.md` → `map.md` *(plus optional per-unit specs under `product/units/`).*
     - **Creative / Media Production (2–3 specs):** `story.md` → `visual-style.md` *(plus `characters/` or `sequences/` when multi-scene).*
     - **Major Standalone Deliverable or Specialized Kit (1–2 specs):** `architecture.md` *(or `kit-spec.md`; plus `ux.md` if an interactive demo accompanies the deliverable).*
   - **During `v2.0+` or Minor versions `vX.Y` (`Y > 0`) — cumulative delta mode:** Keep previously converged conventions, references, and baseline product specs intact. Focus on what changes for the active version's new or updated deliverable(s):
     - Which **new product specs** to create under `docs/living/product/` (for example, adding `ux.md` for a demo, or `prd.md` + `data-model.md` + `edge-cases.md` for software),
     - Which **existing product specs** (if any) need revision for the active version (keeping unchanged specs listed as carried-forward baseline references),
     - Any **new workflow or verification checks** specific to the new deliverable type (for example, prototype rehearsal or automated tests).
     - During `v2.0+`, if no method or spec-list changes are needed, confirm briefly, mark any bypassed earlier `⬜` stages and `/method` as `⏭️` on the Progress Rail without creating an empty folder, commit with `Source: assistant`, and hand off to `/deliverables`.
2. Tailor tooling, testing, and deployment defaults to the real capabilities recorded in `docs/living/profile.md` (citing the relevant machine/network/host fact).

## 2. Run focused review rounds

3. Determine the active record folder from `Active phase` (`vX.Y`) in `docs/living/status.md`:
   - **Major version (`vX.0`):** create or reuse the next sequentially numbered stage subfolder **`docs/versions/vX/vX.0/<NN>-method/`** (typically `03-method/`, or `02-method/` if `/glossary` was skipped in `v2.0+`).
   - **Minor version (`vX.Y`, `Y > 0`):** use the active flat folder **`docs/versions/vX/vX.Y/`**.
4. Open the next numbered analysis file (`NN-analysis-method.md`) proposing:
   - **Planned product specs & order for the active major version** (exact filenames under `docs/living/product/` and a one-line scope for each, distinguishing carried-forward specs from new/updated specs that will populate the Progress Rail),
   - **Standing conventions, anti-patterns, verbosity/pace, and any pre-authorizations** (`conventions.md` — cumulative),
   - **Reference exemplars** (`gold` / `avoid` items from `docs/living/sources.md` or earlier versions, for `references.md`),
   - **Workflow & verification defaults** (`playbook.md`),
   - Any **`⚠️ Concerns`**, **Assumptions**, and **Questions** (only non-obvious decisions, each with a recommendation and blank **Answer:** field).
5. Update `docs/living/status.md` (`Pending review:`, `Current focus:`, marking skipped earlier stages `⏭️` if bypassed in `v2.0+` and `🔵 /method` on the Progress Rail during Major versions `vX.0`, and `Next action:`), commit with `Source: assistant`, push if backup is enabled, link the analysis file, invite inline comments and `done` (`نوشتم`), and show the Progress Rail.
6. On submission, checkpoint with `Source: user`. If **any** new comment, disputed assumption, or unresolved question exists, open the next sequentially numbered `NN-analysis-method.md` before updating `docs/living/method/`.

## 3. Converge and hand off

7. Once converged with zero remaining comments, disputed assumptions, or open questions:
   - Write or update **`docs/living/method/playbook.md`**, **`docs/living/method/conventions.md`**, and **`docs/living/method/references.md`** cleanly (keeping `living/method/` reusable, cumulative, and free of secrets).
   - Update `docs/living/status.md` (`Pending review: none`, dated history entry; during Major versions `vX.0`, mark `✅ /method`, populate **only** the specs scheduled to be authored or revised in the active major version inside `/specs (<slug> ⬜, ...)` on the Progress Rail, and set `Next action: /deliverables`; during Minor versions `vX.Y`, set `Next action:` to the active iteration's next step).
   - Commit with `Source: assistant` and push if backup is enabled.
8. Stop cleanly — never jump ahead into another stage. Hand off with:
   - **Comment:** Links to `docs/living/method/playbook.md`, `conventions.md`, and `references.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
   - **Continue:** During Major versions `vX.0`, run **`/deliverables`** (fresh or same session); during Minor versions `vX.Y`, continue the active iteration,
   - Updated Progress Rail and standard command footer.
