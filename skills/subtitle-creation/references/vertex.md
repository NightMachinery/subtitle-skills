# Vertex transcription

Use Python 3.11+, ffmpeg, ffprobe and an authenticated Google Cloud CLI.
The runner uploads audio to Google and uses paid quota. Use the existing
account. Never expose tokens, read secret shell files, create keys, switch
accounts, enable services or change billing.

## Run

Select the project in order of precedence: `--project` for the user's choice,
`SUBTITLE_GCP_PROJECT`, then `[vertex] project` in
`~/.config/subtitle-creation/config.toml` (override via `--config` or
`SUBTITLE_CONFIG`). If none is selected, ask before making API calls.

From the skill directory, pass explicit paths and share one request pool
across files. Limit initial concurrency to four requests across all workers.
Use an inexpensive worker for mechanical runs when delegation is authorized.

```sh
python3 scripts/transcribe.py "episode1.mp4" "episode2.mp4" \
  --episode-workers 2 --request-workers 2
```

The runner discovers and pins Gemini Transcribe with word timing and
speaker labels. Use verbatim transcription and automatic language detection.
Honor explicit `--model`, `--location` and `--language` settings. Check official
documentation for schema changes. Never silently substitute a model.

For a confirmed language, pass `--output-language TAG`. Otherwise exit 2
(`needs_language`) means to inspect cached `words.json` or `cues.json` and
detected language metadata, then repeat with `--format-only --output-language TAG`.
Container tags alone are insufficient. Keep the generated metadata sidecar.
Exit 0 means completed or skipped, exit 1 means failure.

## Resume and review

- Reuse the command and cache. Use `--format-only` for offline rendering.
  Existing valid outputs are skipped. Use `--overwrite` only when requested.
- Let the shared pool handle bounded retries and cooldowns. After repeated
  throttling resume with one request worker. Inspect sanitized request audits
  and inflight markers before retrying. Stop on authentication failure or
  uncertain outcomes. Never evade limits by switching models or accounts.
- Inspect review flags, including inferred onsets and `shared_boundary_point`.
  Unresolved word timing or empty transcripts stop queued requests. Keep
  raw evidence and follow the [validation rules](../../../docs/validation.md)
  for bounded rechecks and reviewed overlays. Never invent endpoints,
  generate overlays automatically or omit fillers without explicit permission.
  For empty sections, check digital silence, then use full native listening
  when available. Record [review evidence](../../../docs/validation.md#explicit-reviewed-non-speech-sections)
  only for confirmed non-speech. Keep ambiguous gaps open.
- If wording remains unclear, use the [independent audio review](audio-second-opinion.md).
  Its transcript cannot establish timestamps.
- For cost estimates use returned usage counters and current official prices.
  Include paid retries and tests. Label estimates unless verified against billing.
