# Architecture: Prompt Assembly & Mode Interface

[← Back to Architecture Decisions](Architecture-Decisions)

## Overview

Covers the `Mode` interface shape, how LLM prompts are assembled, and decisions about the system/user slot split.

---

## Reference: Mode interface (`src/main/modes.ts`)

```typescript
export interface Mode {
  id: string
  name: string
  prompt: string
  hotkey: string | null
  examples?: Array<{ input: string; output: string }>
}
```

`examples` are injected into the LLM prompt via `buildUserMessage()` in `summarizer.ts` as verbatim input/output pairs in the "EXAMPLES OF CORRECT BEHAVIOR" block.

## Reference: Prompt assembly (`src/main/summarizer.ts`)

Every LLM call uses a system/user split:

- **System slot:** Minimal generic instruction only ("You are a text reformatting function...")
- **User slot:** Assembled by `buildUserMessage()` — INSTRUCTIONS / language declaration / EXAMPLES / SYSTEM CONTEXT (time, tz, locale) / USER MESSAGE

Fine-tuned models respond better to instructions in the user turn — this is why the system slot stays minimal.

---

## Decision Log

### A1 (2026-03-05): SuperWhisper prompt structure adopted

- **What:** Replaced Blurt's original mode prompts with SuperWhisper's verbatim prompts; adopted SW's system/user split structure
- **Why:** SW prompts are production-tested with fine-tuned offline models; the system/user split better suits instruction-following in those models
- **Details:**
  - Replaced four basic Blurt prompts with SuperWhisper's verbatim prompts
  - Added two new modes: Email and Meeting (verbatim SW)
  - Agent and Dev Note use SW structural technique applied to Blurt-specific content
  - Removed `/no_think` prefix from chatml system slot (was Qwen-specific, not in SW approach)
  - `summarize()` now accepts `Mode` (not a raw prompt string) to enable examples injection
  - `language` parameter in `buildUserMessage()` defaults to `'English'`; Mode has no language field yet — wiring point is `formatPrompt()` in `summarizer.ts` when a future task adds language to Mode
- **Affected files:** `src/main/modes.ts`, `src/main/summarizer.ts`
- **Issue:** (pre-issue-system)
