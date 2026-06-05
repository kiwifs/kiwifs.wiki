# UC-2: Team Wiki

**Label:** [`uc:team-wiki`](https://github.com/kiwifs/kiwifs/labels/uc%3Ateam-wiki)

## Thesis

KiwiFS already functions as a team wiki — wiki links, backlinks, graph view, comments, sharing, multi-space, git history. The gap vs. Outline/Confluence is around collaboration UX, discoverability, and plugging into agent workflows so that new team members (human or AI) can onboard by querying the wiki.

## What Already Exists

| Feature | Status | Location |
|---------|--------|----------|
| Wiki links `[[page]]` + backlinks | ✅ | `internal/links/` |
| Knowledge graph (2D + 3D) | ✅ | `ui/src/components/KiwiGraph.tsx` |
| Inline comments anchored to text | ✅ | `internal/comments/` |
| Password-protected share links | ✅ | `internal/api/handlers_share.go` |
| Multi-space (isolated workspaces) | ✅ | `internal/spaces/` |
| Templates (`.kiwi/templates/`) | ✅ | `cmd/init.go` |
| Team wiki onboarding template | ✅ | `internal/workspace/templates/wiki/` (welcome, how-we-work, architecture, onboarding, decisions, processes) |
| Git blame, diff, version history | ✅ | `ui/src/components/KiwiHistory.tsx` |
| WYSIWYG + source editing | ✅ | `ui/src/components/KiwiEditor.tsx` |
| Slash commands, ToC, tags | ✅ | `ui/src/components/editor/` |
| SSE live updates | ✅ | `internal/api/handlers_events.go` |
| Star, pin, recent pages | ✅ | Client-side localStorage |
| Content health (stale, orphan, broken links) | ✅ | `internal/janitor/` |
| MCP tools for agents | ✅ | `internal/mcpserver/` (65 tools) |
| Rules export to Cursor/Claude Code | ✅ | `cmd/rules.go` |
| Cursor team-wiki skill export | ✅ | `cmd/rules.go` (skill format) |
| Page watch + webhook notification | ✅ | Watch/unwatch UI + webhook dispatch on changes |
| Page ordering (drag-and-drop) | ✅ | `order` frontmatter + `ui/src/lib/treeReorder.ts` + `treeOrderPersistence.ts` |
| Search suggestions ("did you mean") | ✅ | `internal/search/suggest.go` (fuzzy edit-distance matching) |
| Page status badges | ✅ | `statusBadge` rendering in `KiwiPage.tsx` from frontmatter |
| Confluence import (hierarchy + macros + attachments) | ✅ | `internal/importer/confluence_api.go` (page tree by stable ID), `confluence_macros.go` (63 macros), attachment import |
| ETag-based conflict detection | ✅ | `internal/api/handlers_file.go`, `internal/versioning/git.go` |
| Changes feed (long-polling) | ✅ | `internal/api/handlers_changes.go` |

## Industry Comparison

| Feature | Confluence | Outline | Wiki.js | KiwiFS |
|---------|-----------|---------|---------|--------|
| Real-time co-editing | ✅ | ✅ (CRDT) | ❌ | ❌ |
| Markdown-native | ❌ | ✅ | ✅ | ✅ (source of truth) |
| Search quality | Good | Good | Good | Excellent (FTS5 + vector + DQL) |
| API surface | REST | REST | GraphQL | REST + MCP + NFS + S3 + WebDAV |
| Self-hosted | ✅ (paid) | ✅ (BSL) | ✅ (AGPL) | ✅ (BSL → Apache) |
| Git versioning | ❌ | ❌ | Optional | Native (every write) |
| Agent integration | ❌ | ❌ | ❌ | ✅ (65 MCP tools) |
| Graph / backlinks | Minimal | ❌ | ❌ | Full (2D/3D, communities) |
| Spaces | ✅ | ✅ (collections) | ❌ | ✅ |
| Comments | ✅ | ✅ | ❌ | ✅ (inline, anchored) |
| Page watch + notify | ✅ | ✅ | ❌ | ✅ (watch + webhook) |
| Page ordering | ✅ | ✅ | ❌ | ✅ (drag-and-drop + frontmatter) |
| Search suggestions | ✅ | ❌ | ❌ | ✅ (edit-distance fuzzy) |

**KiwiFS's unique positioning:** The only wiki natively accessible to AI agents. A new team member — human or agent — can `kiwifs connect <workspace>` and immediately search, read, and query the entire knowledge base via MCP.

## What's Missing

| Gap | Why it matters |
|-----|---------------|
| Real-time co-editing | Outline's killer feature. Without OT/CRDT, concurrent edits on the same page conflict. |
| RBAC permissions | Teams need viewer/editor/admin roles per space. (Planned for v0.5) |
| IDE integration | `kiwifs connect` works for MCP, but an inline wiki reader in Cursor/VSCode would be powerful. |

## Proposed Milestones

1. ~~**Onboarding template**~~ ✅ — Team wiki template shipped with welcome, how-we-work, architecture, onboarding, decisions, processes.
2. ~~**Watch & notify**~~ ✅ — Page watch/unwatch UI with webhook notification on changes.
3. ~~**Page ordering**~~ ✅ — `order` frontmatter + drag-and-drop in tree with persistence.
4. **RBAC (v0.5)** — Casbin-based roles: viewer, editor, admin per space. JWT/OIDC identity.
5. **Conflict-aware editing** — Three-way merge UI on top of existing ETag conflict detection.
6. **Cursor/VSCode wiki panel** — An extension that surfaces wiki search inline in the IDE.

## Good First Issues

See the [Good First Issues](Good-First-Issues) page for issues tagged `uc:team-wiki`.
