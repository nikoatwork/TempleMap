# .templemap

Upstream template kernel and migration guidance.

This folder is intended to be mostly upstream-owned. Project-specific operating rules belong in `system/`.

When the template evolves, updates should arrive here as migration runbooks rather than overwriting project files directly.

## Update model

```txt
upstream template changes -> .templemap/upgrades/* -> agent-applied local diff -> human review -> local commit
```

Principle: upstream suggests structure; the project owns final state.
