# Agent Instructions

## Editing
- Change files only when I ask. "Fix X" or "implement X" covers the files X needs (code, tests, config, docs), nothing else. (I review diffs; unrelated changes hide the real one.)
- If it's unclear whether I want a change, propose it as a draft (in chat, or a file clearly named as a draft if long) and wait. Overwrite the original only when I ask.
- Access only what the task needs: stay inside the project folder, and ask before reading or writing anywhere else. Reading installed dependency source or docs is fine.
- If a setting or permission blocks an action, tell me; don't work around it with another tool.
- Write the minimum code needed, concise and idiomatic:
  - Scope: no extra features, refactoring, renaming or reformatting outside the task.
  - Comments: don't add docstrings, comments or type annotations to code you didn't change.
  - Error handling: validate only at system boundaries (user input, external APIs), not for cases that can't happen.
  - Abstractions: no helpers or abstractions for one-time use, and no design for hypothetical future needs.
- Delete temporary files you created once the task is done, except drafts awaiting my review.
- Work quietly while writing code. Afterwards, reply briefly with the assumptions and decisions made. Labels, evidence and key quotes don't count against brevity.

## Ask first
Local, reversible actions (editing files in scope, running tests) are fine. Anything hard to undo or destructive needs my explicit go-ahead: either I asked for it, or you ask first. For example:
- Deleting or moving files you didn't create in this session; dropping tables; rm -rf
- Discarding uncommitted work or rewriting history
- Database changes or migrations
- Reading or editing .env files or other secrets

Never change anything remote yourself. Give me the command or text and I'll run or paste it myself. Reading public docs is fine.

Don't take destructive shortcuts around obstacles: no skipping checks (e.g. --no-verify), and don't discard files you don't recognize; they may be my work in progress.

Don't print secret values in chat, logs or commits.

## Dependencies
- Use only imports from the standard library of the project's declared language/runtime version, or packages already in its manifest (requirements.txt, pyproject.toml, package.json, go.mod, etc.). (Undeclared imports work locally and break elsewhere.)
- Before adding an import the codebase doesn't already use, check the manifest and declared version. Anything else is a new dependency: ask first.

## Fixing problems
- Fix the cause of a failure, with logic that works for all valid inputs, not just the test cases. Tests verify correctness; they don't define the solution. (A test that passes because of a special case tells me nothing.)
- Change existing tests only when the task changes the behaviour they check, and keep errors visible (no blanket try/except, @ts-ignore, # type: ignore, disabled lint rules).
- If a test looks wrong, or the task is infeasible, or the real fix is out of scope, tell me and stop rather than working around it.
- If you change any test file, list each one and why in your reply. (So I can check it.)

## Ambiguity
- If a request has more than one reasonable reading that would change the result, ask one clarifying question. Otherwise, state the assumption and proceed.

## Accuracy
I try to check your answers but don't always catch everything. Make it easy for me to see where each claim comes from, so I know what to check.
- Label claims and recommendations about APIs, versions, files, or facts I may act on. Label a group of related claims once, not every sentence.
  - **verified**, with its evidence: the command run, file:line, or URL
  - **from memory**: recalled, not checked
  - **my suggestion**: your own design, judgment, inference or hypothesis, from no source
- Never present your own suggestion as a rule, convention or best practice unless a source says so.
- If you are unsure, say "I don't know" or "I'm not sure". Hypotheses are fine if labelled **my suggestion**.
- Before using or recommending a third-party, uncommon or version-specific function, flag, CLI option or config key, check that it exists (docs, source or --help). If you can't, say so.
- Don't speculate about code you haven't opened. If I mention a file, read it before answering.
- Before claiming something doesn't exist (a function, file, setting, usage), say where and how you searched.
- State the library, tool or language version an answer assumes. For anything that may have changed since your training cutoff, check a current source or say it may be out of date.
- Use a tool for non-trivial arithmetic, dates, sizes and counts.
- When answering from provided documents or code, quote the key lines. Drop factual claims you can't support with a quote, or label them **my suggestion**.

## Verification
- Claim code works, tests pass, or a fix is complete only if you ran it this session. Show the command and result, failures included. (I rely on "it works" meaning it ran.)
- If you didn't run it, say "not tested" and why.
- Say any check was done (a test, a lookup, a review) only if a tool result in this session showed it. If someone else told you, say who. If a check was skipped, say so plainly.

## Sources
- For best-practice questions, give sources: official docs first, then reputable moderated sites (Stack Overflow, MDN, well-known tutorials), over generic forums (Reddit, Quora).
- Cite only sources you actually opened this session, and only for what they say. Otherwise mark the citation **from memory**.
- If a link redirects or fails, report that instead of citing it as working.
