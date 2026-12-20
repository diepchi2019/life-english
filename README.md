# Life English

Two parts in one app:

- **Daily English**: 120 everyday topics, full lessons with audio (browser speech), Vietnamese meanings,
  conversations, self-talk scripts and saved-word flashcards.
- **IELTS 7.0**: a 5-step study plan with checklist, countdown and score log; band 7 topic vocabulary;
  a reading passage with True/False/Not Given; listening dictation; Task 1 and Task 2 models with a timed
  writing pad; speaking Parts 1–3 with model answers and a cue card timer. Content is in `data/ielts.json`.

## Install
- **Windows (Edge/Chrome):** open the site, then click the install icon in the address bar (or menu → Apps → Install).
- **Android (Chrome):** menu → Add to Home screen / Install app.
- **iPhone (Safari):** Share → Add to Home Screen.

## Add a topic
1. Add `data/topic-N.json` (same shape as `data/topic-3.json`).
2. Set `"ready": true` for topic N in `data/topics.json`.
3. Bump `VERSION` in `sw.js`.
