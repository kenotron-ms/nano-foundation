# nano-foundation

Minimal Amplifier foundation — core tools, orchestration primitives, no agents.

The root session is a pure orchestrator: hold context, delegate work. All real work happens in child sessions via `delegate(agent="self")`. Lighter than the default foundation — no named agents, no language-specific tooling, no methodology frameworks.

---

## Usage

### Option 1 — Use as your default bundle

Set nano-foundation as your active Amplifier bundle:

```bash
amplifier bundle add git+https://github.com/kenotron-ms/nano-foundation@main
```

Every session will now load nano-foundation automatically.

### Option 2 — Compose into your own bundle

Include nano-foundation as a base in your own `bundle.md`:

```yaml
---
bundle:
  name: my-foundation
  version: 1.0.0

includes:
  - bundle: git+https://github.com/kenotron-ms/nano-foundation@main
  # add your own includes here

tools:
  # add your own tools here
---

Your custom system instructions here.
```

This gives you everything in nano-foundation plus whatever you layer on top.
