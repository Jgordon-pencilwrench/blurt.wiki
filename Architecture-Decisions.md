# Architectural Decisions

Lightweight index. Load only the sub-page relevant to your work — do not load all sub-pages at once.

## Decision Areas

| Area | Sub-page | Last updated | Summary |
|------|----------|-------------|---------|
| Prompt assembly & Mode interface | [Prompt Assembly](Architecture-Decisions-Prompt-Assembly) | 2026-03-05 | System/user split, Mode schema, examples injection |

## Adding a new decision

1. Find the relevant sub-page, or create a new one: `Architecture-Decisions-<Area>.md`
2. Append your entry using the template in that sub-page
3. Update the index table above
4. Run `/update-wiki N` — it will push the changes

**Format for new entries (in sub-pages):**
```
### <ID> (YYYY-MM-DD): <decision title>
- **What:** one-line summary
- **Why:** rationale
- **Affected files:** list
- **Issue:** #N
```
