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

### Step 2 — Pick a Feature to Implement

**Who:** Human  
**Where:** Reviewing GitHub Issues

1. Human reviews open issues — check labels, dependency status, what's `in-progress`
2. Human picks an issue (or an epic to draw from) and decides to start a session
3. Human starts a new worktree session using `superpowers:using-git-worktrees`
4. Human tells the session: *"implement issue #N"* or *"look at the open issues for epic #N and pick the next unblocked one"*

### Step 3 — Claim and Orient (Session Start)

**Who:** Implementation session  
**Where:** Worktree on a feature branch

Human asks the session to run `/claim-issue N`, which:
- Adds the `in-progress` label to the issue
- Posts a comment: "Claimed on branch `<branch-name>`"
- Fetches the issue body and any linked wiki pages as the working brief
- Checks `gh issue list --label in-progress` so the session knows what else is running

### Step 4 — Implementation (Superpowers Session)

**Who:** Implementation session using the Superpowers plugin  
**Where:** Worktree

The Superpowers plugin drives the implementation workflow:
- `brainstorming` — refines the approach before any code
- `writing-plans` — breaks work into tasks, writes plan to `docs/plans/` (gitignored, session-local)
- `subagent-driven-development` — dispatches subagents per task with spec + code quality review gates
- `test-driven-development` — RED-GREEN-REFACTOR per task

**The GH issue body is the source of business requirements.**  
**The plan file is the technical how-to** — it never gets committed.

During implementation, when the session makes an architectural decision or hits a notable constraint, it:
1. Posts a comment on the issue (immediately visible to other sessions)
2. Runs `/update-wiki N` to record it in the `Features-<slug>` wiki page

### Step 5 — Finishing

**Who:** Human tells the session to finish  
**Where:** Worktree

Human asks the session to run `/finish-feature N`, which:
1. Wraps `superpowers:finishing-a-development-branch`
2. Forces **Option 2 (PR only)** — no local merges on this project
3. Ensures `Closes #N` is in the PR description (issue auto-closes when PR merges)
4. Does a final `/update-wiki N` with status: `pr-open`
5. Posts a closing comment on the issue summarising what was built

### Step 6 — Review and Merge

**Who:** Human  
**Where:** GitHub PR

1. Human reviews the PR
2. Other parallel sessions can see the `in-progress` label — they won't claim this issue
3. On merge: issue auto-closes, knowledge is now in `main` for all future sessions

### Step 7 — Next Session

The loop closes:
- New session starts from updated `main`
- Reads [Architecture Decisions](Architecture-Decisions) — contains any decisions the previous session made
- `/pick-issue` shows what's available and unblocked
- Back to Step 2

---

## Parallel Sessions

- Multiple sessions can run simultaneously on different issues
- Human starts each session manually — you are the coordination layer, not automation
- Typical load: 2–3 concurrent sessions; 5 is the practical maximum
- Sessions cannot see each other's uncommitted file changes, but **can** see issue comments and wiki updates in real time — this is the primary coordination mechanism
- No automated issue picking — the human decides what runs in parallel

---

## Project-Level Commands

These slash commands are available in every session:

| Command | When to use |
|---------|-------------|
| `/create-epic` | After PO session — creates parent issue + sub-issues + wiki page |
| `/pick-issue` | To see unblocked, unclaimed open issues |
| `/claim-issue N` | To claim an issue and load its context |
| `/update-wiki N` | To record findings, decisions, gotchas mid-session |
| `/finish-feature N` | To create the PR, close the issue, do final wiki update |

## Project-Level Agents

| Agent | Purpose |
|-------|---------|
| `product-owner` | Discovery and epic breakdown — idea to structured issue list |

---

## Tips

**Commit messages should reference issue numbers.** `feat: add preamble stripper (#5)` means `git log` traces directly to the issue with full context. You don't need to duplicate rationale in the commit — the issue has it.

**Wiki pages are session notes, not documentation.** Keep them terse and structured. Future sessions (human or agent) need to extract signal quickly. Use the mandated template in `/update-wiki`.

**The `in-progress` label is your coordination signal.** Before picking an issue, always check what's already claimed.

**Dependency checking:** Before starting an issue that says `Blocked by: #N`, verify: `gh issue view N --json state -q .state`. If it's not `closed`, pick something else.
