# Speaker-led presentation workflow

Server mode: none

At each living-document handoff show both choices from docs/constitution/general.md. For example, link the agreed idea so the participant can comment and reply “I commented” or «نظر گذاشتم», or run `/structure` to accept it softly and start the next step.

| Command | Mode | Stage | فارسی | Exit or condition |
| --- | --- | --- | --- | --- |
| `/idea` | ai | Idea and research | ایده و پژوهش | Audience, speaker's thesis and supporting material resolved |
| `/structure` | ai | Chapters | فصل‌بندی | Sections, chapters and navigable milestones agreed |
| `/outline` | ai | Slide outline | طرح اسلایدها | Stable IDs, claims, notes and interaction outcomes specified |
| `/styling` | ai | Visual style | سبک | Representative typography, layout and direction reviewed |
| `/assets` | ai | Assets | دارایی‌ها | Local assets identified and any external prompts prepared |
| — | human | External assets | تولید دستی | Requested media returned and matched, or skipped when all assets are local |
| `/build` | tool | Build | ساخت | Accepted representative slide and working offline deck |
| `/deliver` | ai | Deliver | تحویل | Transferred folder checked, speaker rehearsal and any remaining venue checks recorded |

For external assets, provide the image prompt or narration text and expected result in docs/living/assets.md. Create src/assets/incoming/ for returned files. Resume on “assets ready” or «دارایی‌ها آماده است». Match returns by content hash, retain previous takes, and record an explicit skip when there is no external work. Each step uses the analysis rounds in docs/constitution/general.md.

References in `docs/references/`: `intake.md`, `workflow.md`, `slides.md`, `visuals.md`, `quality.md`.
