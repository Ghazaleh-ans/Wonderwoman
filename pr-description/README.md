# PR Description

Ask Claude to write up your branch, and get back a Markdown file with a pull request title and description, ready to paste into GitHub. Claude reads the linked issue and everything you committed since `main`, then writes a short text for the reviewer.

The text is in [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/): short sentences, simple words and the active voice. This makes it easy to read for everyone on the team, including people who are not native English speakers.

For example:

```markdown
Title: #12 feat(accounts): add transaction filter

Closes https://github.com/<owner>/<repo>/issues/12

## Summary
Add a filter to the transactions page. Users can show only income or only expenses.

## Description
The filter has three options: All, Income, and Expense. The page keeps the selected option in the URL.

## How to test
- Open the transactions page of an account.
- Select "Income". The list shows only income.
- Reload the page. The filter does not change.

## Notes
- The issue also asks for a date filter. That work stays for a different PR.
```

## Features

- **Short on purpose.** The summary has a maximum of two lines and the description a maximum of three. There is no file-by-file list, because reviewers can see that in the diff.
- **Compared with the issue.** Decisions that differ from the issue, work left for later and large unrequested changes go in the Notes section.
- **Clear test steps.** Reviewers get the main paths to try, with the expected result where it is not obvious.
- **Warnings before merge.** Migrations, new environment variables and breaking changes are listed in the Notes.
- **Follows your commit rules.** Titles use [Conventional Commits](https://www.conventionalcommits.org/), unless the repository has its own rules in `AGENTS.md`, `CLAUDE.md` or `CONTRIBUTING.md`.
- **No unproven claims.** It does not say that tests, lint or builds pass unless Claude ran them in the same session.
- **No AI footer.** The file does not mention Claude or AI.

## Requirements

- [Claude Code](https://code.claude.com/docs), because the skill runs `git` commands in your local repository.
- A repository with a `main` branch. The skill always compares your branch against `main`, or against `origin/main` if there is no local one.
- Optional: the [GitHub CLI](https://cli.github.com/) (`gh`), logged in, so that Claude can read issues in private repositories. Without it, Claude tries the public GitHub API, then asks you to paste the issue text.

## Installation

The skill is a single file, [`SKILL.md`](SKILL.md). Copy it into your skills folder. From the root of this repository, run:

```bash
mkdir -p ~/.claude/skills/pr-description
cp pr-description/SKILL.md ~/.claude/skills/pr-description/
```

This makes the skill available in all your projects. To use it in one project only, copy it into `.claude/skills/pr-description/` inside that project instead.

## Usage

1. Commit your work. Uncommitted changes are not included, and Claude tells you if there are any.
2. On your branch, ask for example: *"Write a PR description."* You can also type `/pr-description`.
3. Tell Claude which issue the PR closes, as a number or a URL. If there is no issue, say "none".
4. Choose where to save the file. Claude suggests `PR.md` in the root of the repository, and asks before it overwrites an existing file.
5. Read the file and check anything that Claude points out, such as an acceptance criterion that the branch does not meet.
6. Open the PR yourself. Paste the text after `Title:` into the title field, and everything below that line into the description.

The skill does not open the PR, push your branch or commit the file. If you save the file inside the repository, take care not to commit it by accident.

It is also not meant for commit messages.

## What is in the file

| Section | Content |
|---|---|
| **Title** | `<type>(<scope>): <summary>`, with the issue number in front if there is one |
| **Closes** | The full issue URL, so that GitHub closes the issue on merge. Left out if there is no issue. |
| **Summary** | What the PR does and why |
| **Description** | The main parts of the change |
| **How to test** | The steps to see the big changes work, one action per bullet |
| **Notes** | Differences from the issue, work left for other PRs, large extra changes and things to know before merge. `None.` if there is nothing. |

## Customisation

To change how the skill works, edit your copy of `SKILL.md`:

- **Base branch:** replace `main` in step 3 if your team merges into another branch, such as `develop`.
- **Sections and length:** change the template and the rules below it.
- **Language style:** change the writing rules and the word table.
