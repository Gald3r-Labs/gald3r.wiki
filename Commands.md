# gald3r Commands

All gald3r commands are invoked with the `@g-` prefix (Claude Code / Cursor). This page indexes every command shipped in `.gald3r_sys/commands/`. Deep argument/syntax reference is expanded in a later pass (T1551) - for now, follow the **Source** link to the canonical command file on GitHub.

Total commands: **179**

## AGENT ORCHESTRATION

| Command | Description | Source |
|---------|-------------|--------|
| `@g-agent-hire` | Adds a new gald3r agent through a four-phase research-gated workflow so | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-agent-hire.md) |
| `@g-agent-new` | Creates a new subagent definition for your own project. You choose where it lives - your AI | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-agent-new.md) |
| `@g-marketing-audit` | Run a full marketing audit of the current project. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-marketing-audit.md) |
| `@g-marketing-content` | Generate content that compounds over time - blog posts, tutorials, comparisons. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-marketing-content.md) |
| `@g-marketing-geo` | Generative Engine Optimization - get your product discovered inside AI tools | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-marketing-geo.md) |
| `@g-marketing-hn` | Write a proper Hacker News Show HN post - title, framing, story, technical depth. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-marketing-hn.md) |
| `@g-marketing-launch` | Orchestrate a full product launch across channels. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-marketing-launch.md) |
| `@g-marketing-reddit` | Find authentic Reddit conversations to participate in + draft genuine replies. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-marketing-reddit.md) |
| `@g-marketing-social` | Generate X/Twitter (and LinkedIn) content in your brand voice. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-marketing-social.md) |
| `@g-marketing-status` | Show current marketing activity status - what's running, what's pending, recent wins. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-marketing-status.md) |

## BUG AND QUALITY

| Command | Description | Source |
|---------|-------------|--------|
| `@g-bug-add` | Report a new bug. Activates **g-skl-bugs**  REPORT BUG operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-bug-add.md) |
| `@g-bug-archive` | Archive terminal bug history into `.gald3r/archive/` while keeping `BUGS.md` as an active quality index. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-bug-archive.md) |
| `@g-bug-del` | Close/archive a bug record. Activates **g-skl-bugs**  CLOSE BUG operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-bug-del.md) |
| `@g-bug-fix` | Fix a bug. Activates **g-bugs**  FIX BUG operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-bug-fix.md) |
| `@g-bug-report` | Report a bug. Activates **g-skl-bugs**  REPORT BUG operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-bug-report.md) |
| `@g-bug-upd` | Update a bug record. Activates **g-skl-bugs**  UPDATE BUG operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-bug-upd.md) |
| `@g-code-review` | Activate the **g-skl-code-review** skill. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-code-review.md) |
| `@g-dependency-graph` | Activate `g-skl-dependency-graph` to generate or refresh dependency graphs for tasks and/or subsystems. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-dependency-graph.md) |
| `@g-doctor` | Validate the complete gald3r environment: Docker MCP health, `.gald3r/` structure, vault configuration, | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-doctor.md) |
| `@g-go-bugs` | Dedicated bug-fix pipeline - reproduce  fix  regression test  adversarial review | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-go-bugs.md) |
| `@g-go-bugs-swarm` | Parallel bug-fix swarm - coordinate multiple bug fixes simultaneously | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-go-bugs-swarm.md) |
| `@g-hotfix-open` | Open an urgent hotfix branch + task from the latest release tag | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-hotfix-open.md) |
| `@g-qa` | Activate quality assurance system | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-qa.md) |
| `@g-review` | Deprecated - use **@g-code-review** instead. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-review.md) |
| `@g-skill-review` | List and review auto-proposed skill drafts, then promote or discard | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-skill-review.md) |
| `@g-swot-review` | Run SWOT analysis on current project phase | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-swot-review.md) |
| `@g-test` | Manage test plans (fast / comprehensive / regression) for gald3r systems and features. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-test.md) |
| `@g-triage` | Parse unstructured external input (emails, Slack dumps, meeting notes, pasted URLs) and route each item to the correct gald3r destination. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-triage.md) |

## MEMORY AND KNOWLEDGE

| Command | Description | Source |
|---------|-------------|--------|
| `@g-compress-memory` | Compress the non-gald3r sections of memory files (`AGENTS.md`/`CLAUDE.md`/`*memory*.md`) to cut | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-compress-memory.md) |
| `@g-keep-it-simple` | Toggle terse mode on or off | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-keep-it-simple.md) |
| `@g-learn` | Continual learning - file-only, no scanner risk. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-learn.md) |
| `@g-learn-wrap-up` | Manually flush session learning artifacts before ending a conversation - or any time you want to save without waiting for the automatic stop... | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-learn-wrap-up.md) |
| `@g-vocab-add` | Add or update an abbreviation in `.gald3r/vocab.md`. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-vocab-add.md) |
| `@g-vocab-list` | Display all active abbreviations from `.gald3r/vocab.md`. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-vocab-list.md) |
| `@g-vocab-search` | Find matching abbreviations or conventions in `.gald3r/vocab.md`. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-vocab-search.md) |

## PLATFORM INTEGRATION

| Command | Description | Source |
|---------|-------------|--------|
| `@g-cli-claude` | Activates `g-skl-cli-claude`. Use when running Claude Code from the terminal. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-cli-claude.md) |
| `@g-cli-codex` | Activates `g-skl-cli-codex`. Use when running OpenAI Codex from the terminal. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-cli-codex.md) |
| `@g-cli-copilot` | Activate `g-skl-cli-copilot` for GitHub Copilot CLI operations. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-cli-copilot.md) |
| `@g-cli-cursor` | Activates `g-skl-cli-cursor`. Use when running Cursor agents from the terminal. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-cli-cursor.md) |
| `@g-cli-gemini` | Activates `g-skl-cli-gemini`. Use when running Gemini agents from the terminal. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-cli-gemini.md) |
| `@g-codeowners-gen` | Generate .github/CODEOWNERS from subsystem owners | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-codeowners-gen.md) |
| `@g-hook-new` | Creates a new automation hook for your own project. You choose which AI platform folder it targets | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-hook-new.md) |
| `@g-mcp-new` | Scaffold a new gald3r MCP plugin from the `_template/` directory and stage a | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-mcp-new.md) |
| `@g-pers-list` | List all available personality packs from `.gald3r_sys/personality_packs/` and show | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-pers-list.md) |
| `@g-pers-pick` | Switch the active personality pack. Removes the currently active pack (if any), | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-pers-pick.md) |
| `@g-platform-check` | Check platform capability gaps vs. the Cursor reference | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-platform-check.md) |
| `@g-platform-scan` | Scan platforms whose official docs are overdue for re-crawl, and refresh staleness state. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-platform-scan.md) |
| `@g-platform-scan-docs` | Scan a platform's official docs for breaking changes | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-platform-scan-docs.md) |
| `@g-platform-status` | Show the cross-platform capability status index | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-platform-status.md) |
| `@g-skill-pack-add` | Install all skills from a pack, or a single named skill from a pack. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-skill-pack-add.md) |
| `@g-skill-pack-del` | Remove all skills from a pack, or a single named skill, from all active IDE folders. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-skill-pack-del.md) |
| `@g-skill-pack-list` | Show all available skill packs from `.gald3r_sys/skill_packs/` along with which packs | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-skill-pack-list.md) |
| `@g-skill-pack-save` | When you have customized a skill and want to preserve that customization in the pack | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-skill-pack-save.md) |

## PROJECT IDENTITY SETUP

| Command | Description | Source |
|---------|-------------|--------|
| `@g-cleanup` | Deprecated - use **g-medic** instead. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-cleanup.md) |
| `@g-command-new` | Creates a new command for your own project. You choose where it lives - your AI platform folder | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-command-new.md) |
| `@g-constraint-add` | Add a new architectural constraint to `.gald3r/CONSTRAINTS.md`. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-constraint-add.md) |
| `@g-constraint-check` | Validate the current task or implementation against all active constraints in `.gald3r/CONSTRAINTS.md`. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-constraint-check.md) |
| `@g-constraint-del` | Deprecate a constraint. Activates **g-skl-constraints**  DEPRECATE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-constraint-del.md) |
| `@g-constraint-upd` | Update an existing constraint. Activates **g-skl-constraints**  UPDATE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-constraint-upd.md) |
| `@g-curator` | Activate the **g-skl-curator** skill - autonomous skill library audit. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-curator.md) |
| `@g-gald3r-optimize` | **ROOT-ONLY - gald3r_dev maintainer tooling.** Not shipped to external templates (registered in | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-gald3r-optimize.md) |
| `@g-goal` | Set, view, or clear a persistent session goal that locks the agent on target across iterations | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-goal.md) |
| `@g-goal-update` | Update project goals. Activates **g-project**  UPDATE PROJECT.MD (Goals section). | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-goal-update.md) |
| `@g-idea-capture` | Capture an idea to IDEA_BOARD.md. Activates **g-ideas**  CAPTURE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-idea-capture.md) |
| `@g-idea-farm` | Scan codebase for improvement ideas. Activates **g-ideas**  FARM operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-idea-farm.md) |
| `@g-idea-review` | Review IDEA_BOARD. Activates **g-ideas**  REVIEW operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-idea-review.md) |
| `@g-medic` | Before medic mode detection, determine whether this project is a PCAC participant. PCAC is configured only when `.gald3r/linking/link_topolo... | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-medic.md) |
| `@g-medkit` | ** DEPRECATED**: `@g-medkit` has been renamed to `@g-medic`. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-medkit.md) |
| `@g-migrate` | Migrate skill/API interface callers | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-migrate.md) |
| `@g-rule-new` | Creates a new rule for your own project. You choose where it lives - your AI platform folder | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-rule-new.md) |
| `@g-setup` | Initialize the gald3r system | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-setup.md) |
| `@g-skill-new` | Creates a new skill for your own project. You choose where it lives - your AI platform folder | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-skill-new.md) |
| `@g-status` | Generate project status overview | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-status.md) |
| `@g-subsystem-add` | Add a new subsystem to the registry. Activates **g-skl-subsystems**  CREATE SUBSYSTEM SPEC operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-subsystem-add.md) |
| `@g-subsystem-audit` | Audit subsystem and skill tagging compliance against the L1 group hierarchy defined in | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-subsystem-audit.md) |
| `@g-subsystem-del` | Deprecate a subsystem. Activates **g-skl-subsystems**  DEPRECATE SUBSYSTEM operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-subsystem-del.md) |
| `@g-subsystem-graph` | Activate `g-skl-subsystem-graph` to generate or refresh `.gald3r/SUBSYSTEM_GRAPH.md`. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-subsystem-graph.md) |
| `@g-subsystem-upd` | Update an existing subsystem spec. Activates **g-skl-subsystems**  UPDATE SUBSYSTEM operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-subsystem-upd.md) |
| `@g-subsystems` | List and check the subsystem registry. Activates **g-skl-subsystems**. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-subsystems.md) |
| `@g-system-rebuild` | Regenerate `.gald3r/PRODUCT_SYSTEMS.md` by scanning all repos in the workspace for distributed | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-system-rebuild.md) |
| `@g-update` | Check the installed gald3r version and apply framework updates. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-update.md) |
| `@g-upgrade` | Check for a newer version of gald3r and optionally upgrade. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-upgrade.md) |

## RELEASE AND VERSIONING

| Command | Description | Source |
|---------|-------------|--------|
| `@g-feat-add` | Stage a new feature. Activates **g-skl-features**  STAGE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-feat-add.md) |
| `@g-feat-del` | Archive a feature staging doc. Activates **g-skl-features**  ARCHIVE FEATURE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-feat-del.md) |
| `@g-feat-new` | Stage a new feature in the feature backlog. Activates **g-skl-features**  STAGE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-feat-new.md) |
| `@g-feat-promote` | Promote a specced feature to committed - triggers interactive task creation. Activates **g-skl-features**  PROMOTE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-feat-promote.md) |
| `@g-feat-rename` | Rename a feature slug and title. Activates **g-skl-features**  RENAME operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-feat-rename.md) |
| `@g-feat-upd` | Update a staging feature doc. Activates **g-skl-features**  UPDATE FEATURE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-feat-upd.md) |
| `@g-gald3r-export` | Export `G:/gald3r_ecosystem/gald3r_template_full` to a clean, clonable destination folder, guarded by a parity check. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-gald3r-export.md) |
| `@g-plan` | Start project planning | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-plan.md) |
| `@g-pr-close` | Finalize a GitHub PR after review (merge on PASS / keep Draft on FAIL) | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-pr-close.md) |
| `@g-pr-open` | Open a Draft GitHub PR for the active task | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-pr-open.md) |
| `@g-prd-add` | Create a new PRD. Activates **g-skl-prds**  CREATE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-prd-add.md) |
| `@g-prd-del` | Archive a PRD (soft-delete). Activates **g-skl-prds**  ARCHIVE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-prd-del.md) |
| `@g-prd-revise` | Revise a released PRD. Activates **g-skl-prds**  REVISE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-prd-revise.md) |
| `@g-prd-upd` | Update a PRD field. Activates **g-skl-prds**  UPDATE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-prd-upd.md) |
| `@g-release-accelerate` | Accelerate a release. Activates **g-skl-release**  ACCELERATE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-release-accelerate.md) |
| `@g-release-assign` | Assign tasks to a release. Activates **g-skl-release**  ASSIGN operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-release-assign.md) |
| `@g-release-cut` | Activate `g-skl-release` CUT operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-release-cut.md) |
| `@g-release-new` | Create a new release. Activates **g-skl-release**  CREATE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-release-new.md) |
| `@g-release-propose` | Activate `g-skl-release` PROPOSE operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-release-propose.md) |
| `@g-release-publish` | Publish `ROADMAP.md`. Activates **g-skl-release**  PUBLISH operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-release-publish.md) |
| `@g-release-status` | Show release status. Activates **g-skl-release**  STATUS operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-release-status.md) |
| `@g-ship` | Ship the current [Unreleased] content as a versioned release. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-ship.md) |
| `@g-template-export` | **gald3r_dev only** - not part of installable `G:/gald3r_ecosystem/gald3r_template_full`. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-template-export.md) |
| `@g-tier-setup` | Configure product tiers for this project - interactive wizard to define tier names, operational requirements, version prefixes, and remote r... | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-tier-setup.md) |

## SECURITY AND COMPLIANCE

| Command | Description | Source |
|---------|-------------|--------|
| `@g-compliance-gate` | Activate the g-skl-compliance skill and run a GATE operation | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-compliance-gate.md) |
| `@g-compliance-report` | Activate the g-skl-compliance skill and run a REPORT operation | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-compliance-report.md) |
| `@g-compliance-scan` | Activate the g-skl-compliance skill and run a SCAN operation | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-compliance-scan.md) |
| `@g-crr` | Activates **g-skl-crr**. Full pipeline: deep harvest  mandatory IDEA_BOARD write  task triage  clean-room spec task. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-crr.md) |
| `@g-git-commit` | Create a git commit | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-git-commit.md) |
| `@g-git-push` | Run **`.gald3r_sys/skills/g-skl-git-commit/scripts/gald3r_push_gate.ps1`** before `git push` to distinguish **routine** pushes from **releas... | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-git-push.md) |
| `@g-git-sanity` | Run a quick sanity check on staged changes before committing. Covers secrets detection, large files, gald3r sync drift, and Workspace-Contro... | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-git-sanity.md) |

## TASK MANAGEMENT

| Command | Description | Source |
|---------|-------------|--------|
| `@g-go` | Pipeline orchestrator - implement then auto-review | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-go.md) |
| `@g-go-code` | Implementation-only backlog execution | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-go-code.md) |
| `@g-go-code-swarm` | Alias for `@g-go-code --swarm` | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-go-code-swarm.md) |
| `@g-go-go` | Maximal workspace swarm autopilot - rolling implement/review until a hard stop | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-go-go.md) |
| `@g-go-review` | Verification-only backlog review | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-go-review.md) |
| `@g-go-review-swarm` | Alias for `@g-go-review --swarm` | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-go-review-swarm.md) |
| `@g-go-swarm` | Alias for `@g-go --swarm` | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-go-swarm.md) |
| `@g-grooming` | Deprecated - use **g-medic** instead. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-grooming.md) |
| `@g-juggernaut` | Alias for `@g-mission`. Unstoppable autonomous loop until a verifiable condition is met | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-juggernaut.md) |
| `@g-kamikaze` | Alias for `@g-mission`. All-in autonomous loop until a verifiable condition is met | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-kamikaze.md) |
| `@g-mission` | Run an autonomous goal-locked loop until a verifiable completion condition is satisfied | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-mission.md) |
| `@g-propose` | One-shot proposal generation: produces a complete proposal package from a short description. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-propose.md) |
| `@g-queue` | Queue follow-up work into a running g-go-code worktree session, to run after the main goal completes | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-queue.md) |
| `@g-report` | Project backlog and status report | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-report.md) |
| `@g-steer` | Steer a running g-go-code worktree session mid-flight without restarting it | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-steer.md) |
| `@g-task-add` | Create a new task. Activates **g-skl-tasks**  CREATE TASK operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-task-add.md) |
| `@g-task-archive` | Archive terminal task history into `.gald3r/archive/` while keeping `TASKS.md` as an active working index. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-task-archive.md) |
| `@g-task-del` | Archive (soft-delete) a task. Activates **g-skl-tasks**  ARCHIVE TASK operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-task-del.md) |
| `@g-task-new` | Create a new task. Activates **g-skl-tasks**  CREATE TASK operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-task-new.md) |
| `@g-task-sync-check` | Validate TASKS.md matches tasks/ files. Activates **g-tasks**  SYNC CHECK operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-task-sync-check.md) |
| `@g-task-upd` | Update task status or fields. Activates **g-skl-tasks**  UPDATE STATUS operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-task-upd.md) |
| `@g-task-update` | Update task status. Activates **g-skl-tasks**  UPDATE STATUS operation. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-task-update.md) |

## UI AND OUTPUT

| Command | Description | Source |
|---------|-------------|--------|
| `@g-theme-edit` | Open the gald3r theme editor | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-theme-edit.md) |
| `@g-workflow` | Score complexity and expand tasks or plan sprints. Activates **g-tasks**  EXPAND or SPRINT PLAN. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-workflow.md) |

## VAULT AND RESEARCH

| Command | Description | Source |
|---------|-------------|--------|
| `@g-issue-sync` | Two-way sync between gald3r tasks and GitHub Issues | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-issue-sync.md) |
| `@g-recon-docs` | Capture a documentation URL into the vault with periodic revisit tracking. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-recon-docs.md) |
| `@g-recon-file` | Capture a local file (PDF, DOCX, XLSX, TXT, MD, CSV, RTF) into the vault knowledge store. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-recon-file.md) |
| `@g-recon-repo` | Capture a GitHub repository into the vault as a structured summary note. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-recon-repo.md) |
| `@g-recon-url` | One-time URL capture into vault `research/articles/`. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-recon-url.md) |
| `@g-recon-yt` | Capture a YouTube video transcript into the vault knowledge store. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-recon-yt.md) |
| `@g-res-apply` | Convert an approved recon report into gald3r artifacts (goals, features, subsystems, tasks). | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-res-apply.md) |
| `@g-res-deep` | Activates `g-skl-res-deep`. Performs a 5-pass deep analysis of any external repository or | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-res-deep.md) |
| `@g-res-review` | Review existing recon reports in `vault/research/recon/` and triage features for adoption. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-res-review.md) |
| `@g-vault-frontmatter-fix` | Retrofit Obsidian frontmatter onto vault notes missing it | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-vault-frontmatter-fix.md) |
| `@g-vault-ingest` | Ingest or update vault content | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-vault-ingest.md) |
| `@g-vault-lint` | Lint the vault | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-vault-lint.md) |
| `@g-vault-process-inbox` | Process the vault raw/ inbox | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-vault-process-inbox.md) |
| `@g-vault-search` | Search the vault | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-vault-search.md) |
| `@g-vault-status` | Show vault status | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-vault-status.md) |

## WORKSPACE COORDINATION

| Command | Description | Source |
|---------|-------------|--------|
| `@g-workspace-export` | Compatibility Alias for `@g-wrkspc-export` | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-workspace-export.md) |
| `@g-workspace-status` | Compatibility Alias for `@g-wrkspc-status` | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-workspace-status.md) |
| `@g-workspace-sync` | Compatibility Alias for `@g-wrkspc-sync` | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-workspace-sync.md) |
| `@g-workspace-validate` | Compatibility Alias for `@g-wrkspc-validate` | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-workspace-validate.md) |
| `@g-wpac-adopt` | Register a child project under this project | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-adopt.md) |
| `@g-wpac-ask` | Send a request to the parent project | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-ask.md) |
| `@g-wpac-claim` | Register a parent project for this project | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-claim.md) |
| `@g-wpac-move` | Transfer files or folders to another project in the topology | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-move.md) |
| `@g-wpac-notify` | Send a freeform FYI notification across project boundaries. | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-notify.md) |
| `@g-wpac-order` | Push a task or directive to child projects | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-order.md) |
| `@g-wpac-promote` | Promote a controlled_member repository to a fully self-managed autonomous_child | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-promote.md) |
| `@g-wpac-read` | Review and action the cross-project INBOX | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-read.md) |
| `@g-wpac-send-to` | Send files, features, specs, ideas, or code to a related project in the ecosystem | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-send-to.md) |
| `@g-wpac-spawn` | Spawn a new gald3r project from this project with full setup and WPAC topology linking | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-spawn.md) |
| `@g-wpac-status` | Show cross-project coordination status | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-status.md) |
| `@g-wpac-sync` | Initiate or respond to a sibling contract sync | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wpac-sync.md) |
| `@g-wrkspc` | Workspace-Control dispatcher | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc.md) |
| `@g-wrkspc-adopt` | Adopt an existing gald3r project into Workspace-Control | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-adopt.md) |
| `@g-wrkspc-export` | Plan a Workspace-Control export dry-run | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-export.md) |
| `@g-wrkspc-init` | Initialize Workspace-Control manifest | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-init.md) |
| `@g-wrkspc-member-add` | Add a Workspace-Control member to the manifest | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-member-add.md) |
| `@g-wrkspc-member-list` | List Workspace-Control manifest members | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-member-list.md) |
| `@g-wrkspc-member-remove` | Remove or retire a Workspace-Control member from the manifest | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-member-remove.md) |
| `@g-wrkspc-spawn` | Spawn a new local Workspace-Control member project | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-spawn.md) |
| `@g-wrkspc-status` | Show Workspace-Control status | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-status.md) |
| `@g-wrkspc-sync` | Plan a Workspace-Control sync dry-run | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-sync.md) |
| `@g-wrkspc-validate` | Validate Workspace-Control manifest and routing metadata | [src](https://github.com/wrm3/gald3r/blob/main/gald3r_template/.gald3r_sys/commands/g-wrkspc-validate.md) |

---
_Last updated: 2026-05-30 (gald3r v1.7.0)_

