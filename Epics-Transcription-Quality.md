# Epic: Transcription Quality (Group B)

Parent issue: #21

## Overview

Improve transcription accuracy at every stage of the audio pipeline: better Whisper inference flags, audio normalization, VAD silence stripping, per-mode vocabulary hints, and multi-model support.

## Stories

| Issue | Title |
|-------|-------|
| #6 | B1 · Whisper quality flags + hallucination stripper |
| #7 | B2 · Audio normalization before Whisper (ffmpeg) |
| #8 | B3 · VAD silence stripping before Whisper |
| #9 | B4 · Per-mode vocabulary → Whisper initial prompt |
| #10 | B5 · Multiple Whisper model sizes + per-mode model selection |

## Parallelism Notes

B1+B2+B3 all touch `transcriber.ts` — run as one session or sequence carefully. B4 and B5 are independent of each other and can run in parallel after B1 merges (B4 needs Mode schema from A1, which is done).

## Session Notes

*Updated by implementation sessions via `/update-wiki`.*
