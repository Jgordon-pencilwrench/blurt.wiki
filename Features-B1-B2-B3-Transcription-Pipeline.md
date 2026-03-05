# Feature: B1+B2+B3 Transcription Pipeline
Issues: #6, #7, #8

---

## Session update — 2026-03-05
**Branch:** worktree-Session
**Decisions made:**
- B2 (loudnorm) and B3 (silenceremove) combined into a single ffmpeg pass to minimize latency — normalization runs first so the -50dB silence threshold is evaluated against consistent audio levels
- Used `ffmpeg-static` npm package (in `dependencies`) with `asarUnpack` in electron-builder.yml rather than bundling ffmpeg in `bin/` — simpler and keeps the packaging model consistent
- Removed `@types/ffmpeg-static` after install — it is a redundant stub; `ffmpeg-static@5.x` ships its own types
- Added null guard on `ffmpegPath` before use — `ffmpeg-static` returns `string | null`; if null, `preprocessAudio` rejects with a clear error rather than crashing `execFile`
- Whisper timeout increased from 30s to 60s to account for added ffmpeg preprocessing time
- On whisper-cli failure, preprocessed wav and original wav are both cleaned up (try/catch) to prevent temp file leaks
**Gotchas:**
- IDE (LSP) showed stale TS2339 diagnostics after adding exports to transcriber.ts — `yarn build` confirmed no real errors; diagnostics resolved on rebuild
- `vi.resetModules()` is required inside individual `Transcriber` describe-block tests because module mocks for `ffmpeg-static` and `fs` need re-evaluation after each module reset
**Files changed:**
- `src/main/transcriber.ts` — all implementation changes (preprocessAudio, stripHallucinations, updated transcribe(), whisper quality flags)
- `src/main/transcriber.test.ts` — full test suite rewrite for transcriber (17 tests across 3 describe blocks)
- `package.json` — added `ffmpeg-static` to dependencies
- `yarn.lock` — updated
- `electron-builder.yml` — added `asarUnpack` for ffmpeg-static
**For dependent sessions:**
- B4 and B5 can proceed once this merges. B4 needs Mode schema (done in A1). B5 is independent.
