# Translation Readiness Check · Prototype Brief

> Module 2 · Prototype the Idea Worth Building. The sharpened idea and the build prompt behind [`translation-readiness-check.html`](translation-readiness-check.html). All data in the prototype is synthetic.

## Idea filter

- **Fake Good or Boring Killer:** Boring Killer. It takes over a tedious step in an existing workflow (checking a returned translation file row by row) instead of adding a new screen to watch.
- **Use case:** automation (the checks run on their own) + augmentation (the person still decides and fixes).

## Sharpened idea

- **User:** a consultant who has just received a customer's returned translation file for one survey language, before importing it.
- **Screen:** one results screen, shown after the returned file is uploaded and before import.
- **Testable assumption:** the consultant trusts the report enough to fix only the flagged rows and skip checking every row by hand.
- **What it takes off their plate:** manual validation of returned files: comparing rows against the source, re-aligning shifted rows, and hunting for blanks after import.

## Build prompt

**Role:** You are building a low-fidelity prototype for a consultant who validates returned survey translation files before import.

**Task:** Build one screen that shows the result of checking a returned translation file against the source survey: a single verdict, counts by issue type, and a filterable list of the rows that need fixing.

**Constraints:**
- One screen, static HTML, no backend. Synthetic survey strings only.
- Match rows by string key, never by row order; show which key and row each issue comes from.
- Issue types: missing translation, misaligned row, HTML tag or placeholder mismatch, likely truncated, source key changed since last round, do-not-translate term changed, duplicate (cost info, not blocking).
- Do not import anything. "Import" is a labeled button that asks for confirmation and then says it isn't connected (a write action needs a human's confirmation).
- Do not call any machine translation or external service.
- Mark anything the check can't decide as "Needs review", not as an error.
- Support right-to-left text (Arabic sample).

**Format:** Header (survey, language, file) → verdict banner ("Ready to import" or "Fix N of M rows") → issue-type chips that filter the list → issue table (Row | Key | Source (EN) | Returned | Issue | Suggested fix) → actions (Download fix list, Import clean rows). Two sample files to switch between: de-DE (a few issues) and ar-SA (right-to-left, more issues).

## Check against the constraints

- Matches by key: each issue names its key and row.
- Never imports: "Import" asks for confirmation, says imported rows go to a sandbox, then says it isn't connected. "Download fix list" is labeled only.
- No external services: none are called; strings and the "ShopRight" brand are made up.
- "Needs review" is used for an English brand name inside Arabic text, which can't be judged without rendering.
