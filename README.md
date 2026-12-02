# Vocabulary Quest – English vocabulary board game

Same board game as the sign-language one, now with English vocabulary:
- **Study:** 22 words with their definitions (search box included).
- **Game:** board race for 1 to 4 players, with customizable player names. Each turn you choose Easy (1 question, +1 square), Medium (2, +2) or Hard (3, +3). Questions include multiple-choice definitions, word meanings, real-life scenarios and twelve matching exercises, including situation-based matches. Questions never repeat until all 54 have appeared.

## Publish
Upload `ingles.html` to the same GitHub repository (Add file → Upload files).
It will be available at: https://TU-USUARIO.github.io/NOMBRE-REPO/ingles.html
(To use it in a separate repository, rename the file to `index.html`.)

## Add or edit questions
Open `ingles.html`, search for `questionsDatabase` and copy an existing block. Fields:
`cat` (category), `kind` ("def" = shows a definition, choose the word / "word" = shows a word, choose the meaning / "scenario" = shows a real-life case, choose the fitting concept / "matching" = match each `meaning` with its `concept` in `pairs`),
For multiple-choice questions, use `shown`, `options` and `answer` (which must match one option exactly). For matching questions, use `shown` and `pairs`, with each pair containing a `concept` and its matching `meaning`. Use a new `id`.
To add a word to the Study section, add a line to `vocabList`.
