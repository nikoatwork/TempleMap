# Templemap

A file-based knowledge-work repo template.

The repo is the durable memory. Agents and humans work by updating canonical Markdown files, linking related notes, and keeping a compact history of what changed.

## Core loop

```txt
source/input -> work item -> routine -> module/artifact -> consolidation -> review/check -> history
```

## Main folders

- `system/` — operating rules and repo conventions
- `definitions/` — canonical shared concepts
- `work/` — current task instances and execution state
- `routines/` — reusable runbooks / entrypoints
- `modules/` — reusable capabilities / domain logic
- `artifacts/` — generated deliverables
- `sources/` — raw evidence and inputs
- `templates/` — expected file shapes
- `checks/` — validation rules
- `reviews/` — qualitative audits and critiques
- `history/` — concise changelog and decision log

Use wiki-style links like `[[definitions/example]]` for internal references.
