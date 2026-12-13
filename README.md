# Subtitle Skills

Two reusable agent skills for creating and translating synchronized subtitles:

- `subtitle-creation` transcribes audio through native listening or Gemini Transcribe on Vertex AI, preserves its original language, and adds English for non-English audio unless the user opts out.
- `subtitle-translation` translates existing SRT cue text with the latest available Sol at low reasoning effort. It preserves the source file, cue IDs, and timestamp lines. Other target languages are opt-in.

All executable helpers and language tips live in this repository. No API keys,
account credentials, media, transcripts, real project configuration, or billing
records belong here.

## Install

Clone the repository into your skills source directory, then link the two skill
folders into the skill directory used by your agent. For example, from the
repository root:

```sh
command mkdir -p "$HOME/.agents/skills"
command ln -s "$PWD/skills/subtitle-creation" "$HOME/.agents/skills/subtitle-creation"
command ln -s "$PWD/skills/subtitle-translation" "$HOME/.agents/skills/subtitle-translation"
```

## Use

Ask your agent to use `$subtitle-creation` on a media file. It prefers native
audio listening and saves the original language plus English when needed.
Request Vertex explicitly to use cloud transcription. For an existing SRT,
use `$subtitle-translation` and name the target language.

Native listening needs audio input in the agent runtime and ffmpeg/ffprobe.
The [Vertex workflow](skills/subtitle-creation/references/vertex.md) also
includes a 72-hour model check for new runs. It needs Python 3.11+, an authenticated Google Cloud CLI and a project. Copy
[the sample](skills/subtitle-creation/config.example.toml) to
`~/.config/subtitle-creation/config.toml` or pass `--project`. Vertex uploads
audio and consumes paid quota. Native listening can verify empty Vertex
sections offline. Translation uses native agents and the
[offline helper](skills/subtitle-translation/references/workflow.md).

See [batch review](docs/batch.md) for ordered queues and
[validation](docs/validation.md) for timing repairs and review contracts.

Run the offline checks with `python3 -B -m unittest discover -s tests`.
