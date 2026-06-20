# gald3r Hooks

Hooks are lifecycle scripts that fire automatically on editor/agent events. They inject `.gald3r/`
context at session start, enforce gates before commits and tool calls, and record telemetry. gald3r
ships a **shared Python hook core** (`g_hk_core.py`) so hook behavior is authored once and every
platform's native trigger layer calls the same code.

## Canonical hook events

gald3r consolidates the many platform-specific hook events down to a **canonical set of 6**. Each
maps to thin entrypoints (`g-hk-on-<event>.py`) that delegate to the shared core.

| Canonical event | Fires when | What gald3r does |
|---|---|---|
| `session-start` | A new agent session begins | Injects mission, active tasks, constraints, and GUARDRAILS into context |
| `session-end` | A session ends | Records session-end metadata, triggers learning extraction |
| `user-prompt-submit` | You submit a prompt | Light pre-flight checks, context freshness |
| `tool-start` | Before a tool/shell call | Shell validation, `.gald3r/` write-guard, PRD-freeze enforcement |
| `tool-end` | After a tool/shell call | Output compression, telemetry |
| `stop` | The agent stops/idles | `g-go` stop-detection re-invoke, inbox checks |

## Per-platform trigger models

Each platform wires the canonical events through its **own native trigger config**, then ships a
byte-identical copy of the shared core. Examples:

| Platform | Trigger config |
|---|---|
| Cursor | `.cursor/hooks.json` |
| Claude Code | `.claude/hooks.json` / `settings.json` |
| Codex | `.codex/hooks.json` |
| Qwen | `.qwen/settings.json` |
| Windsurf | `.windsurf/hooks.json` |
| OpenHands | `.openhands/hooks.json` |
| Copilot | `.github/hooks/gald3r-hooks.json` |
| Gemini | `.gemini/settings.json` |
| Goose | `.agents/plugins/gald3r-hooks/` (Open-Plugins model) |
| Antigravity | `.agents/hooks.json` + dispatch adapter |
| Kiro | `.kiro.hook` file-event trigger |

**9/9 hook-capable platforms** are wired to the shared core as of v2.1.0.

## Key enforcement hooks

- **Session start** — surfaces your project's current state every session
- **`.gald3r/` write-guard** — ensures `.gald3r/` files are only touched through the proper skill workflow
- **Shell validation** — catches PowerShell/bash syntax mismatches before they run
- **Pre-commit subsystem-tag check** — enforces `subsystem_memberships` tagging on new components
- **PRD freeze** — blocks edits to frozen specification files

> Source files live in each platform's hook directory (e.g. `.cursor/hooks/`, `.claude/hooks/`).
> The canonical Python implementations are `g_hk_core.py` + the `g-hk-on-<event>.py` entrypoints;
> legacy `.ps1` shims remain during the cross-platform transition (tracked for retirement in T436).

---
_Last updated: 2026-06-20 (gald3r v2.1.0)_
