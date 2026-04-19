---
bundle:
  name: nano-foundation
  version: 2.0.0
  description: |
    nano-foundation — lean Amplifier base with lifeos and code-mode.
    Based on exp-lean-foundation (84% token reduction vs standard foundation).

includes:
  # Lean foundation — session config, core tools, UX hooks, delegation context
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main#subdirectory=experiments/exp-lean/behaviors/lean-foundation.yaml
  # lifeos-next adapter — vault hook, skills, core-awareness context
  - bundle: git+https://github.com/kenotron-ms/lifeos@main#subdirectory=behaviors/lifeos-next-adapter.yaml
  # code-mode — Python orchestration tool
  - bundle: git+https://github.com/kenotron-ms/amplifier-code-mode@main
---

@nano-foundation:context/system-base.md
