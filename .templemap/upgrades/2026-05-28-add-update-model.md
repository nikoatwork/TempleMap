# Add template update model

Date: 2026-05-28
Status: recommended

## Applies when

A Templemap instance wants to receive future template improvements without overwriting project-specific files.

## Changes

- Add `.templemap/` as an upstream-owned kernel area.
- Add `.templemap/upgrades/` for migration runbooks.
- Add `system/how-to-update-template.md` explaining safe update flow.

## Agent instructions

1. Create `.templemap/README.md` if missing.
2. Create `.templemap/upgrades/README.md` if missing.
3. Add or merge `system/how-to-update-template.md`.
4. Preserve any existing local update policy.
5. Do not replace customized `system/` files wholesale.

## Verification

- [ ] `.templemap/README.md` exists
- [ ] `.templemap/upgrades/README.md` exists
- [ ] `system/how-to-update-template.md` exists
- [ ] Update model says upstream suggests structure and project owns final state
