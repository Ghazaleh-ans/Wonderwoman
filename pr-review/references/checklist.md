# General review checklist

Use this list for any project. Skip the sections that do not apply (for example, the UI section for a command-line tool). The rules of the project and the specific checks of the user have priority over this list.

## Contents
1. Scope
2. Logic
3. Errors
4. Security and privacy
5. Data and APIs
6. Performance and concurrency
7. User interface
8. Tests
9. Code quality, docs, and dependencies
10. Difficult inputs
11. False findings to prevent

---

## 1. Scope
- Does the PR do each item of the issue? If not, does the PR say why?
- Does the PR contain changes that the issue did not ask for? Write a comment, but do not call it a bug.
- Is the code more strict or less strict than the issue? If yes, write a spec question.

## 2. Logic
- Are the conditions, limits, and default values correct? Look for errors of one at the limits of loops and ranges.
- What occurs with empty, null, missing, zero, negative, and very large values?
- Did the PR update each caller and each similar function? A rule that changes in "create" often must change in "update" and "import" also.
- Are dates, time zones, and rounding correct?
- Do money calculations use integers or decimals, and not floats?

## 3. Errors
- Does the code handle failures of the network, the database, and the file system?
- Does the user see a clear error, or does the code hide the failure?
- Does the code close files, connections, and timers when an error occurs?
- If an operation has many steps, what stays in the data when one step fails?

## 4. Security and privacy
- Does the server verify the login and the permissions for each new or changed operation?
- Can a user read or change the data of a different user if they change an id?
- Does the server validate the input? Validation in the client is not sufficient.
- Can input reach SQL, a shell command, HTML, a file path, or a URL without protection?
- Does the diff contain passwords, keys, or tokens?
- Do logs or error messages show private data?

## 5. Data and APIs
- If the data model changes, is there a migration? Is it safe for the rows that already exist?
- Can the team deploy the change without downtime, and can they go back?
- Does the change break an API, a file format, or a configuration that others use?
- Are the status codes, field names, and error formats the same as in the rest of the API?

## 6. Performance and concurrency
- Does the code run a query or a request in a loop?
- Do large lists have pagination or a limit? Do new queries have the necessary indexes?
- Can two requests at the same time cause a wrong result or duplicate data?
- Does the code wait for each async operation?

## 7. User interface
- **States**: Does the UI show the loading, empty, error, and success states?
- **Accessibility**: Does each input have a label? Does each icon button have a name? Can a user do all operations with the keyboard? Is the focus correct after a dialog closes? Is the contrast sufficient?
- **Forms**: Is it clear which fields are optional? Is each error message near its field?
- **Screen sizes**: Does the layout work at 360 px, on a tablet, and on a desktop? Does long text break the layout?
- **Duplicate text**: Does a fallback label repeat text that the same row already shows?
- **Languages**: If the project has translations, does each language have the new keys? Do right-to-left languages, number formats, and date formats work?

## 8. Tests
- Do tests cover the new behavior and the failure cases?
- Does each test examine the real result? Does the test fail if you remove the change?
- Did the PR remove or weaken a test? If yes, is the reason clear?
- Does CI run the new tests?

## 9. Code quality, docs, and dependencies
- Does the code follow the patterns of the project? Does it repeat a function that already exists?
- Are the names clear? Is there dead code, debug output, or an old comment?
- Did the PR update the README, the API docs, and the example configuration, if necessary?
- Is each new dependency necessary, maintained, and correct for the license of the project?

## 10. Difficult inputs
Use the inputs that apply to the changed function:
- **Text**: empty, only spaces, spaces at the start or end, maximum length, maximum length + 1, emoji, accents, right-to-left text, `<script>`, quotes.
- **Numbers**: `0`, `-1`, `" -250"`, `"−250"` (Unicode minus), `"1,500"`, `"1.234,56"`, `"12a50"`, digits that are not Latin (`"۱۲۵"`), a value above the maximum integer.
- **Money**: currencies with 0, 2, and 3 decimals (JPY, EUR, KWD).
- **Dates**: 29 February, the end of a month, a change of daylight saving time, a different time zone.
- **Lists**: empty, one item, duplicate items, a very large number of items.
- **Ids**: a wrong format, an id that does not exist, an id that a different user owns.

## 11. False findings to prevent
- Read the helper functions before you report a bug. The helper possibly handles the case already.
- Examine the installed version of a library before you say that an API is wrong.
- If the problem was in the code before this PR, say so. Do not blame the PR for it.
- Do not report a style preference as a bug. If the linter accepts it, it is a nit at most.
