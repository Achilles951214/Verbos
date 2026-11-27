# Verbos — Verb Speed Drill (phone, oral version)

Timed, adaptive drills for spoken retrieval of **verb + person + tense/mood**. No typing:

1. A prompt appears and the clock starts (a thin bar fills over 10 s and turns amber at 6 s, red at 10 s).
2. Say the form out loud.
3. Tap **Reveal** (or tap anywhere on the card). The clock stops and the app shows your time with a speed
   label (fast < 4 s, ok 4–6 s, slow > 6 s) and the correct form. The stressed vowel is underlined and written accents are highlighted.
   Below that is the rule as stem + ending (e.g. *hic- + ieron*, *tendr- + é*). The *-se* form is shown as an alternate, and in Context mode the trigger rule.
4. Tap **Missed** (left) or **Got it** (right). **Hear it** speaks the form; it doesn't affect the mark.
   **Undo** fixes a mis-tap.

Be strict: hesitated, self-corrected, or wrong accent/ending = Missed.

## Install on a phone

Open <https://achilles951214.github.io/Verbos/> in Safari or Chrome and use Share → **Add to Home Screen**.
It then opens full-screen and works offline. The whole app is the one file `index.html`. The manifest, service worker and icons
are only used when it is served from a web host. The screen stays awake during a session (Wake Lock API, where supported).

On a laptop: Space = Reveal, ← or J = Missed, → or K = Got it, H = Hear it, U = Undo, Esc = End.

## Modes

| Mode | What it does |
|---|---|
| Test (20) | 4 from each of Tiers 1–5, no duplicates. Seeded, so the same version name ("Version C") always replays the same set. No Hear it. Results go to the trend line but do not move forms between Boxes. **Print** makes a paper copy with an answer key. |
| Drill | Adaptive and endless, with a summary every 20 prompts. Uses a Leitner scheme: Box 1 is new/missed, Box 2 is right once, Box 3 is retired after 3 fast Got its in a row. A retired form comes back once a week as a spot-check. |
| Tier focus | The Drill limited to one tier (1–9). |
| Context | 20 trigger sentences chosen from 82 built-in ones plus your own (Settings: `sentence \| answer \| tier \| English \| rule`). The English meaning is shown in small type (a setting). |
| Switch | 5 rounds by default (you can choose). Each round keeps one verb and one tense while the person changes on every prompt. The person never repeats back to back, and yo↔él, nosotros↔ellos and tú↔él are weighted higher. |

## Summary

After a Test, or after every 20 prompts in the other modes, you get a summary: score, average time (all items and correct items), slow count, the level read and a comparison with your last three sessions in the same mode.
It also lists missed and slow forms with a **Copy** button. Progress is stored in `localStorage`; **Export/Import JSON** on the home screen backs it up.

## Settings

Vosotros, speech voice (es-ES / es-MX), English in Context, 10-second bar, vibration on Reveal, hands-free mode,
theme, font size, which tiers the Drill uses, and your own trigger sentences.

**Hands-free mode** reads the prompt aloud, waits 4 s, then says and shows the answer. You then tap Got it or Missed. It is not used in Test.

## Self-test

Open `index.html?selftest`. It checks:

- the Section 10 list from the spec, plus about 140 more conjugation checks;
- the stem + ending lines and the stress highlighting;
- all built-in context sentences;
- Test-mode balance and replay;
- Switch-mode person order;
- the Leitner boxes, starter weights, export/import and the summary format.
