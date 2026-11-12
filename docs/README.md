# Site build

This folder is what GitHub Pages serves (Settings → Pages → `main` / `/docs`).

- `index.html` — the page shell (top bar, sidebar, article, quiz host)
- `styles.css` — the space theme (dark by default, light toggle, CSS starfield)
- `app.js` — navigation, search, theme, quiz engine and the progress store
- `content.js` — **generated**. Every section pre-rendered to HTML by `build.py`
- `build.py` — reads `../course/*.md` and `../course/quizzes.json`

## Rebuild after editing the course

```bash
cd docs && python3 build.py
```

Requires the `markdown` Python package.

## Adding a quiz

Add an entry to `../course/quizzes.json` keyed by the section id (`mission-01` …).
Each quiz is:

```json
{
  "title": "Mission 1 — The Sun",
  "questions": [
    { "q": "What is the Sun?", "options": ["A planet", "A star"], "answer": 1, "why": "The Sun is a star." }
  ]
}
```

`answer` is a **0-based** index into `options`. `why` is shown after answering.

## Progress store

Saved in `localStorage` under `space-course.progress.v2`:

```js
{ v:2, name, done:{sid:true}, doneAt:{sid:iso}, updated,
  quiz:{ sid:{ answers:{qi:optionIndex}, best, last, total, attempts, sig, lastAt } } }
```

`best` is the highest score ever, `last` the most recent. `attempts` counts distinct
answer sets (`sig` stops a revisiting student inflating the count). An imported file
is validated and normalised, so a wrong file can never wipe a student's stars.

## Audit test

`tests/progress-audit.mjs` drives a real headless Chrome over the DevTools Protocol
and exercises the progress system the way a child would — real button clicks, real
file-picker input (`DOM.setFileInputFiles`). It checks the dashboard maths against
the raw store, export/import round-tripping, reload persistence, bad-file rejection,
reset behaviour and page responsiveness.

```bash
node tests/progress-audit.mjs                                    # against the live site
node tests/progress-audit.mjs http://127.0.0.1:8000/index.html   # against a local server
```

Exits non-zero if any check fails. Needs Chrome (`CHROME_BIN` to override).
