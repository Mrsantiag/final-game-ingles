# Vocabulary Quest – English vocabulary board game
 
Main file: `index.html` (needs internet for Tailwind, FontAwesome, Tone.js and confetti). Images live in the `images/` folder at the project root.
 
- **Study:** 22 words with definition, picture (`images/<word>.png`), pronunciation, search and Flashcards (the picture shows on the back of the card).
- **147 questions** based only on the vocabulary: definitions, word meanings, scenarios, matching, complete the sentence, put the words in order and type the word. No repeats until the whole deck has appeared.
- **Turn difficulty:** Easy / Medium / Hard = 1 / 2 / 3 questions in a row, then a dice roll (base +0 or +1 squares).
- **Game difficulty:** Easy (5 lives, no timer), Medium (3 lives, 30 s), Hardcore (1 life, 20 s). **Modes:** Classic race, Sudden death, Time attack.
- **Points:** +3 normal, +6 matching, +2 combo every 3 correct in a row. **Power Shop:** Shield, Extra Life, Skip Rival, Push Back, Extra Turn, 50/50, Skip Question, +10 seconds.
- **Mystery squares, board events, duels, themes, light mode, music, achievements/XP, live scoreboard, final podium and Hall of Fame** (Top 10 per difficulty, saved in the browser; only Classic races).
## Publish
Upload `index.html` and the `images/` folder to the repository root. It will be available at https://TU-USUARIO.github.io/NOMBRE-REPO/
File names are case-sensitive on GitHub Pages: they must match `STUDY_IMAGES` exactly (for example `images/check-in-with.png`).
 
## Add or edit content
- Questions: search `questionsDatabase` (kinds `def`, `word`, `scenario`, `matching`). `cloze`, `order` and `type` come from the list `S` (sentence + word).
- New word: add a line to `vocabList`, one sentence to `S`, and (optional) its picture in `STUDY_IMAGES`.
