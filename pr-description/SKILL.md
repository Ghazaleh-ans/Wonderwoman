---
name: pr-description
description: Write a pull request title and description for the current git branch (its diff against main) in ASD-STE100 Simplified Technical English, and save it as a Markdown file. Use this whenever the user asks for a PR description, PR message, PR body, pull request text, or "write up this branch for review", even if they do not say "description". Do not use it for commit messages.
---

# PR description

Write a short PR title and description for the work on the current branch. Save it to a Markdown file. The user reads it, checks it, and opens the PR.

Reviewers read many PRs. They want the purpose, the big changes, how to check them, and anything that surprises. They do not want a file-by-file list. Keep every section as short as possible.

## Steps

1. **Ask for the issue.** Always ask which issue the PR closes, even if the branch name or commits show a number. The user can say "none". Accept a number or a URL.
2. **Read the issue.** Try `gh issue view <n>`. If `gh` is not logged in, use `curl -s https://api.github.com/repos/<owner>/<repo>/issues/<n>` (get `<owner>/<repo>` from `git remote get-url origin`). If both fail, ask the user to paste the issue text. The issue is necessary to find the deviations for the Notes section.
3. **Read the branch changes.** Compare against `main` (use `origin/main` if there is no local `main`):
   - `git log --format='%h %s%n%b' main..HEAD`
   - `git diff --stat main...HEAD`
   - `git diff main...HEAD` (read the full diff, not only the stat)

   Use only committed changes. If `git status` shows uncommitted changes, tell the user that the file does not include them.
4. **Write the text** with the template below. Do not save it yet.
5. **Ask where to save it.** Always ask the user for the path before you write the file, even if the location looks obvious. Suggest `<repo root>/PR.md` (get the root from `git rev-parse --show-toplevel`). If a file already exists at the path that the user gives, tell the user and ask before you overwrite it.
6. **Tell the user** the path, plus anything that they must check (for example, an acceptance criterion that the branch does not meet). Do not repeat the full file in chat.

## Template

```markdown
Title: <type>(<scope>): <summary>

Closes <issue URL>

## Summary
<1–2 lines>

## Description
<max 3 lines>

## How to test
- <step>
- <step>

## Notes
- <item>
```

- **Title**: Conventional Commits. Put `#<n> ` in front when there is an issue, for example `#29 feat(frontend): add per-account transactions page`. Use the scope from the area that the branch changes. Use the lowercase imperative, with no period at the end. If the repo has commit rules (AGENTS.md, CLAUDE.md, CONTRIBUTING.md), use them.
- **Closes**: the full issue URL, so that GitHub shows a link and closes the issue on merge. If there is no issue, remove this line.
- **Summary**: max 2 lines. What the PR does and why.
- **Description**: max 3 lines. The main parts of the change. Do not include details that a reviewer can see in the diff.
- **How to test**: a bullet list of the steps that a reviewer does to see the big changes work. Give only the main paths, not each small detail. Write one action per bullet, in the imperative. Include the expected result when it is not clear.
- **Notes**: things that are not in the other sections:
  - decisions that are different from the issue, and why
  - work that stays for other PRs
  - large changes that the issue did not ask for (not small details)
  - things that a reviewer must know before merge (migrations, new env vars, breaking changes)

  If there is nothing, write `None.`

Do not mention Claude, Claude Code, or AI anywhere in the file. Do not add a footer.

Do not say that tests, lint, or builds pass unless you ran them in this session.

## ASD-STE100 writing rules

Use the STE writing rules and simple words. Code names, routes, file names, commands, and technical names are allowed. Put them in backticks.

- Use a maximum of 20 words in an instruction and 25 words in a description sentence.
- Write one instruction in each sentence. Use the imperative for instructions ("Open the page.").
- Put a condition first: "If the account has no transactions, the page shows an empty state."
- Use the active voice. Use the simple present, simple past, or future tense.
- Do not use the "-ing" form of a verb, except in a technical name.
- Use articles ("the", "a") and do not omit them.
- Do not use phrasal verbs where a simple verb is possible ("start", not "set off").
- Use one word for one thing. Do not change between synonyms.
- Do not use noun clusters with more than three words. Break them up with "of" or "for".
- Use simple words:

| Do not use | Use |
|---|---|
| display | show |
| ensure | make sure |
| utilize | use |
| initiate, commence | start |
| terminate | stop |
| facilitate | help |
| approximately | about |
| in order to | to |
| prior to | before |
| in addition to | also |
| implement | add, make |
| leverage | use |

## Example

```markdown
Title: #29 feat(frontend): add per-account transactions page

Closes https://github.com/<owner>/<repo>/issues/29

## Summary
Add a page that shows the transactions of one account. Users can delete a transaction from the list.

## Description
The page shows each transaction with its category, date, and signed amount. Users can filter by income or expense. An account switcher changes the account, and `/transactions` opens the last account.

## How to test
- Open an account from the Accounts page.
- Make sure that the rows, amounts, and categories are correct.
- Use the All, Income, and Expense filter.
- Delete a transaction. The row disappears without a page reload.
- Open `/accounts/<random-uuid>/transactions`. The 404 page shows.

## Notes
- "Delete" replaces "Void". The backend has no status column, and `DELETE` removes the transaction permanently.
- There is no "Back to accounts" link. The account switcher and the main navigation replace it.
- The page loads a maximum of 200 transactions. Pagination stays for a different PR.
- The PR also removes the mobile top bar from the app shell.
```
