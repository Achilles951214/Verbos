# Verbos — Verb Speed Drill

A live, timed, adaptive version of the Timed Verb Forms Test. It trains fast retrieval of
**verb + person + tense/mood**.

- **The whole app is `index.html`.** HTML, CSS and JS are in one file, with no libraries and no server.
  It works offline and opens by double-click.
- The other files (`manifest.webmanifest`, `service-worker.js`, `icons/`) are used only when the app
  is served from GitHub Pages. They let it be added to a phone home screen like Conjuga.
- Progress is stored in `localStorage`. Use **Export JSON** and **Import JSON** on the home screen to back it up or move it.

## Modes

| Mode | What it does |
|---|---|
| Warm-up | 12 prompts: the 8 Version A misses plus 4 of your slowest forms. For daily use. |
| Test | 20 items, 4 from each of Tiers 1–5, no duplicates. Seeded, so the same version name (e.g. "Version C") always replays the same set. **Print** makes a paper copy with an answer key. |
| Drill | Adaptive and endless. Uses a Leitner scheme: Box 1 is missed/new, Box 2 is right once, Box 3 is retired after 3 fast right answers in a row. A retired form comes back once a week as a spot-check. |
| Switch | 4 sets of 6 prompts. Each set keeps one verb and one tense while the subject changes every prompt, and never repeats back to back. The yo↔él, nosotros↔ellos and tú↔él switches are weighted higher. |
| Context | 20 trigger sentences picked from 82 built-in ones plus any you add in Settings (`sentence | answer | tier`). |
| Tier focus | 20 adaptive prompts from one tier (1–9). |

## Scoring

- Each prompt records time to first key, time to Enter, what you typed, the answer, right/wrong and accent-only errors.
- Speed bands are fast < 4 s, ok 4–6 s and slow > 6 s. After 12 s the prompt times out and counts as wrong.
- An accent-only mistake counts as right but is flagged, unless **Strict accents** is on. Tier 3 (imperfect) is always strict.
- For haber tenses and reflexive verbs, the app tells you which part was wrong: auxiliary, participle or pronoun.
- -se imperfect subjunctive forms (*hiciese*, *hubiese*) are accepted.
- At the end of a session you get a copyable **session log** for the Friday check-in and a **CSV** download.

## Keys

`Enter` checks the answer · `↑` shows the last answer again · `Esc` ends the session ·
`a'` → á, `n~` → ñ, `u:` → ü. On-screen buttons are also available for á é í ó ú ñ ü.

## Self-test

Open `index.html?selftest`. It checks the conjugation generator against the Section 9 list from the spec,
about 140 more rule checks, and every built-in context sentence. It also checks the grading, Test-mode balance and replay,
Switch-mode person order, the Leitner boxes, the starter weights and export/import.
