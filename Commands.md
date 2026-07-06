# gald3r Commands

All gald3r commands are invoked with the `@g-` prefix (Cursor) or `/g-` prefix (Claude Code).
This page indexes every command shipped in `project_template/.claude/commands/`.
Full usage, arguments, and syntax for each command live on the **[Commands-Detail](Commands-Detail)** page.

Total commands: **182**

## Task Management

| Name | Description | Source |
|------|-------------|--------|
| `@g-go` | Pipeline orchestrator — implement then auto-review: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go.md) |
| `@g-go-code` | Implementation-only backlog execution: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-code.md) |
| `@g-go-code-swarm` | Alias for @g-go-code --swarm: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-code-swarm.md) |
| `@g-go-go` | Maximal workspace swarm autopilot — rolling implement/review until a hard stop: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-go.md) |
| `@g-go-review` | Verification-only backlog review: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-review.md) |
| `@g-go-review-swarm` | Alias for @g-go-review --swarm: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-review-swarm.md) |
| `@g-go-swarm` | Alias for @g-go --swarm: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-swarm.md) |
| `@g-grooming` | Deprecated — use g-medic instead. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-grooming.md) |
| `@g-juggernaut` | Alias for @g-mission. Unstoppable autonomous loop until a verifiable condition is met: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-juggernaut.md) |
| `@g-kamikaze` | Alias for @g-mission. All-in autonomous loop until a verifiable condition is met: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-kamikaze.md) |
| `@g-mission` | Run an autonomous goal-locked loop until a verifiable completion condition is satisfied: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-mission.md) |
| `@g-propose` | One-shot proposal generation: produces a complete proposal package from a short description. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-propose.md) |
| `@g-pt` | Manage workflow profiles (project types): $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-pt.md) |
| `@g-queue` | Queue follow-up work into a running g-go-code worktree session, to run after the main goal completes: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-queue.md) |
| `@g-report` | Project backlog and status report: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-report.md) |
| `@g-steer` | Steer a running g-go-code worktree session mid-flight without restarting it: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-steer.md) |
| `@g-task-add` | Create a new task. Activates g-skl-tasks → CREATE TASK operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-task-add.md) |
| `@g-task-archive` | Archive terminal task history into .gald3r/archive/ while keeping TASKS.md as an active working index. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-task-archive.md) |
| `@g-task-del` | Archive (soft-delete) a task. Activates g-skl-tasks → ARCHIVE TASK operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-task-del.md) |
| `@g-task-new` | Create a new task. Activates g-skl-tasks → CREATE TASK operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-task-new.md) |
| `@g-task-sync-check` | Validate TASKS.md matches tasks/ files. Activates g-tasks → SYNC CHECK operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-task-sync-check.md) |
| `@g-task-upd` | Update task status or fields. Activates g-skl-tasks → UPDATE STATUS operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-task-upd.md) |
| `@g-task-update` | Update task status. Activates g-skl-tasks → UPDATE STATUS operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-task-update.md) |
| `@g-wishlist-mine` | Reads a free-form, human-prose intent/wishlist document (the user's own words, no schema) and | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wishlist-mine.md) |

## Project & Setup

| Name | Description | Source |
|------|-------------|--------|
| `@g-cleanup` | Deprecated — use g-medic instead. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-cleanup.md) |
| `@g-command-new` | Creates a new command for your own project. You choose where it lives - your AI platform folder | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-command-new.md) |
| `@g-constraint-add` | Add a new architectural constraint to .gald3r/CONSTRAINTS.md. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-constraint-add.md) |
| `@g-constraint-check` | Validate the current task or implementation against all active constraints in .gald3r/CONSTRAINTS.md. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-constraint-check.md) |
| `@g-constraint-del` | Deprecate a constraint. Activates g-skl-constraints → DEPRECATE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-constraint-del.md) |
| `@g-constraint-upd` | Update an existing constraint. Activates g-skl-constraints → UPDATE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-constraint-upd.md) |
| `@g-curator` | Activate the g-skl-curator skill — autonomous skill library audit. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-curator.md) |
| `@g-goal` | Set, view, or clear a persistent session goal that locks the agent on target across iterations: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-goal.md) |
| `@g-goal-update` | Update project goals. Activates g-project → UPDATE PROJECT.MD (Goals section). | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-goal-update.md) |
| `@g-idea-capture` | Capture an idea to IDEA_BOARD.md. Activates g-ideas → CAPTURE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-idea-capture.md) |
| `@g-idea-farm` | Scan codebase for improvement ideas. Activates g-ideas → FARM operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-idea-farm.md) |
| `@g-idea-review` | Review IDEA_BOARD. Activates g-ideas → REVIEW operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-idea-review.md) |
| `@g-install-agent` | Install the Gald3r Agent CLI from the latest public GitHub Release: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-install-agent.md) |
| `@g-install-throne` | Install the Gald3r Throne desktop app from the latest public GitHub Release: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-install-throne.md) |
| `@g-medic` | Before medic mode detection, determine whether this project is a WPAC participant. WPAC is configured only when .gald3r/linking/link_topology.md declares at lea | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-medic.md) |
| `@g-medkit` | This alias delegates to @g-medic automatically. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-medkit.md) |
| `@g-migrate` | Migrate skill/API interface callers: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-migrate.md) |
| `@g-rule-new` | Creates a new rule for your own project. You choose where it lives - your AI platform folder | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-rule-new.md) |
| `@g-setup` | Initialize the gald3r system: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-setup.md) |
| `@g-skill-new` | Creates a new skill for your own project. You choose where it lives - your AI platform folder | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-skill-new.md) |
| `@g-status` | Generate project status overview: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-status.md) |
| `@g-subsystem-add` | Add a new subsystem to the registry. Activates g-skl-subsystems → CREATE SUBSYSTEM SPEC operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-subsystem-add.md) |
| `@g-subsystem-audit` | Audit subsystem and skill tagging compliance against the L1 group hierarchy defined in | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-subsystem-audit.md) |
| `@g-subsystem-del` | Deprecate a subsystem. Activates g-skl-subsystems → DEPRECATE SUBSYSTEM operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-subsystem-del.md) |
| `@g-subsystem-graph` | Activate g-skl-subsystem-graph to generate or refresh .gald3r/SUBSYSTEM_GRAPH.md. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-subsystem-graph.md) |
| `@g-subsystem-upd` | Update an existing subsystem spec. Activates g-skl-subsystems → UPDATE SUBSYSTEM operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-subsystem-upd.md) |
| `@g-subsystems` | List and check the subsystem registry. Activates g-skl-subsystems. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-subsystems.md) |
| `@g-system-rebuild` | Regenerate .gald3r/PRODUCT_SYSTEMS.md by scanning all repos in the workspace for distributed | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-system-rebuild.md) |
| `@g-update` | Check the installed gald3r version and apply framework updates. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-update.md) |
| `@g-upgrade` | Check for gald3r updates and upgrade if available | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-upgrade.md) |

## Agent Orchestration

| Name | Description | Source |
|------|-------------|--------|
| `@g-agent-hire` | Adds a new gald3r agent through a four-phase research-gated workflow so | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-agent-hire.md) |
| `@g-go-status` | Show whether an active g-go-go run is ALIVE, IDLE-WAIT, or STALLED: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-status.md) |
| `@g-go-xreview` | Cross-vendor verification review (A7 / T495): $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-xreview.md) |
| `@g-marketing-audit` | Run a full marketing audit of the current project. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-marketing-audit.md) |
| `@g-marketing-content` | Generate content that compounds over time — blog posts, tutorials, comparisons. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-marketing-content.md) |
| `@g-marketing-geo` | Generative Engine Optimization — get your product discovered inside AI tools | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-marketing-geo.md) |
| `@g-marketing-hn` | Write a proper Hacker News Show HN post — title, framing, story, technical depth. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-marketing-hn.md) |
| `@g-marketing-launch` | Orchestrate a full product launch across channels. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-marketing-launch.md) |
| `@g-marketing-reddit` | Find authentic Reddit conversations to participate in + draft genuine replies. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-marketing-reddit.md) |
| `@g-marketing-social` | Generate X/Twitter (and LinkedIn) content in your brand voice. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-marketing-social.md) |
| `@g-marketing-status` | Show current marketing activity status — what's running, what's pending, recent wins. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-marketing-status.md) |

## Bugs & Quality

| Name | Description | Source |
|------|-------------|--------|
| `@g-bug-add` | Report a new bug. Activates g-skl-bugs → REPORT BUG operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-bug-add.md) |
| `@g-bug-archive` | Archive terminal bug history into .gald3r/archive/ while keeping BUGS.md as an active quality index. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-bug-archive.md) |
| `@g-bug-del` | Close/archive a bug record. Activates g-skl-bugs → CLOSE BUG operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-bug-del.md) |
| `@g-bug-fix` | Fix a bug. Activates g-bugs → FIX BUG operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-bug-fix.md) |
| `@g-bug-report` | Report a bug. Activates g-skl-bugs → REPORT BUG operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-bug-report.md) |
| `@g-bug-upd` | Update a bug record. Activates g-skl-bugs → UPDATE BUG operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-bug-upd.md) |
| `@g-code-review` | Activate the g-skl-code-review skill. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-code-review.md) |
| `@g-dependency-graph` | Activate g-skl-dependency-graph to generate or refresh dependency graphs for tasks and/or subsystems. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-dependency-graph.md) |
| `@g-doctor` | Validate the complete gald3r environment: Docker MCP health, .gald3r/ structure, vault configuration, | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-doctor.md) |
| `@g-go-bugs` | Dedicated bug-fix pipeline — reproduce → fix → regression test → adversarial review: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-bugs.md) |
| `@g-go-bugs-swarm` | Parallel bug-fix swarm — coordinate multiple bug fixes simultaneously: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-go-bugs-swarm.md) |
| `@g-hotfix-open` | Open an urgent hotfix branch + task from the latest release tag: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-hotfix-open.md) |
| `@g-qa` | Activate quality assurance system: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-qa.md) |
| `@g-review` | Deprecated — use @g-code-review instead. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-review.md) |
| `@g-skill-review` | List and review auto-proposed skill drafts, then promote or discard: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-skill-review.md) |
| `@g-swot-review` | Run SWOT analysis on current project phase: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-swot-review.md) |
| `@g-test` | Manage test plans (fast / comprehensive / regression) for gald3r systems and features. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-test.md) |
| `@g-triage` | Parse unstructured external input (emails, Slack dumps, meeting notes, pasted URLs) and route each item to the correct gald3r destination. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-triage.md) |

## Security & Compliance

| Name | Description | Source |
|------|-------------|--------|
| `@g-compliance-gate` | Activate the g-skl-compliance skill and run a GATE operation: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-compliance-gate.md) |
| `@g-compliance-report` | Activate the g-skl-compliance skill and run a REPORT operation: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-compliance-report.md) |
| `@g-compliance-scan` | Activate the g-skl-compliance skill and run a SCAN operation: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-compliance-scan.md) |
| `@g-crr` | Clean-room rewrite pipeline — harvest a repo, write all findings to IDEA_BOARD, create tasks for top candidates, and produce a gald3r-native implementation spec. Calls separate agents per phase. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-crr.md) |
| `@g-git-commit` | Create a git commit: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-git-commit.md) |
| `@g-git-push` | Run gald3r push-gate before git push to distinguish routine pushes from release pushes. Complements @g-git-sanity / g-hk-pre-commit.py and shared .claude/skills | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-git-push.md) |
| `@g-git-sanity` | Run a quick sanity check on staged changes before committing. Covers secrets detection, large files, gald3r sync drift, and Workspace-Control repo boundaries. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-git-sanity.md) |

## Platform Integration

| Name | Description | Source |
|------|-------------|--------|
| `@g-cli-claude` | Claude Code CLI quick reference — headless flags, session continuation, MCP config, permissions, overnight use. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-cli-claude.md) |
| `@g-cli-codex` | OpenAI Codex CLI quick reference — approval modes, sandbox config, provider/model flags, session management, CI/overnight use. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-cli-codex.md) |
| `@g-cli-copilot` | Activate g-skl-cli-copilot for GitHub Copilot CLI operations. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-cli-copilot.md) |
| `@g-cli-cursor` | Cursor CLI quick reference — Agent/Plan/Ask/Debug modes, Cloud Agent handoff, session management. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-cli-cursor.md) |
| `@g-cli-gemini` | Gemini CLI quick reference — auth, checkpointing, config, extensions, cross-agent use. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-cli-gemini.md) |
| `@g-codeowners-gen` | Generate .github/CODEOWNERS from subsystem owners: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-codeowners-gen.md) |
| `@g-create-hook` | Scaffold a new gald3r hook script + companion hook.md self-description in one step. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-create-hook.md) |
| `@g-mcp-new` | Scaffold a new gald3r MCP plugin from the _template/ directory and stage a | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-mcp-new.md) |
| `@g-pers-list` | List all available personality packs from .gald3r_sys/personality_packs/ and show | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-pers-list.md) |
| `@g-pers-pick` | Switch the active personality pack. Removes the currently active pack (if any), | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-pers-pick.md) |
| `@g-platform-check` | Check platform capability gaps vs. the Cursor reference: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-platform-check.md) |
| `@g-platform-scan-docs` | Scan a platform's official docs for breaking changes: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-platform-scan-docs.md) |
| `@g-platform-status` | Show the cross-platform capability status index: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-platform-status.md) |
| `@g-plugin-update` | Re-apply / move an installed plugin to a newer (or forced) version from a local source | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-plugin-update.md) |
| `@g-skill-pack-add` | Install all skills from a pack, or a single named skill from a pack. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-skill-pack-add.md) |
| `@g-skill-pack-del` | Remove all skills from a pack, or a single named skill, from all active IDE folders. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-skill-pack-del.md) |
| `@g-skill-pack-list` | Show all available skill packs from .gald3r_sys/skill_packs/ along with which packs | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-skill-pack-list.md) |
| `@g-skill-pack-save` | When you have customized a skill and want to preserve that customization in the pack | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-skill-pack-save.md) |

## Cross-Project (WPAC)

| Name | Description | Source |
|------|-------------|--------|
| `@g-workspace-export` | Compatibility Alias for @g-wrkspc-export: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-workspace-export.md) |
| `@g-workspace-status` | Compatibility Alias for @g-wrkspc-status: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-workspace-status.md) |
| `@g-workspace-sync` | Compatibility Alias for @g-wrkspc-sync: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-workspace-sync.md) |
| `@g-workspace-validate` | Compatibility Alias for @g-wrkspc-validate: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-workspace-validate.md) |
| `@g-wpac-adopt` | Register a child project under this project: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-adopt.md) |
| `@g-wpac-archive-inbox` | Archive stale [DONE] WPAC inbox messages and prune the index: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-archive-inbox.md) |
| `@g-wpac-ask` | Send a request to the parent project: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-ask.md) |
| `@g-wpac-claim` | Register a parent project for this project: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-claim.md) |
| `@g-wpac-move` | Transfer files or folders to another project in the topology: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-move.md) |
| `@g-wpac-notify` | Send a lightweight [INFO] notification to one or more project INBOXes — no task created, no approval needed. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-notify.md) |
| `@g-wpac-order` | Push a task or directive to child projects: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-order.md) |
| `@g-wpac-promote` | Promote a controlled_member repository to a fully self-managed autonomous_child: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-promote.md) |
| `@g-wpac-read` | Review and action the cross-project INBOX: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-read.md) |
| `@g-wpac-send-to` | Send files, features, specs, ideas, or code to a related project in the ecosystem: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-send-to.md) |
| `@g-wpac-spawn` | Spawn a new gald3r project from this project with full setup and WPAC topology linking: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-spawn.md) |
| `@g-wpac-status` | Show cross-project coordination status: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-status.md) |
| `@g-wpac-sync` | Initiate or respond to a sibling contract sync: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wpac-sync.md) |
| `@g-wrkspc` | Workspace-Control dispatcher: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc.md) |
| `@g-wrkspc-adopt` | Adopt an existing gald3r project into Workspace-Control: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-adopt.md) |
| `@g-wrkspc-export` | Plan a Workspace-Control export dry-run: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-export.md) |
| `@g-wrkspc-init` | Initialize Workspace-Control manifest: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-init.md) |
| `@g-wrkspc-member-add` | Add a Workspace-Control member to the manifest: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-member-add.md) |
| `@g-wrkspc-member-list` | List Workspace-Control manifest members: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-member-list.md) |
| `@g-wrkspc-member-remove` | Remove or retire a Workspace-Control member from the manifest: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-member-remove.md) |
| `@g-wrkspc-spawn` | Spawn a new local Workspace-Control member project: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-spawn.md) |
| `@g-wrkspc-status` | Show Workspace-Control status: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-status.md) |
| `@g-wrkspc-sync` | Plan a Workspace-Control sync dry-run: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-sync.md) |
| `@g-wrkspc-validate` | Validate Workspace-Control manifest and routing metadata: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-wrkspc-validate.md) |

## Vault & Research

| Name | Description | Source |
|------|-------------|--------|
| `@g-issue-sync` | Two-way sync between gald3r tasks and GitHub Issues: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-issue-sync.md) |
| `@g-recon-docs` | Capture a documentation URL into the vault with periodic revisit tracking. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-recon-docs.md) |
| `@g-recon-file` | Capture a local file (PDF, DOCX, XLSX, TXT, MD, CSV, RTF) into the vault knowledge store. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-recon-file.md) |
| `@g-recon-repo` | Capture a GitHub repository into the vault as a structured summary note. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-recon-repo.md) |
| `@g-recon-url` | One-time URL capture into vault research/articles/. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-recon-url.md) |
| `@g-recon-yt` | Capture a YouTube video transcript into the vault knowledge store. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-recon-yt.md) |
| `@g-res-apply` | Convert an approved recon report into gald3r artifacts (goals, features, subsystems, tasks). | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-res-apply.md) |
| `@g-res-deep` | Deep analysis of a captured repo, URL, or vault note — produces a structured recon report. Agents are reporters; humans are editors. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-res-deep.md) |
| `@g-res-review` | Review existing recon reports in vault/research/recon/ and triage features for adoption. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-res-review.md) |
| `@g-vault-frontmatter-fix` | Retrofit Obsidian frontmatter onto vault notes missing it: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-vault-frontmatter-fix.md) |
| `@g-vault-ingest` | Ingest or update vault content: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-vault-ingest.md) |
| `@g-vault-lint` | Lint the vault: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-vault-lint.md) |
| `@g-vault-process-inbox` | Process the vault raw/ inbox: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-vault-process-inbox.md) |
| `@g-vault-search` | Search the vault: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-vault-search.md) |
| `@g-vault-status` | Show vault status: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-vault-status.md) |

## Memory & Knowledge

| Name | Description | Source |
|------|-------------|--------|
| `@g-compress-memory` | Compress the non-gald3r sections of memory files (AGENTS.md/CLAUDE.md/memory.md) to cut | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-compress-memory.md) |
| `@g-keep-it-simple` | Toggle terse mode on or off: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-keep-it-simple.md) |
| `@g-learn` | Capture session learning — write insights to .gald3r/learned-facts.md and optionally to the global vault memory note. No JSONL scanning. Safe for all session modes. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-learn.md) |
| `@g-learn-wrap-up` | Manually flush session learning artifacts before ending a conversation — or any time you want to save without waiting for the automatic stop-event trigger. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-learn-wrap-up.md) |
| `@g-vocab-add` | Add or update an abbreviation in .gald3r/vocab.md. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-vocab-add.md) |
| `@g-vocab-list` | Display all active abbreviations from .gald3r/vocab.md. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-vocab-list.md) |
| `@g-vocab-search` | Find matching abbreviations or conventions in .gald3r/vocab.md. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-vocab-search.md) |

## Release & Versioning

| Name | Description | Source |
|------|-------------|--------|
| `@g-feat-add` | Stage a new feature. Activates g-skl-features → STAGE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-feat-add.md) |
| `@g-feat-del` | Archive a feature staging doc. Activates g-skl-features → ARCHIVE FEATURE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-feat-del.md) |
| `@g-feat-new` | Stage a new feature in the feature backlog. Activates g-skl-features → STAGE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-feat-new.md) |
| `@g-feat-promote` | Promote a specced feature to committed — triggers interactive task creation. Activates g-skl-features → PROMOTE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-feat-promote.md) |
| `@g-feat-rename` | Rename a feature slug and title. Activates g-skl-features → RENAME operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-feat-rename.md) |
| `@g-feat-upd` | Update a staging feature doc. Activates g-skl-features → UPDATE FEATURE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-feat-upd.md) |
| `@g-plan` | Start project planning: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-plan.md) |
| `@g-pr-close` | Finalize a GitHub PR after review (merge on PASS / keep Draft on FAIL): $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-pr-close.md) |
| `@g-pr-open` | Open a Draft GitHub PR for the active task: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-pr-open.md) |
| `@g-prd-add` | Create a new PRD. Activates g-skl-prds → CREATE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-prd-add.md) |
| `@g-prd-del` | Archive a PRD (soft-delete). Activates g-skl-prds → ARCHIVE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-prd-del.md) |
| `@g-prd-revise` | Revise a released PRD. Activates g-skl-prds → REVISE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-prd-revise.md) |
| `@g-prd-upd` | Update a PRD field. Activates g-skl-prds → UPDATE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-prd-upd.md) |
| `@g-release-accelerate` | Accelerate a release. Activates g-skl-release → ACCELERATE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-release-accelerate.md) |
| `@g-release-assign` | Assign tasks to a release. Activates g-skl-release → ASSIGN operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-release-assign.md) |
| `@g-release-new` | Create a new release. Activates g-skl-release → CREATE operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-release-new.md) |
| `@g-release-propose` | Analyze completed tasks and propose the next semantic version bump + draft release notes. Creates releases/pending/RELEASE_PROPOSAL_vX.Y.Z.md for human review. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-release-propose.md) |
| `@g-release-publish` | Publish ROADMAP.md. Activates g-skl-release → PUBLISH operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-release-publish.md) |
| `@g-release-status` | Show release status. Activates g-skl-release → STATUS operation. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-release-status.md) |
| `@g-ship` | Ship the current [Unreleased] content as a versioned release. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-ship.md) |
| `@g-tier-setup` | Configure product tiers for this project — interactive wizard to define tier names, operational requirements, version prefixes, and remote repos. Activates g-sk | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-tier-setup.md) |

## Logging & Diagnostics

| Name | Description | Source |
|------|-------------|--------|
| `@g-crash-stats` | Show CRASH activation stats (Commands / Rules / Agents / Skills / Hooks): $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-crash-stats.md) |

## UI & Output

| Name | Description | Source |
|------|-------------|--------|
| `@g-theme-edit` | Open the gald3r theme editor: $ARGUMENTS | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-theme-edit.md) |
| `@g-workflow` | Score complexity and expand tasks or plan sprints. Activates g-tasks → EXPAND or SPRINT PLAN. | [src](https://github.com/Gald3r-Labs/gald3r/blob/main/project_template/.claude/commands/g-workflow.md) |

---
_Last updated: 2026-07-06 (gald3r v2.4.0)_
