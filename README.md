# Life English

Two parts in one app:

- **Daily English**: 120 everyday topics, full lessons with audio (browser speech), Vietnamese meanings,
  conversations, self-talk scripts and saved-word flashcards.
- **Today**: the home screen with a daily plan (word review, next C1 lesson, a related topic, feedback) and a streak. **Ask Claude** buttons (journal, writing, speaking) open the Claude desktop app with your text and a correction request filled in; on a phone, or when the text is too long for a link, they copy it for you to paste. Feedback also works by copying, and the Mistakes notebook imports Claude's "wrong → right | reason" lines.
- **Path to C1**: 28 step-by-step units from B1 to C1 (6 B1, 10 B2, 12 C1). Each unit has 5 lessons (words, grammar, read & listen, speak, write & check) and a practice week, plus a 24-question level check. Content in `data/c1/`.
- **Speaking & writing**: 24 lectures (12 speaking, 12 writing, B1 to C1), each with Learn, Practise and Final task steps; a practice gym with 72 prompts; best practices and a weekly plan. Content in `data/skills.json`.
- **IELTS 7.0 (General Training)**: 24-week plan with weekly focus, checklist, countdown, score converter
  and score log; 240 words in 16 topics with quizzes; 12 grammar lessons with quizzes; a full 40-question
  GT reading test; a full 4-part listening test (spoken by the browser), 40 dictation sentences and a
  numbers & spelling drill; letter and essay guides, 9 model answers, idea bank and a timed writing pad;
  speaking Parts 1–3 with 70+ model answers, 24 cue cards, timer and voice recorder.
  Content lives in `data/ielts/*.json`.

## Install
- **Windows (Edge/Chrome):** open the site, then click the install icon in the address bar (or menu → Apps → Install).
- **Android (Chrome):** menu → Add to Home screen / Install app.
- **iPhone (Safari):** Share → Add to Home Screen.

## Add a topic
1. Add `data/topic-N.json` (same shape as `data/topic-3.json`).
2. Set `"ready": true` for topic N in `data/topics.json`.
3. Bump `VERSION` in `sw.js`.
