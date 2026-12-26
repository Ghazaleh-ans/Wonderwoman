# PR Review

Ask Claude to review a pull request, and get back a Markdown report with the problems it found and a comment for each one, ready to paste into the PR. Claude reads the PR, the linked issue and the code around the change, and runs the checks that your CI runs.

It works for any project, and you can add your own points to check. The report is in [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/): short sentences, simple words and the active voice. This makes it easy to read for everyone on the team, including people who are not native English speakers.

For example, one row of the findings table:

| # | Severity | Where | Problem | Comment to post | Suggested fix | How to reproduce |
|---|---|---|---|---|---|---|
| 2 | 🟠 Medium | `validation.ts:87` | The code keeps the minus sign only at index 0. If the input starts with a space, `" -250"` becomes `250`, and the app saves a positive value. | "When I paste `-250` with a space in front, the minus sign disappears and the app saves 250. Could we trim the input first?" | `amount.trim()` before the filter | 1. Open the form. 2. Paste ` -250` in the amount field. 3. The field shows `250`. |

## Features

- **Your own checks first.** Before each review, Claude asks if there is anything specific to check. Write it in the chat, or give the path of a file that contains it.
- **Compared with the issue.** Each acceptance criterion is marked as met or not met, with evidence.
- **Follows your project's rules.** Claude reads `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` and the lint configuration, and gives them priority over its general checklist.
- **More than the diff.** Claude also reads the code that uses the changed parts, where many bugs hide.
- **Real check results.** Type check, lint, tests and build are run, not assumed. Anything that could not run is listed.
- **Honest about doubt.** Bugs, questions about the issue and unverified suspicions are kept apart. Suspicions are marked `needs check`.
- **Friendly comments.** They are short, in the first person, and make sense on their own when you paste them.

## Requirements

- [Claude Code](https://code.claude.com/docs), because the skill runs commands in your local repository.
- A local copy of the project, with its dependencies installed if you want Claude to run the tests and the build.
- Optional: the [GitHub CLI](https://cli.github.com/) (`gh`), logged in, so that Claude can read PRs and issues in private repositories. Without it, Claude tries the public GitHub API, then asks you to paste the text.

For projects on other hosts, Claude uses the tool of that host, such as `glab` for GitLab.

## Installation

The skill has two files: [`SKILL.md`](SKILL.md) and [`references/checklist.md`](references/checklist.md). Copy both into your skills folder. From the root of this repository, run:

```bash
mkdir -p ~/.claude/skills/pr-review
cp -R pr-review/SKILL.md pr-review/references ~/.claude/skills/pr-review/
```

This makes the skill available in all your projects. To use it in one project only, copy the files into `.claude/skills/pr-review/` inside that project instead.

## Usage

1. Open Claude Code in the project and check out the branch of the PR. If it is not checked out, Claude asks before it changes the branch.
2. Ask for example: *"Review PR 42."* You can also paste a PR link or type `/pr-review`.
3. Tell Claude if there is anything specific to check. If there is nothing, say "no".
4. Choose where to save the report. Claude suggests `review-pr-<n>.md` in the root of the repository, and asks before it overwrites an existing file.
5. Read the report. Try the rows marked `needs check` yourself before you post them.
6. Paste the comments that you agree with into the PR.

To skip the questions, put the answers in your request: *"Review PR 42. Check the rules in `docs/review-rules.md`. Save it to the repo root."*

The skill does not edit your code, commit, push or post to the PR. If you save the report inside the repository, take care not to commit it by accident.

It is also not meant for writing PR descriptions. Use [PR Description](../pr-description/README.md) for that.

## What it checks

Claude skips the areas that do not apply to your project.

| Area | Examples |
|---|---|
| **Scope** | Missing issue items, changes that nobody asked for |
| **Logic** | Limits, empty values, dates, money, similar functions that were not updated |
| **Errors** | Failures that are hidden or leave incomplete data |
| **Security and privacy** | Permissions, input validation, exposed secrets, private data in logs |
| **Data and APIs** | Unsafe migrations, changes that break other users of the API |
| **Performance and concurrency** | Queries in loops, missing limits, simultaneous requests |
| **User interface** | Accessibility, forms, screen sizes, translations |
| **Tests** | Missing cases, tests that pass without the change |
| **Code quality** | Project patterns, dead code, docs, new dependencies |

## What is in the report

| Section | Content |
|---|---|
| **Checks run** | The commands and their real results, and what could not run |
| **Specific checks** | The result of each point that you asked for. Left out if there are none. |
| **Acceptance criteria** | The items of the issue, met or not met |
| **Findings** | One row per problem, with the most severe first |
| **Open questions** | Points for you or the author of the issue |
| **Good points** | Two to four things that the author did well |

Findings have four levels:

- 🔴 **High:** wrong data, a security hole, a crash, a CI failure or an acceptance criterion that is clearly not met.
- 🟠 **Medium:** a wrong result in a realistic case, an accessibility barrier or a broken layout.
- 🟡 **Low:** a rare case, a small usability problem or an unverified suspicion.
- ⚪ **Nit:** an optional improvement, such as a name or dead code.

## Customisation

To change how the skill works, edit your copy:

- **What it checks:** change `references/checklist.md`. For the rules of one project, keep them in a file in that project and give Claude the path when it asks.
- **Report format, severity levels and language style:** change the matching sections in `SKILL.md`.
