# Wonderwoman

A collection of [Claude skills](https://support.claude.com/en/articles/12512176-what-are-skills) I've built myself. Each skill has its own folder.

| Skill | What it does |
|---|---|
| [Vocabulary Flashcard](#vocabulary-flashcard) | Turns a vocabulary list into an Anki deck |

## Installing a skill

Download the `.skill` file from the skill's folder, then:

- **Claude app:** upload it in the skills section of your settings.
- **Claude Code:** a `.skill` file is a zip archive, so unzip it into your skills folder:

  ```bash
  mkdir -p ~/.claude/skills
  unzip flashcard/vocabulary-flashcard.skill -d ~/.claude/skills/
  ```

## Vocabulary Flashcard

📦 [`flashcard/vocabulary-flashcard.skill`](flashcard/vocabulary-flashcard.skill)

Give Claude a word list as a PDF, image, screenshot or pasted text, and get back a CSV file ready to import into [Anki](https://apps.ankiweb.net/). Handwritten lists work too.

It works for any language you are learning, and you choose which language goes on the front and which on the back. For example, learning German with English on the front:

| Front | Back |
|---|---|
| **chance, opportunity**<br>*Nomen* | die Gelegenheit, -en<br>*Nomen*<br>Das ist eine gute Gelegenheit für dich. |

**Features**

- Every card has the word type on both sides and a short example sentence on the back, in the language you are learning.
- Words come with the grammar you need to memorise, such as articles, plurals, verb forms and cases.
- Spelling mistakes in the source are corrected and reported. Unreadable words are listed for you to check, not guessed.
- Identical entries are merged. Similar ones are kept separate and flagged for review.
- Cards are tagged by lesson, word type and direction, so you can study one group at a time.

**How to use it**

1. Share your word list and ask, for example: *"Make Anki cards from this."*
2. Answer a few questions: the language you are learning, front and back languages, file name and card order. You can also ask for both directions, which gives you two files.
3. Import the CSV into Anki.

The CSV is built by a Python script that uses only the standard library, so Python 3 is the only requirement.
