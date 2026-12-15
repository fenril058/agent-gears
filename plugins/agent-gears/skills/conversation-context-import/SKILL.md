---
name: conversation-context-import
description: >-
  Import the conversation context. Load past conversation contexts saved in the
  `.dev/contexts/` directory and use them to continue development or review. Use when the
  user says "load the context", "import the conversation context", or "read the context
  from .dev".
---

# Conversation context import procedure

Load past conversation contexts saved in `.dev/contexts/`.

## Naming convention

The conventional filename for a branch's context is `.dev/contexts/{sanitized branch name}.md`.
Take the branch name from `git branch --show-current`; the sanitized form replaces each of these characters with `-`:

```
/ \ : * ? " < > |
```

Example: `dependabot/npm_and_yarn/feed-5.2.0` → `dependabot-npm_and_yarn-feed-5.2.0`

Sanitization can map different branch names to the same filename; `conversation-context-export` then saves under a distinct filename, and the user may also choose one.
A file records a branch when its `Branch` metadata and its first heading `# {branch name} 対話コンテキスト` both name that branch.
A matching filename alone does not establish which branch a file records.

## What to load

Honor the user's requested files, branches, or scope before applying defaults, including requests to load all contexts or use a past branch.
Do not ask again for permission already given.
Load an explicitly specified file as requested even if it records another branch or no identifiable branch, and report what it records.
For a specified branch, select its record the same way as for the current branch below.
If a specified file or branch's context is missing, report that rather than silently substituting another context.

For a general request to load context, list `.dev/contexts/*.md` and select as follows:

- If the conventional file for the current branch records the current branch, load only that file without asking, even if other files exist.
- Otherwise, look for other files that record the current branch, such as one saved under a distinct filename after a collision.
  Load it if there is exactly one; if there are several, present them and ask which to load.
- Do not treat a file that records another branch or no identifiable branch as the current branch's record, whatever its filename.
  Present a file with no identifiable branch only as a candidate, and read its contents only if the user selects it, even when it is the only candidate.
- If no file records the current branch, use the request, filenames, and recorded branches to identify relevant context.
  If the target is unclear, present the candidates and ask only what is needed to identify it before reading their contents.
  Do not load all other branches' files by default.
- If no context files exist, report that none were found and stop; do not invent context.

Reading only a file's first heading and metadata to identify its branch does not count as reading its contents.
Report which files you loaded, and any conventional-name file you skipped because it records another branch or no identifiable branch.

## Related skills

- **conversation-context-export**: write the current conversation context to
  `.dev/contexts/`. Used to save context at a development milestone.
