# UC-1: Agent Task Orchestration

**Label:** [`uc:task-orchestration`](https://github.com/kiwifs/kiwifs/labels/uc%3Atask-orchestration)

## Thesis

OpenAI's [Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/) turns Linear into a control plane for coding agents — every open issue gets an agent, agents run continuously, humans review results. KiwiFS already has the markdown-native primitives to be that control plane *without requiring an external issue tracker*. The goal: a workspace where humans file tasks as markdown, agents pick them up and work on them, and progress is tracked in the same filesystem.

## What Already Exists

KiwiFS has remarkably strong alignment with the Symphony model:

| Symphony concept | KiwiFS equivalent | Location |
|-----------------|-------------------|----------|
| Issue tracker (Linear) | Markdown files with `workflow` + `state` frontmatter | `internal/workflow/` |
| Issue states | Workflow state machine (`.kiwi/workflows/*.json`) with states, transitions, WIP limits | `internal/workflow/workflow.go` |
| Kanban board | Full Kanban UI + inline `` ```kiwi-kanban `` blocks, blocked-by deps shown | `ui/src/components/KiwiKanban.tsx` |
| Task assignment | Claims system with path-level leases and TTL auto-expiry | `internal/claims/` |
| Per-issue workspace | Drafts system (git-branch-based isolation) | `internal/draft/` |
| Agent tools | 65 MCP tools including `kiwi_task_create`, `kiwi_task_progress`, `kiwi_eligible`, `kiwi_workflow_advance`, `kiwi_claim`, `kiwi_draft_*` | `internal/mcpserver/` |
| `WORKFLOW.md` | `.kiwi/rules.md` exportable to Cursor/Claude Code/AGENTS.md | `cmd/rules.go` |
| Task metadata | YAML frontmatter with full schema: `assignee`, `priority`, `blocked_by`, `parent`, `artifacts`, `labels`, `due`, `effort` | Every `.md` file |
| Checklists / subtasks | GFM `- [ ]` checklists | Editor slash commands |
| Task decomposition | `kiwi_task_create` with `parent` frontmatter for child tasks | `internal/mcpserver/task_tools.go` |
| Blocked-by dependency graph | `blocked_by` frontmatter + `kiwi_eligible` returns only unblocked/unclaimed tasks | `internal/mcpserver/mcpserver.go` |
| Claim TTL / stall detection | Claims have `expires_at` with time-based auto-release | `internal/claims/store.go` |
| Artifact linking | `artifacts` frontmatter array on tasks | `internal/mcpserver/task_tools.go` |
| Progress reporting | `kiwi_task_progress` appends timestamped progress sections to task pages | `internal/mcpserver/task_tools.go` |
| Multi-agent concurrency | `wip_limit` per state in workflow JSON | `internal/workflow/workflow.go` |
| Observability | Analytics, audit log, SSE events, execution traces | `internal/api/` |
| Changes feed | Long-polling `GET /api/kiwi/changes` for real-time updates | `internal/api/handlers_changes.go` |
| Webhooks on transitions | Event-type-filtered webhooks with HMAC signing and retry | `internal/webhooks/` |
| Orchestrator protocol | `WORKFLOW.md` template documents full polling→claim→work→advance loop | `internal/workspace/templates/tasks/` |

## Industry Comparison

| Tool | Approach | Strengths | Weaknesses vs. KiwiFS |
|------|----------|-----------|----------------------|
| [Symphony](https://github.com/openai/symphony) (OpenAI) | Polls Linear, dispatches Codex agents, per-issue git worktrees | Battle-tested at OpenAI, SPEC.md is language-agnostic | Requires Linear ($), external to the codebase, no built-in search/query |
| [Better Symphony](https://github.com/frederik-jacques/better-symphony) | Multi-tracker (Linear, GitHub Issues, GitHub PRs), Claude Code agents | GitHub Issues support, PR review workflows | Still depends on external trackers |
| [Syner](https://github.com/synerops/syner) | Markdown notes as agent context, skill-based routing | Markdown-native, skill system | No structured workflow/kanban, more of a routing layer |
| Linear / GitHub Issues | SaaS issue trackers | Rich UI, established ecosystem | Not markdown-native, not self-hosted, vendor lock-in |

**KiwiFS's unique positioning:** The only tool where the task tracker, the knowledge base, and the agent workspace are the same filesystem.

## What's Missing

| Gap | What Symphony has | What KiwiFS needs |
|-----|-------------------|-------------------|
| Orchestrator daemon | Polls Linear every 30s, dispatches agents | `kiwifs orchestrate` command that polls workflow boards and spawns agent sessions |
| Agent runner protocol | Codex app-server JSON-RPC | Integration with Codex app-server, Claude Code, or Cursor SDK |
| Auto-retry / escalation | Exponential backoff, stall timeouts | Retry queue with configurable backoff when claim expires without progress |

## Proposed Milestones

1. ~~**Task primitives**~~ ✅ — Standardized task frontmatter schema shipped. Default `.kiwi/workflows/tasks.json` and templates with `blocked_by`, `parent`, `artifacts`, `priority`, `effort`.
2. ~~**Dependency-aware board**~~ ✅ — Kanban UI shows blocked tasks. `kiwi_eligible` returns only unblocked/unclaimed tasks ranked by priority.
3. ~~**Claim TTL**~~ ✅ — Claims have `expires_at`. Expired claims auto-release for other agents.
4. **`kiwifs orchestrate`** — Long-running daemon: poll workflow board → dispatch agents → monitor progress → restart stalled sessions → advance workflow state.
5. ~~**Agent progress protocol**~~ ✅ — `kiwi_task_progress` MCP tool appends timestamped progress sections.
6. ~~**Sub-task decomposition**~~ ✅ — `kiwi_task_create` supports `parent` frontmatter for child tasks.

## Good First Issues

See the [Good First Issues](Good-First-Issues) page for issues tagged `uc:task-orchestration`.
