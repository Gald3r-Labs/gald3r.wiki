# gald3r Hooks

Hooks are PowerShell scripts that fire on lifecycle events (session start, agent complete, pre-commit, pre-shell). They inject `.gald3r/` context and enforce gates. Source files live in `.gald3r_sys/hooks/`.

Total hooks: **27**

| Hook | Purpose | Source |
|------|---------|--------|
| `g-hk-agent-complete.ps1` | hk-agent-complete.ps1 - Cursor hook for agent/stop lifecycle | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-agent-complete.ps1) |
| `g-hk-component-tag-check.ps1` | hk-component-tag-check.ps1 - Git pre-commit hook: enforce subsystem tagging on .gald3r_sys components | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-component-tag-check.ps1) |
| `g-hk-encoding-normalize.ps1` | gald3r Encoding Normalizer -- T1428 | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-encoding-normalize.ps1) |
| `g-hk-ggo-stop-detect.ps1` | g-go-go stop-detection re-invoke hook (T1444, BUG-107 Fix Direction #2). | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-ggo-stop-detect.ps1) |
| `g-hk-graph-update.ps1` | Post-commit hook: refresh the gald3r_muninn codebase graph index after | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-graph-update.ps1) |
| `g-hk-nightly-learn.ps1` | Nightly hook: trigger session summary extraction into learned-facts.md (T928, T1233). | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-nightly-learn.ps1) |
| `g-hk-pcac-inbox-check.ps1` | hk-pcac-inbox-check.ps1 (T168 rewrite) | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-pcac-inbox-check.ps1) |
| `g-hk-post-session-trace.ps1` | Example post_session lifecycle hook (T1055): closes the session trace record | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-post-session-trace.ps1) |
| `g-hk-post-skill-timing.ps1` | Example post_skill lifecycle hook (T1055): closes the skill-invocation | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-post-skill-timing.ps1) |
| `g-hk-pre-commit.ps1` | !/usr/bin/env pwsh | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-pre-commit.ps1) |
| `g-hk-pre-push.ps1` | !/usr/bin/env pwsh | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-pre-push.ps1) |
| `g-hk-pre-session-trace.ps1` | Example pre_session lifecycle hook (T1055): records a session-start trace | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-pre-session-trace.ps1) |
| `g-hk-pre-skill-timing.ps1` | Example pre_skill lifecycle hook (T1055): records a skill-invocation start | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-pre-skill-timing.ps1) |
| `g-hk-pre-tool-call-gald3r-guard.ps1` | hk-pre-tool-call-gald3r-guard.ps1 | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-pre-tool-call-gald3r-guard.ps1) |
| `g-hk-pre-tool-call-member-gald3r-guard.ps1` | hk-pre-tool-call-member-gald3r-guard.ps1 | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-pre-tool-call-member-gald3r-guard.ps1) |
| `g-hk-pre-tool-call-prd-freeze.ps1` | hk-pre-tool-call-prd-freeze.ps1 | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-pre-tool-call-prd-freeze.ps1) |
| `g-hk-pre-tool-call.ps1` | Pre-tool-call shell output compression hook (T1106). | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-pre-tool-call.ps1) |
| `g-hk-session-end.ps1` | Session-end hook (T1057): records structured session-end metadata and | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-session-end.ps1) |
| `g-hk-session-start.ps1` | hk-session-start.ps1 - Cursor hook for session initialization | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-session-start.ps1) |
| `g-hk-setup-user.ps1` | gald3r-setup-user.ps1 | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-setup-user.ps1) |
| `g-hk-validate-shell.ps1` | hk-validate-shell.ps1 - Cursor hook for shell command validation | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-validate-shell.ps1) |
| `g-hk-vault-migrate.ps1` |  Idempotency guard  | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-vault-migrate.ps1) |
| `g-hk-vault-reindex.ps1` |  Idempotency guard  | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-vault-reindex.ps1) |
| `g-hk-vault-resolve.ps1` | hk-vault-resolve.ps1 | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-vault-resolve.ps1) |
| `g-hk-vault-verify.ps1` | hk-vault-verify.ps1 | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-vault-verify.ps1) |
| `g-hk-wrkspc-manifest-check.ps1` | hk-wrkspc-manifest-check.ps1 | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/g-hk-wrkspc-manifest-check.ps1) |
| `raw-inbox-watcher.ps1` | inbox-watcher.ps1 - Vault Raw Inbox processor (Phase 2, manual trigger only) | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/hooks/raw-inbox-watcher.ps1) |
---
_Last updated: 2026-05-30 (gald3r v1.7.0)_

