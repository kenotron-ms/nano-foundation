# Nano Foundation — Design Plan

**Session:** 2026-03-17  
**Status:** In progress — design phase complete, implementation not started

---

## Goal

A minimized foundation bundle that strips foundation down to essentials. No named agents. Anthropic hard-carries the reasoning. Everything reduces to a well-written context file + core tools + core hooks.

---

## What We're Keeping (Decided — No Debate)

### Tools (7)
- `tool-filesystem` — read/write/edit/glob/grep
- `tool-bash` — shell execution
- `tool-web` — web_fetch
- `tool-search` — web_search
- `tool-delegate` — spawn sub-sessions (`delegate(agent="self")`)
- `tool-todo` — task tracking
- `tool-apply-patch` — V4A diff-based file editing

### Hooks (6)
- `hooks-logging` — JSONL event log per session
- `hooks-session-naming` — auto session name after turn 2
- `hooks-status-context` — injects cwd/git/datetime each turn
- `hooks-todo-reminder` — keeps todo state visible
- `hooks-todo-display` — visual todo rendering
- `hooks-streaming-ui` — thinking stream + tool preview

### Behaviors (foundation-owned)
- `behaviors/agents` — delegate tool + delegation context
- `behaviors/sessions` — session logging + auto-naming
- `behaviors/logging` — (sub-behavior of sessions)
- `behaviors/status-context` — env hook
- `behaviors/todo-reminder` — todo hook + display
- `behaviors/streaming-ui` — streaming hook
- `behaviors/foundation-expert` — foundation-expert agent (keep — it carries heavy docs as context sink)
- `apply-patch` (filesystem bundle) — apply_patch tool

### Dropped External Behaviors (all of them)
- `design-intelligence` — 7 design agents, not general purpose
- `superpowers` — 5 agents + 6 modes, 2024 methodology overhead
- `browser-tester` — specialized, not core
- `shadow` — specialized testing infra
- `python-dev` — language-specific
- `recipes` — heavy external dep, not core
- `routing-matrix` — TBD (see open questions)
- `amplifier-expert` / `core-expert` — opt-in for ecosystem work
- `skills` — TBD (see open questions)
- `mcp` — opt-in
- `hook-shell` — opt-in

---

## Agents — Dropping All Named Agents

This is the core design decision. Every foundation agent was examined and found to be one of:
1. **Pure context sink** → replaced by `delegate(agent="self")`
2. **Methodology enforcer** → replaced by 2-3 lines in the system context
3. **2024 workaround** for weaker models → frontier Anthropic handles natively

### Decision Table

| Agent | Category | Verdict | Replaced by |
|-------|----------|---------|-------------|
| `explorer` | Context sink | Drop | `delegate(agent="self", context_depth="none")` |
| `file-ops` | Context sink | Drop | `delegate(agent="self")` |
| `web-research` | Context sink | Drop | `delegate(agent="self")` |
| `zen-architect` | 2024 workaround + methodology | Drop | Root instruction + human checkpoint |
| `git-ops` | Methodology (safety rules) + context sink | Drop | 3-line note in context |
| `bug-hunter` | Methodology (diagnose-only) + context sink | Drop | 2-line note in context |
| `modular-builder` | Methodology (STOP gate) + context sink | Drop | 2-line note in context |
| `security-guardian` | Specialized | Drop | Opt-in if needed |
| `test-coverage` | Methodology | Drop | Opt-in if needed |
| `integration-specialist` | Methodology | Drop | Opt-in if needed |
| `post-task-cleanup` | Context sink | Drop | `delegate(agent="self")` |

### Key Reasoning Per Agent

**explorer / file-ops / web-research / post-task-cleanup**  
Pure context sinks. No special tools, no special model, no special knowledge. The value is entirely "do this in a child context window." `delegate(agent="self", context_depth="none")` does identical work with zero bundle overhead.

**zen-architect**  
Designed in 2024 when models didn't plan naturally. Claude Code's own approach is Plan Mode (a mode switch, not a separate agent). Anthropic explicitly advises against unnecessary multi-agent complexity. The philosophy docs it loads (~1500 tokens per invocation) are valuable but can be referenced on demand. Modern frontier models (Opus 4+) plan architecturally well when given clear instructions. The "spec-gate" discipline belongs in root instructions, not a named agent.

**git-ops**  
`model_role: fast` (Haiku). Tools: just bash + filesystem. The co-author footer is already in `common-agent-base.md`. Safety rules are 5 bullet points. `gh` CLI patterns are in Claude's training data. Replace with 3 lines in the nano context + `delegate(agent="self", model_role="fast")` at the call site.

**bug-hunter**  
Important design insight from this session: bug-hunter should be **diagnose-only**, not fix. Root cause, reproduce, identify — then hand off. The model (or a build step) fixes. The 4-phase methodology is good but condensable to 2 lines. Has `tool-lsp` which is Python-specific — doesn't belong in a general nano bundle. Also accumulated project-specific container timing data (60-90s setup, 13-25 min specs) — classic agent drift from a specific codebase.

**modular-builder**  
630 lines. Genuine value: the STOP gate ("if spec unclear → ask, don't guess"). That's ~15 lines. The other 615 are Python-specific module boilerplate (Pydantic models, pytest structure, docstring templates). Entirely depends on zen-architect for its trigger — without zen-architect in the pipeline, it's an agent waiting for a spec that nobody produces. Replace with: "Don't start implementing when requirements are unclear. Ask first."

---

## Core Architecture: Root is Orchestrator Only

The root session in nano-foundation does exactly two things:

1. **Holds context** — the conversation, the plan, what's been decided, what's in flight
2. **Delegates** — dispatches child sessions for all real work, synthesizes their results

The root session **never**:
- Reads files directly
- Runs bash commands
- Does multi-step searches
- Writes code
- Executes git operations

If the root session is doing any of those things, it's the wrong session doing the work.

Every agent we dropped is replaced by `delegate(agent="self")` with the right parameters. The context sink IS the pattern. Named agents were just pre-named delegation targets — we don't need the names, we need the behavior.

---

## Context Sink Replacement Patterns

These are the explicit `delegate()` calls that replace each dropped agent. The nano system context will teach the root session to use these patterns.

### Exploration (replaces `explorer`)
Token-expensive work: surveying codebases, reading many files, mapping structure.
```python
delegate(
    agent="self",
    context_depth="none",    # clean slate — no parent context bleed
    model_role="fast",
    instruction="""
    Survey [path/topic]. Read all relevant files.
    Return a structured summary: what exists, how it's organized,
    key patterns, anything surprising.
    Do not fix or change anything.
    """
)
```

### File Operations (replaces `file-ops`)
Targeted read/write/edit on known files without burning root context.
```python
delegate(
    agent="self",
    context_depth="none",
    model_role="fast",
    instruction="""
    File task: [read/write/edit/glob/grep]
    Target: [specific files or pattern]
    Operation: [exactly what to do]
    Return: [what to report back]
    """
)
```

### Research (replaces `web-research`)
Web fetches and searches — responses are large, root context absorbs none of it.
```python
delegate(
    agent="self",
    context_depth="none",
    model_role="research",
    instruction="""
    Research [topic]. Search for [queries]. Fetch [URLs if known].
    Synthesize findings. Return a concise summary with key facts,
    sources, and anything directly actionable.
    """
)
```

### Architecture / Planning (replaces `zen-architect`)
Deep reasoning on design questions. Human checkpoint before implementation starts.
```python
delegate(
    agent="self",
    context_depth="recent",  # needs conversation context for the problem
    model_role="reasoning",  # Opus — this is where you want the heavy model
    instruction="""
    Design task: [problem statement].
    Think through 2-3 approaches with tradeoffs.
    Recommend one with clear justification.
    Produce a written plan: file paths, interfaces, success criteria.
    Do NOT write any implementation code.
    Stop when the plan is complete — human will review before building.
    """
)
```

### Git Operations (replaces `git-ops`)
Cheap model, clean context, verbose git output stays out of root.
```python
delegate(
    agent="self",
    context_depth="none",
    model_role="fast",       # Haiku — git commands don't need Opus
    instruction="""
    Git task: [commit/PR/status/branch operation].
    Safety rules: check status first, never force push, never --no-verify
    without explicit instruction.
    Commit format: <type>: <description>

    🤖 Generated with Amplifier

    Co-Authored-By: Amplifier <240397093+microsoft-amplifier@users.noreply.github.com>

    Return: operation performed, commit hash or PR URL, current branch/status.
    """
)
```

### Diagnosis / Debugging (replaces `bug-hunter`)
Read-only investigation. **Never fixes.** Returns root cause for the root session to act on.
```python
delegate(
    agent="self",
    context_depth="recent",  # needs error context from conversation
    model_role="coding",
    instruction="""
    Diagnose only — do NOT fix anything.
    Problem: [error/failure description].
    
    1. Reproduce: confirm the issue exists and under what conditions
    2. Narrow down: trace to exact file and line
    3. Root cause: explain why it happens, not just where
    4. Confirm: show evidence (stack trace, log line, failing assertion)
    
    Return: root cause, exact location, reproduction steps, evidence.
    Do not write any fix. Do not modify any files.
    """
)
```

### Implementation (replaces `modular-builder`)
Builds from a known spec. Stops immediately if anything is unclear.
```python
delegate(
    agent="self",
    context_depth="recent",  # needs the plan/spec from conversation
    model_role="coding",
    instruction="""
    Implement: [spec or reference to plan].
    
    Before writing any code, verify you have:
    - File paths (exact locations to create/modify)
    - Interfaces (function signatures, types)
    - Success criteria (how to know it's done)
    
    If anything is missing or ambiguous — STOP and ask.
    Do not guess. Do not research alternatives.
    
    Implement minimally. Match the spec exactly.
    Run tests. Report what was built and test results.
    """
)
```

### Cleanup (replaces `post-task-cleanup`)
After a task completes — reviews what changed, removes cruft.
```python
delegate(
    agent="self",
    context_depth="none",
    model_role="fast",
    instruction="""
    Review recent changes (git diff or [specific files]).
    Remove: temp files, debug logging, dead code, unnecessary comments.
    Flag: anything that looks over-engineered or inconsistent.
    Do NOT refactor or improve — only remove obvious cruft.
    Return: what was removed and any flags for the human.
    """
)
```

---

## Parallel Dispatch

The root session can fire multiple context sinks simultaneously for independent tasks:

```python
# Independent — dispatch together, synthesize results
explore_result = delegate(agent="self", context_depth="none", model_role="fast",
    instruction="Survey src/auth/ structure and summarize")

research_result = delegate(agent="self", context_depth="none", model_role="research",
    instruction="Research OAuth2 PKCE best practices")

# Then synthesize both results in root before designing
```

Root session stays lean. Each sink absorbs its own token cost. Root gets two ~500-token summaries instead of 40k tokens of raw content.

---

## What the Nano Context File Will Look Like

**Not started yet — next session task.**

Will contain:
- Identity ("You are Amplifier")
- Task management (todo tool usage)
- Delegation pattern (when to use `delegate(agent="self")`)
- Planning discipline (think before implementing, human checkpoint)
- Git discipline (check status, never force push, co-author footer)
- Debugging discipline (diagnose first, fix second, root cause not symptoms)
- Implementation discipline (ask when spec is unclear, don't guess)
- Model role hints (reasoning for architecture, fast for git/file ops)

Target: **~100 lines**. Not the 500+ lines of `common-system-base.md` + `common-agent-base.md` + all the delegation context files that foundation loads.

---

## Open Questions (Unresolved)

1. **Routing matrix** — Include or drop?
   - Without it: `model_role` in `delegate()` calls still works for routing
   - Without it: no automatic model role for spawned sub-sessions
   - Lean: probably drop for nano, document `model_role` as call-site param

2. **Skills tool** — Include or drop?
   - `tool-skills` + `systematic-debugging` skill was identified as the right way to deliver bug-hunting methodology on demand
   - Zero cost when not invoked
   - Lean: keep `tool-skills` + curate a tiny nano skills set

3. **foundation-expert agent** — Keep?
   - Carries heavy bundle docs as a context sink
   - Useful when users need to build bundles on top of nano
   - Lean: keep — it's already a context sink that only loads when delegated to

4. **Session model** — Orchestrator choice
   - Full foundation uses `loop-streaming` + `context-simple` (300k, 80% compact)
   - Nano likely wants same defaults but possibly tighter compaction threshold
   - Unresolved

---

## Next Steps (When We Resume)

1. Draft the nano context file (~100 lines)
2. Resolve open questions above
3. Sketch the `bundle.md` frontmatter for nano-foundation
4. Decide on namespace / name for the bundle
5. Identify which foundation `context/shared/` files to keep vs. rewrite

---

## Reference: What Full Foundation Contains

For comparison when making decisions:

- 19 active behaviors (+ 4 opt-in)
- 36 agents total
- 14 tools
- 9 hooks
- ~11 context files in root session
- ~13 context files lazy/agent-only
- 5 local modules
- 4 recipes

Nano target: 0 agents, ~7 tools, 6 hooks, 7-8 behaviors, 1 context file.
