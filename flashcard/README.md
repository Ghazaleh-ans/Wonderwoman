# Vocabulary Flashcard

Give Claude a word list as a PDF, image, screenshot or pasted text, and get back a CSV file ready to import into [Anki](https://apps.ankiweb.net/). Handwritten lists work too.

It works for any language you are learning, and you choose which language goes on the front and which on the back. For example, learning German with English on the front:

| Front | Back |
|---|---|
| **chance, opportunity**<br>*Nomen* | die Gelegenheit, -en<br>*Nomen*<br>Das ist eine gute Gelegenheit für dich. |

## Features

- Every card has the word type on both sides and a short example sentence on the back, in the language you are learning.
- Words come with the grammar you need to memorise, such as articles, plurals, verb forms and cases.
- Spelling mistakes in the source are corrected and reported. Unreadable words are listed for you to check, not guessed.
- Identical entries are merged. Similar ones are kept separate and flagged for review.
- Cards are tagged by lesson, word type and direction, so you can study one group at a time.

## Installation

Download [`vocabulary-flashcard.skill`](vocabulary-flashcard.skill), then:

- **Claude app:** upload it in the skills section of your settings.
- **Claude Code:** a `.skill` file is a zip archive, so unzip it into your skills folder. From the folder containing the file, run:

  ```bash
  mkdir -p ~/.claude/skills
  unzip vocabulary-flashcard.skill -d ~/.claude/skills/
  ```

  Claude Code also needs Python 3 on your machine. There are no other packages to install.

## Usage

1. Share your word list and ask, for example: *"Make Anki cards from this."*
2. Answer a few questions: the language you are learning, front and back languages, file name and card order. You can also ask for both directions, which gives you two files.
3. Import the CSV into Anki.
