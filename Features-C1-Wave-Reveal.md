# Feature: C1 · Wave-reveal streaming animation + shimmer finalization
Issue: #11

---

## Session update — 2026-03-05
**Branch:** worktree-cdmx-rain
**Decisions made:**
- Shimmer scoped to `#output-text` only (not `body`) — overlay shell stays visually stable during finalization
- Used `#status-label` inner span to decouple text updates from the `.waiting-cursor` sibling (setting `textContent` on the parent destroys child nodes)
- `_shimmerTimer` stored at module level so `streaming` and `error` handlers can cancel it if state changes mid-shimmer
- `_outputEl` cached per streaming session to avoid repeated `getElementById` on every token
- Large chunk fast-path: tokens with >5 words skip per-char animation (prevents queue buildup on fast LLM responses)
**Gotchas:**
- `textContent` assignment on a parent element destroys all child nodes — cursor span must be a sibling of the text node, not a child of the target element
- `.waiting-cursor` sits inside `.status-text` which has `fade-pulse` animation — double-modulation is acceptable visually but worth noting
- Pre-existing LSP errors (`window.electronAPI` type gap, `ScriptProcessorNode` deprecation) appear as stale IDE diagnostics after file edits; `yarn tsc --noEmit` is always clean
**Files changed:**
- `src/overlay/overlay.css`
- `src/overlay/overlay.js`
- `src/overlay/index.html`
**For dependent sessions:**
- none — Group C has no dependents
