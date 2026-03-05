# Workflow Guide

The complete journey from product idea to merged PR using GitHub Issues, GitHub Wiki, git worktrees, and the Superpowers plugin.

## The Core Idea

All planning, project history, and architectural decisions live outside the git repo — in GitHub Issues and this Wiki. The repo contains only code. This lets multiple parallel AI agent sessions coordinate in real time through GitHub rather than through git branches (which are isolated by design).

## What Lives Where

| Artifact | Location | Why |
|----------|----------|-----|
| Feature requirements, DoD, status | GitHub Issues | Real-time visibility across all parallel sessions |
| Epic overviews | Wiki `Epics-<slug>` pages | Narrative context for multi-story work |
| Architectural decisions | Wiki [Architecture Decisions](Architecture-Decisions) | Project-wide stable reference |
| Session findings, gotchas | Wiki `Features-<slug>` pages + issue comments | Co-located with the work |
| Plan files (technical how-to) | `docs/plans/` — gitignored | Temporary, session-local only |
| Code | Git repo | Code belongs in git |
| Commit → decision traceability | Commit messages reference `#N` | `git log` → issue → full context |

## Issue Structure

**Simple feature** → single GitHub Issue with:
- Description and acceptance criteria (DoD bullets)
- Files likely to be touched
- Parallelism flag (`Safe to run in parallel: yes/no`)
- Dependency block: `Blocked by: #N`

**Complex feature** → parent issue (the epic) with child sub-issues (the stories). The parent has an overview, parallelism guidance, and a link to its `Epics-<slug>` wiki page.

**Labels:**
- `group-A` through `group-G` — which feature group
- `in-progress` — actively being worked on by a session

---

## Step-by-Step Workflow

### Step 1 — Idea to Issues (PO Session)

**Who:** Human + product-owner agent
**Where:** Plain Claude Code session — no worktree, no code

1. Human describes the idea to the agent
2. Agent (using the `product-owner` agent role) asks structured questions: scope, user impact, technical risk, complexity
3. **Simple feature:** Agent produces a single issue description → human runs `/create-epic` → one GitHub Issue created
4. **Complex feature:** Agent produces an epic breakdown — overview plus a list of stories, each with DoD, parallelism flag, and dependency references → human runs `/create-epic` → parent issue + child sub-issues + `Epics-<slug>` wiki page created
5. Human reviews and adjusts issues if needed

Result: GitHub Issues are ready. No code has been touched.

### Step 2 — Start an Implementation Session

**Who:** Human starts the session; agent handles the rest
**Where:** New worktree session via `superpowers:using-git-worktrees`

The human starts a worktree session and gives one of these instructions:

- *"Implement issue #N"* — agent works on that specific issue
- *"Pick the next available issue from epic #N and implement it"* — agent selects

**What the agent does:**

1. **Selects the issue** — either the one specified, or by running `/pick-issue` internally to find the next unblocked, unclaimed issue
2. **Presents its selection** — shows the issue title, overview, acceptance criteria, and files likely touched, then asks: *"Ready to begin? I'll claim this issue and start."*
3. **Human approves** — agent runs `/claim-issue N`: adds `in-progress` label, comments on the issue, checks what else is in-progress
4. **Implementation begins** — the Superpowers plugin takes over:
   - `brainstorming` — refines the approach before any code
   - `writing-plans` — breaks work into tasks, writes plan to `docs/plans/` (gitignored, never committed — the GH issue body is the requirements source, the plan file is the technical how-to for this session only)
   - `subagent-driven-development` — dispatches subagents per task with spec + code quality review gates
   - `test-driven-development` — RED-GREEN-REFACTOR per task
5. **During implementation** — when the agent makes an architectural decision or hits a notable constraint, it runs `/update-wiki N` to record it and posts a comment on the issue (visible to other sessions immediately)

### Step 3 — Finishing

**Who:** Human tells the agent to finish; agent handles everything
**Where:** Same worktree session

Human says: *"Finish this up"* (or similar). Agent runs `/finish-feature N`, which:

1. Verifies tests pass — stops if they don't
2. Runs `/update-wiki N` with final status (`pr-open`) and a summary of what was built — **the agent writes this, no action needed from the human**
3. Pushes the branch and creates the PR with `Closes #N` in the description
4. Posts a closing comment on the issue with the PR link
5. **Keeps the worktree** — it stays alive through the PR review window in case changes are requested

### Step 4 — Review and Merge

**Who:** Human (review); agent if changes needed
**Where:** GitHub PR + existing worktree

1. Human reviews the PR normally
2. If the reviewer requests changes: return to the same worktree session (it's still there), make the fixes, push — the PR updates automatically
3. Other parallel sessions can see the `in-progress` label — they won't claim this issue
4. On merge: issue auto-closes; the wiki page and issue comments remain as the permanent record
5. **After merge:** human runs the `clean_gone` skill to remove the merged branch and its worktree — this is intentionally manual, typically done in a batch after several PRs have merged

### Step 5 — Loop

- New sessions start from updated `main`
- Agent reads [Architecture Decisions](Architecture-Decisions) before touching any code
- `/pick-issue` shows what's available and unblocked
- Back to Step 2

---

## Parallel Sessions

- Multiple sessions can run simultaneously on different issues
- Human starts each session manually — you are the coordination layer, not automation
- Typical load: 2–3 concurrent sessions; 5 is the practical maximum
- Sessions cannot see each other's uncommitted file changes, but **can** see issue comments and wiki updates in real time — this is the primary coordination mechanism

---

## Project-Level Commands

These are used by the agent internally during sessions. The human rarely needs to invoke them directly.

| Command | Purpose |
|---------|---------|
| `/create-epic` | After PO session — creates parent issue + sub-issues + wiki page |
| `/pick-issue` | Lists unblocked, unclaimed open issues (agent uses this to select work) |
| `/claim-issue N` | Claims issue: adds label, comments, loads context |
| `/update-wiki N` | Records findings, decisions, gotchas to the feature's wiki page |
| `/finish-feature N` | PR-only finish: tests → wiki update → PR with Closes #N → worktree kept for review window |

## Project-Level Agents

| Agent | Purpose |
|-------|---------|
| `product-owner` | Discovery and epic breakdown — idea to structured issue list |

---

## Tips

**Commit messages should reference issue numbers.** `feat: add preamble stripper (#5)` means `git log` traces directly to the issue with full context.

**The `in-progress` label is your coordination signal.** Before picking an issue, the agent always checks what's already claimed.

**Dependency checking:** Before starting an issue with `Blocked by: #N`, verify the dependency is closed: `gh issue view N --json state -q .state`.

**Architecture decisions are indexed, not inlined.** The [Architecture Decisions](Architecture-Decisions) page is a lightweight index. Load only the sub-page relevant to your work — this keeps agent context windows manageable.
