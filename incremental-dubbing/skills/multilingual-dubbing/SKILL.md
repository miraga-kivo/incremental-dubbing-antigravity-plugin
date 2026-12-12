---
name: multilingual-dubbing
description: Create multilingual video dubs using Audio Create 1.5 zero-SRT direct video dubbing, up-to-6-track stem separation, or reviewed SRT workflows.
---

# Multilingual Video Dubbing (Audio Create 1.5)

1. Connect `/mcp/dubbing`. Call `creative_account_get` to inspect the catalog, balance, and reservations. Reuse an existing project via `creative_projects_list` / `creative_projects_context`, or create one (`sampleKind: dubbing` clones the starter tutorial).
2. Upload the source spoken video (4â€“360s, MP4/MOV with audio) via `creative_assets_prepare` + `scripts/upload-batch.mjs` + `creative_assets_complete`, or `creative_assets_import_url`. Poll inspection before quoting.
3. Choose the best entry path for the user:
   - **Zero-SRT Direct Video Dubbing (Fastest)**: When the user has a video without SRT subtitles, call `dub_quote` with `directSourceAssetId`, `languages` (up to 3), `dialogueEnhancement`, and optional `glossary`. Submitting `dub_generate` produces the dubbed MP4 + audio AND automatically persists `subtitles_source.srt` & `subtitles.srt` as a `dub_versions` v1 baseline for future incremental edits!
   - **Explicit Multi-Track Stem Separation (up to 6 tracks)**: When the user wants isolated vocals, BGM, SFX, or ambience for fine mixing, call `dub_quote` with `separateSourceAssetId` and optional `trackPrompt`.
   - **Reviewed-SRT Anchored Pipeline**: When the user supplies a reviewed SRT, call `dub_version_create`. If it returns `preparationQuote`, present its per-second/per-output-track ceiling, obtain budget approval, and submit that quote through `dub_generate` before waiting for source preparation. To refresh an expired preparation quote, use `dub_quote` with `prepareVersionId`. Saved source tracks are reused without another model charge. Then save/review translations (`dub_translations_save`, `dub_translate`, `dub_condense`), call `dub_diff` and `dub_quote`.
4. Always present the exact quote (actual upstream task, target languages, original provider duration including voice guides, output-track ceiling, free reused windows, maximum credits) and submit `dub_generate` only after user approval. Video dubbing has a different tariff from ordinary audio generation. Track separation is billed per output track. Reuse the same `idempotencyKey` on retries.
5. Poll `creative_jobs_get`. Export final MP4/WAV/MP3/SRT (with optional `stemMix` gain/mute overrides) via `creative_exports_create`, save files + manifest into the user's workspace, and return the project deep link.

Discover exact tool schemas at runtime. Keep tokens and signed URLs out of terminal output and the read-only plugin directory.
