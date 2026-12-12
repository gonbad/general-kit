---
name: glossary
description: Extract, align, and converge shared domain vocabulary into docs/living/glossary.md.
---

# /glossary

Align shared domain terminology early so every spec, conversation, UI label, and deliverable uses consistent language.

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/sources.md`, and `docs/living/glossary.md`. Also read `docs/initial/01-intake/00-idea-input.md` (or the active version's `00-input.md`) if needed for raw domain phrasing.

## 1. Gather candidate terms

1. Check `docs/living/sources.md` first:
   - If any source provides an existing `glossary.md` or established product vocabulary for `/glossary`, inspect it and propose it as the starting baseline, explicitly calling out terms added, changed, or dropped for this Project.
   - Ignore `secrets/` and `avoid`-tagged items unless explicitly instructed.
2. Extract key domain nouns, roles, product components, and workflow concepts from the user's goal and existing materials. Suggest clearer alternatives where draft terms overlap or risk confusing end users.
3. **Example granularity (when starting from scratch):**

   | Term (EN) | Audience / UI Term | Meaning |
   | :--- | :--- | :--- |
   | **Workspace** | فضای کار | Root folder storing all user projects and chats on the local device. |
   | **Ticket** | بلیط | Short-lived signed token granting access to one external service with defined limits. |

   Focus on genuine domain concepts (typically 5–20 rows); skip trivial everyday words.

## 2. Run focused review rounds

4. Determine the active record folder:
   - During `initial`: create or reuse the next sequentially numbered stage folder **`docs/initial/<NN>-glossary/`** (typically `02-glossary/`).
   - During post-initial versions (`v1.1`+): use the active **`docs/versions/vX.Y/`** folder.
5. Open the next numbered analysis file (`NN-analysis-glossary.md`) with:
   - **What I need from you** (2–4 lines)
   - **Proposed Glossary Table** (`Term (EN)` · `Audience / UI Term` · `Meaning` · `Notes / alternatives`)
   - Any **`⚠️ Concerns`** (for example, overloaded terms or confusing technical jargon exposed to non-technical users)
   - **Assumptions** and **Questions** (only genuinely disputable naming choices, each with a recommendation and blank **Answer:** field).
6. Update `docs/living/status.md` (`Pending review:`, `Current focus:`, `🔵 /glossary` on the Progress Rail during `initial`, and `Next action:`), commit with `Source: assistant`, push if backup is enabled, link the analysis file, invite inline `COMMENT:` / `نظر:` notes and `done` (`نوشتم`), and show the Progress Rail.
7. On submission, follow `docs/constitution/protocol.md` §5 strictly: checkpoint with `Source: user`, and if **any** new comment, disputed assumption, or unresolved question exists, open `(NN+1)-analysis-glossary.md` rather than writing `docs/living/glossary.md` early.

## 3. Converge and hand off

8. Once a round converges with zero new comments, disputed assumptions, or open questions:
   - Write the settled table cleanly into **`docs/living/glossary.md`** (removing review-only columns like `Notes / alternatives` if no longer needed).
   - Update `docs/living/status.md` (`Pending review: none`, dated history entry; during `initial`, mark `✅ /glossary` and set `Next action: /method`; during `v1.1`+, set `Next action:` to the active version's next step).
   - Commit with `Source: assistant` and push if backup is enabled.
9. Stop cleanly — never jump ahead into another stage. Hand off with:
   - **Comment:** Link `docs/living/glossary.md` inviting inline comments (`I commented` / `نظر گذاشتم`),
   - **Continue:** During `initial`, run **`/method`** (fresh or same session); during `v1.1`+, continue the active iteration or run `/build` as needed,
   - Updated Progress Rail and standard command footer.
