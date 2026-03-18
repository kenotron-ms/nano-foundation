---
bundle:
  name: nano-foundation
  version: 1.0.0
  description: |
    Minimal foundation bundle — core tools, hooks, and context sinks. No named agents.

    The root session is a pure orchestrator: hold context, delegate work.
    All real work happens in child sessions via delegate(agent="self").
    Anthropic carries the reasoning load.

    Lighter than foundation. No agents. No language-specific tooling.
    No methodology frameworks. Just the primitives.

includes:
  # Session lifecycle — session naming + JSONL event logging
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main#subdirectory=behaviors/sessions.yaml
  # Environment hook — injects cwd / git status / datetime each turn
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main#subdirectory=behaviors/status-context.yaml
  # PII scrubbing — redacts secrets from logs
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main#subdirectory=behaviors/redaction.yaml
  # Todo — tool-todo + reminder hook + visual display
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main#subdirectory=behaviors/todo-reminder.yaml
  # Streaming UI — thinking stream + tool call preview + token counts
  - bundle: git+https://github.com/microsoft/amplifier-foundation@main#subdirectory=behaviors/streaming-ui.yaml
  # apply_patch — V4A diff-based file editing (better than write_file for edits)
  - bundle: git+https://github.com/microsoft/amplifier-bundle-filesystem@main#subdirectory=behaviors/apply-patch.yaml

session:
  raw: true
  orchestrator:
    module: loop-streaming
    source: git+https://github.com/microsoft/amplifier-module-loop-streaming@main
    config:
      extended_thinking: true
  context:
    module: context-simple
    source: git+https://github.com/microsoft/amplifier-module-context-simple@main
    config:
      max_tokens: 300000
      compact_threshold: 0.75
      auto_compact: true

tools:
  - module: tool-filesystem
    source: git+https://github.com/microsoft/amplifier-module-tool-filesystem@main
  - module: tool-bash
    source: git+https://github.com/microsoft/amplifier-module-tool-bash@main
  - module: tool-web
    source: git+https://github.com/microsoft/amplifier-module-tool-web@main
  - module: tool-search
    source: git+https://github.com/microsoft/amplifier-module-tool-search@main
  - module: tool-skills
    source: git+https://github.com/microsoft/amplifier-module-tool-skills@main
  - module: tool-delegate
    source: git+https://github.com/microsoft/amplifier-foundation@main#subdirectory=modules/tool-delegate
    config:
      features:
        self_delegation:
          enabled: true
        session_resume:
          enabled: true
        context_inheritance:
          enabled: true
          max_turns: 10
        provider_selection:
          enabled: true
      settings:
        exclude_tools: [tool-delegate]
---

@nano-foundation:context/nano-system.md
