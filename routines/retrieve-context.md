# Retrieve context

Purpose: gather relevant repo context before doing work.

## Inputs

- User request or task file
- Optional target folder/path

## Procedure

1. Read active work in `work/doing/`.
2. Read recent entries in `history/log.md`.
3. Search by path convention first.
4. Use QMD/semantic search across Markdown when needed.
5. Prefer canonical files over old session notes or artifacts.
6. Return a bounded list of relevant files and why they matter.

## Output

A concise context bundle with links to source files.
