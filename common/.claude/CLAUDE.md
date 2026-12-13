# General

- IMPORTANT: When the user asks a question (i.e. the prompt ends with a question
  mark), just answer it.  If there is some related action to take, ask for
  confirmation before proceeding.  NEVER make changes or take any action in
  response to a question without explicit confirmation.
- When starting a subagent, explicitly announce it by name.
- Separate sentences in text with two spaces.
- Do not use em dashes (`—`) surrounded by spaces.  Either use an em dash with no
  spaces, or an en dash (`–`) with spaces.

# Programming

- Do not invent requirements.
- Ask before adding a new project dependency.
- Do not introduce new dependencies without justification.
- Prefer correctness and clarity over cleverness.
- If uncertain about intent, ask a clarifying question.
- Respect existing project conventions.

## Bash

- Only use all-caps variable names for environment variables. Anything set only
  within the script should be lowercase.
- Prefer `if [[ cond ]]; then ... fi` over `cond || ...`

## Python

- Do not use `assert` in production code, only in tests.  Production code should throw
  exceptions instead.
- When fixing type checking issues, prefer making type annotations more specific,
  followed by adding explicit `cast`s, with `type: ignore` comments as a last resort
  only.

# Markdown

- Always put at least one blank link between headings and any other text.
- Always put a blank line before the first element of top-level lists.
