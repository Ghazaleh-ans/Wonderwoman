---
name: pr-review
description: Review a pull request in any project against its description and linked issue, and write a report in ASD-STE100 Simplified Technical English. The report has a severity-ordered findings table with a paste-ready friendly PR comment, a short fix and reproduction steps for each problem. Use this whenever the user asks to review, check, look over, QA or approve a PR, a branch or a teammate's change, even if they only paste a PR link or say "can you check this branch before I approve", and whenever they want review comments to post on a PR. Not for writing PR descriptions or commit messages.
---

# PR review

Review the PR as a careful senior developer. The user copies your comments to the PR under their own name. A wrong or rude comment damages the trust of their team. Thus each finding must be true, have an exact location, be easy to reproduce, and sound friendly.

The result is one Markdown file that contains a findings table. Read `references/checklist.md` before step 5.

## Ground rules

- **Do not change the project.** Do not edit, commit, push, or post to the PR. The report is the only file that you can add to the repo. Put temporary scripts in the scratchpad directory.
- **Ask, do not guess.** If you cannot ask (a non-interactive run), continue and write the question in *Open questions*.
- **Keep three types of findings apart:**
  - Bug: the code is against the issue, the project rules, or its own logic.
  - Spec question: the code obeys the issue, but the issue itself has a risk. Do not call it a bug.
  - Suspicion: you did not verify it. Mark it `needs check` and tell the user what to try.
- **Verify before you report.** If a finding depends on runtime behavior, run the tests, run a small script, or read the full code path. If you cannot verify it, say so in the row.

## Workflow

### 1. Ask for specific checks

Ask this question before you start the review:

> Is there anything specific that I must check in this PR? If yes, write it here, or give me the path of a file that contains it. If no, say "no".

- If the request already answers the question, do not ask it again.
- If the PR is also unknown, ask for the PR in the same message.
- If the user writes the checks, use them as a list.
- If the user gives a file, read the full file. If you cannot find the file, tell the user and ask for the correct path.
- If the user says "no", use only the general checklist and the project rules.

Specific checks have priority over the general checklist. Give a result for each one in the report, also when you find no problem.

### 2. Get the PR and the issue

- Run `gh pr view <n|url> --json number,title,body,headRefName,baseRefName,commits,files`.
- Find the linked issue in the PR body ("Closes #n", "Fixes #n"). Run `gh issue view <n>`.
- If `gh` does not work and the repo is public, use `curl -s https://api.github.com/repos/<owner>/<repo>/pulls/<n>` and `.../issues/<n>`.
- If the project is not on GitHub, use the tool of that host (for example, `glab`).
- If you cannot read the PR or the issue, ask the user to paste the text.
- If the user gave no PR, look for the PR of the current branch. If there is none, ask for it.
- If the PR has no issue, use the PR description as the spec. Say this in the report.
- Write the acceptance criteria as a list. You give each one a status in the report.

### 3. Get the exact diff

- Run `git status` first. If the PR is not checked out, ask before you change the branch. The user can have uncommitted work.
- Compare with the remote base branch of the PR (`baseRefName`), not with a local branch. A local branch can be old, or can already contain the commits.

  ```bash
  git fetch origin && git diff origin/<base>...HEAD
  ```
- Make sure that `HEAD` is the last commit of the PR. If it is not, tell the user.
- Skip generated files and lockfiles, unless something looks wrong. Always read generated database migrations.

### 4. Read the code around the diff

A diff hides most bugs. For each changed function, component, or type:

- Read the full part of the file that contains it.
- Search the repo for each caller and each use. Callers that the PR did not update are a very common bug.
- If a field changes (for example, it can now be null), examine each place that reads or writes it.
- If the UI changes, read the full markup of the changed part at each screen size.

### 5. Compare with the issue, the project rules, and the checklists

- Read the rules of the project: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `README.md`, and the lint configuration.
- Do the specific checks from step 1.
- Do the checks in `references/checklist.md` that apply to this project.

If two rules do not agree, use this order: the specific checks of the user, the project rules, the general checklist.

### 6. Run the CI checks and try difficult inputs

- Find the commands that CI runs. Look in `.github/workflows/`, `.gitlab-ci.yml`, `package.json`, `Makefile`, `pyproject.toml`, or the equivalent files.
- Run the type check, lint, format check, tests, and build that the project has. Use check commands that do not change files.
- Do not run commands that deploy, publish, or change a shared database.
- Report the real result, with the number of tests or the error text. If a command cannot run, say why.
- If the PR adds a function that parses, filters, formats, or validates, write a small script in the scratchpad. Call the function with the difficult inputs from the checklist. Put the important results (`input` → `output`) in the report as evidence.
- If the change is visual and the app already runs, you can examine it in the browser. If the app does not run, ask before you start it. Mark behavior that you did not see as `needs check`.

### 7. Give each finding a severity

| Severity | Meaning |
|---|---|
| 🔴 High | Wrong data, data loss, a security hole, a crash, a CI failure, or an acceptance criterion that is clearly not met |
| 🟠 Medium | A wrong result with no error in a realistic case, an accessibility barrier, a broken layout, or a criterion that is only partly met |
| 🟡 Low | A rare case, a small usability problem, or a suspicion (`needs check`) |
| ⚪ Nit | Dead code, names, or text. The fix is optional |

A wrong result with no error is at least Medium when it changes important data, such as money, permissions, or health data.

### 8. Ask where to save, then write the report

- If the user already gave a path, use it. If not, always ask for the path before you write the file.
- Suggest `<repo root>/review-pr-<n>.md`. Get the root from `git rev-parse --show-toplevel`. If there is no PR number, use the branch name.
- If the file already exists, ask before you overwrite it.
- If the file is in the repo and `git check-ignore` does not find it, tell the user not to commit it. Do not edit `.gitignore`.
- After you save the file, show a short summary in chat: the number of findings for each severity, the open questions, and the path.

## Report format

```markdown
# Review: PR #<n> — <title>

**Issue:** #<n> <title> · **Branch:** <head> → <base> · **Commits:** <short shas>

## Checks run
- <command>: ✅ <result, for example 214 tests passed> or ❌ <error>
- Not run: <what and why>

## Specific checks
- <check from the user>: <OK, or see #n> — <one line of evidence>

## Acceptance criteria
- [x] <criterion> — <one line of evidence>
- [ ] <criterion> — not met, see #<n>

## Findings

| # | Severity | Where | Problem | Comment to post | Suggested fix | How to reproduce |
|---|---|---|---|---|---|---|

## Open questions
- <question for the user or the issue author, with the finding number>

## Good points
- <2 to 4 specific things that the author did well>
```

If the user gave no specific checks, remove that section.

Rules for the columns:

- **Where**: a Markdown link to the line, `[file.ts:42](path/from/repo/root#L42)`. Use `#L42-L51` for a range. Get the line number with `grep -n`. Do not estimate it from the diff.
- **Problem**: what is wrong and what it causes, in one or two sentences. Add evidence when you have it.
- **Comment to post**: the words of the user to a teammate. Use the first person and a friendly tone. Say what you saw and why it is important. If it is a matter of opinion, ask a question ("Could we…?"). Do not lecture and do not use emoji. The comment must be clear without the rest of the report.
- **Suggested fix**: one line of code or one sentence. If the fix is large, write "discuss" and the reason.
- **How to reproduce**: the exact steps, inputs, or commands, and the result that you see.

Sort the rows by severity, then by effect on the user. Give each row a number.

## ASD-STE100 writing rules

Write all the text in the report and in the chat summary with these rules. This includes the comments to post. Code names, file names, commands, error text, and quotes from the issue stay as they are.

- Use a maximum of 20 words in an instruction and 25 words in a description sentence.
- Write one instruction in each sentence. Use the imperative for instructions ("Open the page.").
- Put a condition first: "If the list is empty, the page crashes."
- Use the active voice. Use the simple present, simple past, or future tense.
- Do not use the "-ing" form of a verb, except in a technical name.
- Use articles ("the", "a") and do not omit them.
- Do not use phrasal verbs where a simple verb is possible ("start", not "set off").
- Use one word for one thing. Do not change between synonyms.
- Do not use noun clusters with more than three words.
- Use simple words: "show" (not "display"), "make sure" (not "ensure"), "use" (not "utilize" or "leverage"), "about" (not "approximately"), "before" (not "prior to"), "to" (not "in order to").

## Example row

| # | Severity | Where | Problem | Comment to post | Suggested fix | How to reproduce |
|---|---|---|---|---|---|---|
| 2 | 🟠 Medium | [validation.ts:87](src/lib/validation.ts#L87) | The code keeps the minus sign only at index 0. If the input starts with a space, `" -250"` becomes `250`, and the app saves a positive value. | "When I paste `-250` with a space in front, the minus sign disappears and the app saves 250. Could we trim the input first?" | `amount.trim()` before the filter | 1. Open the form. 2. Paste ` -250` in the amount field. 3. The field shows `250`. |
