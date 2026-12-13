# Vertex transcription

Use Python 3.11+, ffmpeg, ffprobe and an authenticated Google Cloud CLI.
The runner uploads audio to Google and uses paid quota. Use the existing
account. Never expose tokens, read secret shell files, create keys, switch
accounts, enable services or change billing.

## Model for new runs

Last verified 2026-12-13T21:32:00Z. [Gemini Transcribe 1](https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1)
is GA. Use `gemini-transcribe-1` in `eu` or `us` with the appropriate
[multi-region endpoint](https://docs.cloud.google.com/gemini/platform/resources/locations).
It does not support `global`.

If the UTC check is missing or older than 72 hours, search Google's official
model catalog and release notes for the newest file transcription model
supporting word timestamps and speaker labels. Verify its release date, stage,
regions and request format. Update this record, source link, command and UTC
check in the skill source, even if only the check time changed. Adapt discovery
and tests if needed. If verification fails, disclose it and keep the last
verified record unchanged. Respect explicit choices and existing run pins.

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
  --model gemini-transcribe-1 --location eu --episode-workers 2 --request-workers 1
```

Only when both US and EU processing are authorized, add `--regional-failover`
to the command above. Capacity and unspecified 429s cool down that region
while the other can serve the retry. Explicit quota, rate limits and server
waits stay shared. Check the region sequence in each request audit.
Keep the same three-attempt budget and never replay uncertain requests.

With `--model auto` the runner pins a catalog choice for the selected location. Use verbatim transcription and automatic language detection.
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
