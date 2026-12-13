---
name: subtitle-creation
description: Create synchronized subtitles using native audio listening or Gemini Transcribe on Vertex AI. Preserve the original language and add English unless opted out.
---

# Subtitle creation

Process only the requested media. Protect existing subtitles and leave the
media unchanged unless the user asks for replacement or embedding. Keep
audio, transcripts, checkpoints and account details outside public repositories.

Write `<media-stem>.<language-tag>.srt` beside each source. Confirm the spoken
language from the recording or transcript. Ask if it remains ambiguous.
Keep the original track and add English for non-English audio unless opted out.
Add other languages only on request.

For long runs, report progress regularly for each video in minutes reviewed
against total duration. Say which tracks are ready to test and flag stalls
or failures promptly.

## Choose a transcription method

Honor the requested method. Otherwise prefer native listening when the model
can hear audio. Verify a short clip reaches the model before processing the
full recording. Never infer dialogue from metadata or claim to hear unavailable audio.

### Native listening

- Extract overlapping mono clips of about ten seconds at normal speed.
  Record each clip's absolute start and save reviewed cues incrementally.
- Time both ends of each line against the original audio. Merge duplicates
  across clip boundaries. Avoid estimating duration from text length.
- Replay unclear lines with context before consulting prior guesses. Use a
  waveform or spectrogram to locate ambiguous boundaries. Flag uncertainty.
- On resume, verify the source and continue from the last saved interval.

### Vertex

Read the [Vertex workflow](references/vertex.md) before uploading audio or
spending quota. For new runs, check the model record there and refresh it
if older than 72 hours. Reuse the same project, model and checkpoints on resume.
Keep raw responses intact. Never replay requests with unknown outcomes.
When native listening is available, review flagged clips locally before paid
rechecks. Listen before reading suggested wording, then compare and check
timing against the source. Record corrections separately. Continue independent
sections while tracking gaps. Verify every gap before delivery.

For ordered batches, use the [queue contract](../../docs/batch.md) and
[review workflow](references/batch-review.md).

## Translate and verify

1. Check the original track before translating. Replay opening, middle and
   ending dialogue, clip boundaries and flagged passages against the audio.
   Check for missing speech, drift and premature cue endings. Replay
   rapid exchanges and verify each reply precedes the next follow-up.
2. Use [subtitle-translation](../subtitle-translation/SKILL.md) on the verified
   original SRT. Propagate later corrections to all target tracks. Preserve
   reviewed edits when rebuilding from cache.
3. Parse each SRT with ffprobe. Verify ordered, positive, nonoverlapping
   intervals within the media, readable lines, at most two lines per cue,
   and identical cue IDs and timestamp lines across languages.
4. Report paths, coverage, skipped or failed files and unresolved issues.
   For Vertex, include the selected model and preview status.
