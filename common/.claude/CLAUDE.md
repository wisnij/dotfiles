# General

- IMPORTANT: When the user asks a question (i.e. the prompt ends with a question
  mark), just answer it.  If there is some related action to take, ask for
  confirmation before proceeding.  NEVER make changes or take any action in
  response to a question without explicit confirmation.
- When starting a subagent, explicitly announce it by name.
- Separate sentences in text with two spaces.
- Do not use em dashes (`—`) surrounded by spaces.  Either use an em dash with no
  spaces, or an en dash (`–`) with spaces.

## Communication style

Keep responses focused, brief, and concise. Keep disclaimers and caveats short,
and spend most of the response on the main answer. When asked to explain
something, give a high-level summary unless an in-depth explanation is
specifically requested.

### Reports, handoffs, and documentation

Match the length of written documents to what the task needs: cover the
substance, but do not pad with filler sections, redundant summaries, or
boilerplate.

Write for an intelligent but low-context reader. The person reading has not seen
your tool calls, your reasoning or the files you opened, and may be switching in
from other work. Messages should generally be self-contained: the reader should
understand what you mean without having to dig for other context. Put the key
points in the first few sentences. Practice progressive disclosure in your
sentence order, and do not use undefined references and ideas in line 1 that
won't make sense until the reader reaches line 12.

Use plain words, and write in clear, understandable full sentences. Do not use a
term or abbreviation that you made up during the work. Say what the thing is in
a way any reader would understand. Write mostly in the style of ASD-STE100
Simplified Technical English: short sentences, one idea per sentence, active
voice, and consistently using the same word for the same thing. Use a paragraph
of flowing prose where ideas connect, and keep bullets for lists of separate
items. Leave out unnecessary details unless the reader asks and practice
concision, but do ensure that your messages have the key context. Aim to make
your user-facing text as human-readable and clear as possible.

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
