# Analysis, File, Review, and Deliverable Protocol

Follow this protocol on every command and every ordinary chat turn that shapes decisions, living specifications, or deliverables.

## 1. Core Principles

1. **Analysis-first and spec-oriented.** Before building any non-trivial deliverable, align vocabulary (`/glossary`), working method (`/method`), deliverable contracts (`/deliverables`), and proportional living product specs (`/specs`). Each stage converges through focused review rounds before writing its living document.
2. **Honest critique, raised once.** If something is ambiguous, ask. If the user's request has a real flaw, raise a dedicated **`⚠️ Concern`** stating the problem, a better alternative, and the cost of keeping the user's choice. Raise it **once**. If the user insists, record the override, comply without arguing, and later check whether the concern materialized. State AI uncertainty and untested boundaries honestly too.
3. **Involve the user only where it is non-obvious — no less, no more.** Triage every decision:
   - *Low impact and easy to reverse:* decide silently and log in one line.
   - *Reversible, with plausible disagreement:* list under **Assumptions** with a clear default.
   - *High impact or hard to reverse, with plausible disagreement:* list under **Questions** with realistic options, a concrete recommendation, and a blank **Answer:** field.
   - *Undefaultable fact* (credentials, domain name, purchase, brand identity): continue all unblocked work using clearly marked placeholders and list the missing item under **Waiting for you**.
   - Honor verbosity and pace preferences saved in `docs/living/method/conventions.md`.
4. **Never block — with one irreversibility boundary.** Every open question carries a recommendation. When the user submits (`done` / `نوشتم`), unanswered recommendations soft-confirm after all feedback has been read so the user can move at any pace. **Exception:** externally visible or irreversible actions (public deployment, publishing, deleting data, spending money, messaging real people, pushing to a shared remote) require one explicit "yes" *unless* the user has saved a standing pre-authorization in `docs/living/method/conventions.md`.
5. **Informed override.** No Kit rule is sacred. For the user's own work, their informed decision wins. Explain any risk once, note whether the override is one-time or a new convention in `docs/living/method/conventions.md`, and comply.
6. **Plain-language format.** Keep user-facing analysis scannable and free of jargon or raw Git commit SHAs. Lead with a 2–5 line **"What I need from you"** box, then plain-language sections. Fold long file paths, command logs, and technical evidence inside a collapsible `> [!note]- Technical details` callout. Split oversized rounds into manageable chunks.

## 2. Three-Zone File Protocol

Every Project strictly separates three zones:

1. **Living documents (`docs/living/`):** Editable current truth (`status.md`, `profile.md`, `sources.md`, `glossary.md`, `deliverables.md`, `roadmap.md`, `method/*`, `product/*`). Living documents are cumulative across major versions (`v1.0`, `v2.0`, …): update a living specification in place **only after** its stage's analysis rounds converge with zero new comments, disputed assumptions, or unresolved questions. Operational fields (`status.md`, `profile.md` during `/start`, and deliverable `Status:` lines during `/build`) may be updated directly as work progresses.
2. **Append-only history records (`docs/versions/`):** Strictly **append-only and write-once**, grouped by Major line (`v1/`, `v2/`, …):
   - **Major versions (`docs/versions/vX/vX.0/`, e.g., `v1/v1.0/`, `v2/v2.0/`):** Staged releases used when starting the Project (`v1.0`) or introducing a new external deliverable or major phase that needs its own spec set and verification workflow (`v2.0`, `v3.0`, …). Each executed stage gets the next sequentially numbered subfolder (`01-intake/`, `<NN>-glossary/`, `<NN>-method/`, `<NN>-deliverables/`, `<NN>-specs-<slug>/`, `<NN>-build-<slug>/`, `<NN>-closeout/`). Skipped stages in `v2.0+` create no folder.
   - **Minor versions (`docs/versions/vX/vX.Y/` where `Y > 0`, e.g., `v1/v1.1/`, `v1/v1.2/`, `v2/v2.1/`):** Flat lightweight folders for fixes, incremental features on existing deliverables, or method refinements.
   - Within any stage subfolder or flat minor folder, every file uses the next sequential two-digit prefix across **all** files in that folder (`00-`, `01-`, `02-`, …), created without overwriting an existing file.
   - **Immutability after handoff:** Once the assistant publishes a numbered record in `docs/versions/`, **only the user edits it**. The assistant writes every follow-up response, quotation, resolution, or report in a fresh numbered file referring back to the original. Never alter or erase user answers or annotations in append-only history records.
   - **Editable files (`docs/living/` and `deliverables/`):** When the user leaves inline `COMMENT:` / `نظر:` markers inside an editable living document or deliverable, first checkpoint them verbatim with `Source: user`, then resolve them through a fresh numbered analysis round and strip the resolved inline comment markers from the editable file once applied.
   - **Closed records:** Once processed, a numbered record is closed. Re-read closed records from earlier stages or versions only when needed as concrete evidence or explicitly requested.
3. **External deliverables (`deliverables/`):** Root directory for all audience-facing outputs (proposals, demos, apps, books, slide decks, reports, or Specialized Kits). External deliverables live strictly under `deliverables/`, never inside `docs/living/`.

## 3. Clean-Room Deliverable Rule

Every output under `deliverables/` serves its external audience, never internal engineering chat:

1. **Contract before build:** Before producing any deliverable, converge its 6-field brief in `docs/living/deliverables.md` (Path & Exact Format, Audience & Voice, Core Value / Thesis, Explicit IN / OUT Scope, Structure / Key Components, and Agreed Verification Checks).
2. **Clean-room session input:** Produce deliverables via `/build` in a fresh session reading **only** the constitution, `docs/living/` docs, clean Build references explicitly mapped to that deliverable in `docs/living/sources.md` and `docs/living/deliverables.md`, and (when revising an existing deliverable) the target deliverable's own files under `deliverables/`. Never read file contents inside `docs/versions/` (or any external project's `versions/` or `secrets/`) when building a deliverable.
3. **Zero history or negation leakage:** Internal debates, reversed choices, rejected alternatives, and internal review rationale must never appear in `deliverables/`. Specifically, **never state what something is not, what it does not need, or why an alternative was rejected** inside a deliverable **unless** `docs/living/deliverables.md` or the user explicitly instructs to include that exclusion for the audience. Treat `docs/living/product/` specs as factual references — write in the voice and technical depth specified for the deliverable's audience.
4. **Deliverable revision flow:** Whenever feedback or inline comments are left on a built deliverable or build report (`I commented` / `نظر گذاشتم`), first reconcile that feedback through normal analysis rounds, update the converged truth in `docs/living/deliverables.md` and/or `docs/living/product/`, reset the affected deliverable's `Status:` to `planned` (and `<slug> ⬜` on a Major Progress Rail), and then re-run clean-room `/build` from the updated living docs.
5. **Semantic verification first; agreed checks only:** Verify every deliverable semantically against its brief in `docs/living/deliverables.md` before handoff (audience fit, core message, IN/OUT adherence, zero history/negation leakage, clarity). On hosts supporting subagents, run this semantic audit using a **read-only fresh-eyes subagent given ONLY the deliverable and its `docs/living/deliverables.md` entry**; on other hosts, run a dedicated cold-read pass. Run additional automated tests, builds, or visual checks **only** when explicitly agreed in `docs/living/deliverables.md`.

## 4. Git-Native Provenance & Authority

- **Preserve every first-hand user source:**
  - Files the user creates or edits directly in `docs/versions/` (voice transcriptions, feedback notes, inline comments) are first-hand on disk — never edit them, even to fix speech-to-text typos (state assumed corrections quietly in the next analysis `Technical details` and ask when unsure).
  - Whenever the user sends **substantive input in chat** (ideas, decisions, corrections, transcripts — excluding bare submission cues like `done`/`نوشتم`/`I commented`/`نظر گذاشتم`/`ok` and single-word setup answers during `/start`), the assistant's **very first action of the turn** is saving it verbatim as the next write-once `NN-user-message.md` inside the active stage or minor version folder.
  - **Secret redaction before saving:** Before writing `NN-user-message.md`, scan for passwords, API keys, tokens, or private keys. Store any raw secret only in git-ignored `docs/secrets/` (owner-only permissions) and replace it in `NN-user-message.md` with `[redacted -> docs/secrets/credentials.md]`.
  - **Retractions:** Never delete a first-hand record; supersede it with a newer first-hand statement.
- **Two scoped Git commits per cycle:**
  1. **User checkpoint (before any assistant edits):** Stage and commit relevant user edits, inline comments, and any captured `NN-user-message.md` with commit trailer `Source: user`. If the user already committed them, reuse that checkpoint.
  2. **Assistant handoff (after assistant finishes its turn):** Stage and commit the assistant's reviewed changes separately with commit trailer `Source: assistant`.
  - Keep unrelated paths and secrets out of both commits. If Git is unavailable, preserve submitted bytes in place and report the pending checkpoint.
- **Authority & recency (two clean tiers):**
  - **Tier 1 — User (first-hand):** Anything written, spoken, commented, or explicitly answered by the user. Never silently contradict; changing it requires an explicit question or `⚠️ Concern` citing the user's words.
  - **Tier 2 — AI-generated:** Explicit user approvals outrank soft-confirmed recommendations, which outrank unseen drafts.
  - **Recency & conflicts:** Later records override earlier ones on the same topic. If a later AI document contradicts an earlier first-hand user statement, do **not** auto-resolve — raise a question citing both sources.

## 5. Review Round Algorithm & No-Jumping Rule

1. **Open an analysis round:** Create the next numbered file (`NN-analysis-<topic>.md`) inside the active stage folder (`docs/versions/vX/vX.0/<NN>-<stage>/` during Major versions `vX.0`) or active minor folder (`docs/versions/vX/vX.Y/` during Minor versions `vX.Y`, `Y > 0`) in the saved document language:
   - **What I need from you** (2–5 line summary box)
   - **Analysis** (interpret inputs, answer user questions, explain impact, list any **`⚠️ Concerns`**)
   - **Assumptions** (disputable defaults only, with space to accept, correct, or reject)
   - **Questions** (context, realistic options, concrete recommendation, blank **Answer:** field)
   - Optional folded `> [!note]- Technical details` callout. Sections with nothing to resolve may be brief or empty.
   - Update `docs/living/status.md` (`Pending review:`, active `🔵` stage/item, and `Next action:`) so any fresh session can resume directly.
2. **Hand off:** Commit with `Source: assistant`. Link the active analysis file (and any living docs open for feedback), invite inline `COMMENT:` / `نظر:` notes or direct answers, state that saving and replying `done` / `نوشتم` submits them, and display the live Progress Rail.
3. **Process submission:** On `done` / `نوشتم`, `I commented` / `نظر گذاشتم`, or a substantive reply: capture substantive chat input as `NN-user-message.md` if applicable → make the `Source: user` checkpoint commit → inspect the Git diff, answer fields, and `COMMENT:` / `نظر:` markers across the active submission, open living documents, and any reviewed deliverables under `deliverables/`. If `Lifecycle: intake` is active in `docs/living/status.md`, route straight to `/start` §5 (which handles both `v1.0` intake and `v2.0+` delta intake & stage triage).
4. **Reconcile or converge (Strict No-Jumping Rule):**
   - Apply explicit answers and corrections first; treat unanswered recommendations as soft-confirmed only after reading all feedback. Missing undefaultable facts stay open.
   - If the submission contained **any** new inline comment, disputed assumption, new requirement/input, or unresolved clarification, **always** open the next sequentially numbered `NN-analysis-<topic>.md` quoting each comment's source, exact wording, and disposition, and carrying cumulative decisions forward. Never compress reconciliation and execution into one leap.
   - Once the user submits a round with **zero** new comments, disputed assumptions, or unresolved questions, write or update the stage's living doc in `docs/living/` (or execute the converged change), update `docs/living/status.md`, and commit with `Source: assistant`.
   - **Stage stop boundary:** Planning stages (`/start`, `/glossary`, `/method`, `/deliverables`, `/specs`) **stop cleanly** after writing their converged living document, show the updated Progress Rail, and invite the next command — they never silently jump into building a deliverable under `deliverables/`.
5. **Living-document handoff (always offer both routes):** Whenever writing or revising a living document or deliverable, present both choices in the conversation language:
   - **Comment:** Link the actual living file or deliverable and invite inline comments followed by `I commented` / `نظر گذاشتم` (any comment on a living result or deliverable **always** reopens analysis in a fresh numbered file).
   - **Continue:** Name the exact next command or action (noting when a fresh session is recommended).

## 6. Constitutional Lessons Loop & Root-Cause Triage

- **Incremental lesson capture:** Whenever the user corrects something, states a standing preference, or catches a defect, append a short **Lesson candidates** note (2–4 lines) at the bottom of the current analysis or report file. Skip when none occurred.
- **Promotion:** During `/new-version` — or anytime the user asks in chat — curate candidates through normal analysis rounds into:
  - `docs/living/method/playbook.md` (planned product spec list & order, intake defaults, workflow, checks)
  - `docs/living/method/conventions.md` (standing preferences, tone/style, anti-patterns, pre-authorizations, verbosity rules)
  - `docs/living/method/references.md` (`gold` exemplars to imitate vs. `avoid` outputs not to imitate, with a one-line reason)
  - Shared helpers or automated checks when repetition justifies them.
- **Confidence levels:** Mark single observations `[observed once]` (surfaced next time as a disputable assumption). Once confirmed by the user or repeated, promote to `[confirmed]` (applied automatically, listed in one compact line so overriding takes one comment). If the user ever has to repeat a `[confirmed]` rule, flag a repetition miss and strengthen the rule.
- **Root-cause defect triage (works both in `/new-version <defect>` and ordinary chat):** Whenever a defect or workflow friction is reported, classify its root cause honestly before fixing:
  - **Product defect** (bug/gap in specs or `deliverables/`) → resolve through the review protocol; update affected `docs/living/` specs/contracts and rebuild via clean-room `/build` (or, for a pure implementation defect during a Minor `vX.Y` iteration where no living spec changes, either add the regression invariant to `docs/living/` before `/build` or apply the converged fix directly and run the same semantic audit + agreed verification checks).
  - **Project method gap** (missing check, unclear step, or convention in `docs/living/method/`) → fix via review round and record in `docs/living/method/`.
  - **Kit issue** (flaw or friction in the General Kit itself) → create a uniquely named Markdown note in `docs/feedback/` (for example, `YYYY-MM-DD-<slug>.md`) recording the Kit version from `docs/constitution/workspace.md`, affected rule/command, expected vs. observed behavior, impact, and a sanitized example (zero secrets or personal product data) and return the file path for manual handover.
