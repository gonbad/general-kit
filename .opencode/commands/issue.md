---
name: issue
description: Report and diagnose a product defect, Kandoo method gap, or Moom harness issue and resolve it through the analysis protocol.
---

# /issue

Diagnose a defect, unexpected output, or workflow friction inside the active Kandoo version `X.Y`, classify its root cause, and resolve it without breaking active work.

From the Kandoo root read `kandoo_docs/constitution/` (`protocol.md`, `workspace.md`), `kandoo_docs/living/profile.md`, `kandoo_docs/living/status.md`, and `kandoo_docs/living/method/`.

## 1. Capture and inspect

1. If the user invoked `/issue` without describing the problem, ask one concise question in the conversation language for what went wrong (or which file/output shows it).
2. Preserve any substantive user report sent in chat verbatim as the next write-once `NN-user-message.md` in the active `kandoo_docs/versions/X.Y/` folder (with secret redaction) and make the `Moom-Source: user` checkpoint commit before editing anything.
3. Inspect the actual failing output, logs, living specs, and `kandoo_docs/living/method/` rules. Reproduce the defect when possible and collect concrete evidence.

## 2. Classify root cause and analyze

4. Classify the origin honestly into one (or more) of three buckets:
   - **Product defect:** Bug or gap in this product's code, content, assets, or configuration.
   - **Kandoo method gap:** Missing check, unclear step, or unhelpful convention in `kandoo_docs/living/method/`.
   - **Moom harness issue:** Friction or flaw in Moom's own protocol or commands.
5. Open the next numbered analysis file (`NN-issue-<slug>.md`) in `kandoo_docs/versions/X.Y/` following the plain-language protocol:
   - **What I need from you** (2–4 lines)
   - **Analysis** (expected vs. observed behavior, evidence, root-cause classification, proposed fix, and any `⚠️ Concerns`)
   - **Assumptions** (disputable fix details)
   - **Questions** (only non-obvious decisions, with concrete recommendations)
   - Note any **Lesson candidates** that would prevent this issue from recurring.
6. Hand off with `Moom-Source: assistant` commit and wait for `done` / `نوشتم` (unless the fix is genuinely trivial, low-impact, reversible, and has zero open questions/concerns).

## 3. Apply, verify, and record

7. After convergence:
   - **For product defects or Kandoo method gaps:** apply the agreed repair (and update `living/product/` or `living/method/` as needed), re-run verification checks against the original failure, and record a concise numbered resolution note in `kandoo_docs/versions/X.Y/` with real verification evidence.
   - **For Moom harness issues:** append a sanitized Markdown note under `kandoo_docs/feedback/` (Moom version from root `README.md`, affected rule or command, expected vs. observed behavior, impact, and a sanitized example — zero secrets, tokens, personal paths, or private product content) and return the file path for manual handover.
8. Update `kandoo_docs/living/status.md` (preserving the active version `X.Y` and branch `kandoo/vX.Y`, appending a dated event to `## History`), commit with `Moom-Source: assistant`, and hand off with the verification evidence and standard command footer (`/start`, `/new-version`, `/issue`).
