---
name: incremental-dubbing-update
description: Incrementally update only changed subtitle windows, add languages, or remix separated audio stems without re-billing unchanged audio.
---

# Incremental Dubbing Update & Stem Remix

1. Connect `/mcp/dubbing` and call `creative_projects_context` to inspect existing `dub_versions`, saved audio artifacts, and separated stems.
2. **Updating Subtitles or Adding Languages** (including projects bootstrapped via zero-SRT direct dubbing):
   - Create a derived version via `dub_version_create` passing `baseVersionId` so unchanged window boundaries remain anchored. If it returns `preparationQuote`, obtain budget approval and submit that quote through `dub_generate`; do not silently approve paid source-track separation. Then wait for preparation jobs to finish.
   - Edit only the modified target lines with `dub_translations_save` (respecting `expectedRevision`), or shorten fast cues (`>1.15x` CPS) using `dub_condense`.
   - Call `dub_diff` and `dub_quote` (up to 3 languages). Explain which windows are **0-credit cache hits** and which windows will be regenerated, plus the maximum reserved credits.
   - Submit `dub_generate` only after user budget approval. Successful per-language windows automatically trigger independent free MP4/WAV/SRT assembly (one language failing never blocks other completed languages).
3. **Remixing Background Stems at Zero AI Cost**:
   - Call `creative_exports_create` with `versionId`, `languages`, and `stemMix: [{ stemId, gainDb, muted }]` to adjust BGM/SFX/ambience levels (`-30` to `+12 dB`) or mute specific stems and re-export MP4/WAV without regenerating dialogue.
4. Save updated MP4/WAV/MP3/SRT and manifest to the user's workspace and return the version/run IDs and deep link.

Discover exact tool schemas at runtime. Never log tokens or signed URLs.
