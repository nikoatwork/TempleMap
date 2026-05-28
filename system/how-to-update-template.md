# How to update the template

Templemap instances should not blindly overwrite project files when the upstream template changes.

## Model

- `.templemap/` is the upstream template kernel and upgrade area.
- `system/` is project-specific and may be customized.
- Upstream changes should be applied through migration runbooks in `.templemap/upgrades/`.

## Procedure

1. Pull or copy upstream changes into `.templemap/`.
2. Read new upgrade runbooks in `.templemap/upgrades/`.
3. Decide which upgrades apply to this project.
4. Have an agent apply each upgrade as a normal local diff.
5. Preserve local wording and conventions where possible.
6. Review the diff manually.
7. Commit the accepted migration locally.

## Principle

Upstream suggests structure; the project owns final state.
