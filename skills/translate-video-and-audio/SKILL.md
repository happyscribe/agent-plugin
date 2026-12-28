---
name: translate-video-and-audio
description: "Translates a video or audio recording into 80+ languages: transcribes it, then machine-translates the transcript or the subtitles (which keep their timings), and delivers translated subtitles (srt, vtt, or burned into the video) or a translated transcript (docx, pdf, txt). Use when someone says 'translate this video to English', 'add Spanish subtitles', 'make a French version', 'translate this audio' or 'I need this interview in English'. It translates text and subtitles; it does not dub or replace the voice. For subtitles in the original language only, use add-subtitles-to-video."
---

# Translate video and audio

A video translator and audio translator: the recording is transcribed, then the transcript or subtitles are translated, ready as translated subtitles, a subtitled video, or a translated document.

Precondition: a video or audio file, or a transcript or subtitle file already in HappyScribe.

## Steps

1. Get a finished source in the spoken language:
   - Already in HappyScribe: find it with `list_transcriptions` or `search_transcriptions` and note its ID. For subtitles, use the subtitle file (its title starts with `[sub]`), not the original transcript.
   - A new file the user wants subtitled: follow the add-subtitles-to-video guide up to a finished subtitle file.
   - A new file the user wants as a translated document: follow the transcribe-audio-and-video-to-text guide up to a finished transcript.
2. Pick the target languages as codes: `fr-FR`, `es-ES`, `de-DE`, `ja-JP`, `pt-BR`. "Into English" is `en-US` unless the user says British. Translating into the spoken language is refused; a regional variant (`en-GB` from `en-US`) is allowed.
3. Translate with `translate_transcription`:
   - Say what the user wants with `result: subtitles` or `result: transcript`. For subtitles every ID must be a subtitle file: a translated transcript cannot be turned into subtitles afterwards, and translating again uses minutes again.
   - When the user asked for these languages, call it with `transcription_ids: [...]`, `target_languages: ["fr-FR", "es-ES"]` and `result: subtitles`, and say afterwards what it used.
   - When you are suggesting the translation yourself, or it covers several files, first call it with `estimate_only: true` (nothing starts), tell the user what it uses, and start it once they agree.
   - Each language becomes a new file next to the original, its title starting with the language code. Subtitles keep their timings and speakers.
4. Track the translation with `get_transcription_status` and each `order_uuid: ...` that `translate_transcription` returned (not the ID of the original file) until it reports done. Translated subtitles can take up to about 10 minutes; wait as long as its poll_after_seconds field says between checks.
5. Deliver:
   - Translated subtitles: follow the add-subtitles-to-video guide from its styling step (look, then `export_transcription` with `format: srt`, `format: vtt` or `format: mp4_burned_subtitles`).
   - Translated transcript: `export_transcription` with `transcription_ids: [...]` and `format: docx` (or `pdf`, `txt`). If the export reports processing, call `get_export_status` with its export ID.

## Decision points

- The user wants a dubbed voice or a voice-over: HappyScribe does not do this here. Say so in one sentence, then lead with what it can do now: translated subtitles, burned in if they want the video to play anywhere.
- Translated subtitles are re-cut with the standard line length (42 characters, 2 lines), and it cannot be changed here before or after the translation. If the user asked for shorter lines, say so before you start; they can change it in the HappyScribe editor. Styling (font, colour, position) can be set on the translated file.
- The user only wants an srt and a translation in that language already exists: export that one with `format: srt`. It is instant and uses no minutes.
- A tool says the plan cannot cover the translation: nothing starts. Tell the user plainly, and that they can go to their HappyScribe account to upgrade. Pass on the account link the tool returns, and no other link.
- Several languages: one call with all of them, not one call per language.

## Pitfalls

- Spending minutes: when the user asked for the job, start it without asking again and say afterwards what it used. Ask first when you are suggesting it yourself, it covers several files, or it replaces existing work. There is no need to check the minutes left first: a job the plan cannot cover is reported and not charged.
- A tool named here may be missing from your tools: it is not on this account. Skip that step and say so plainly.
- Never call `translate_transcription` (without `estimate_only: true`) a second time to retry: each starts a new translation. Check `get_transcription_status` instead.
- Translate subtitles before burning them in: burn-in uses the language of the subtitle file you export.
- Do not quote prices or suggest plans. Only say what the tools report.

## What to tell the user

- The languages started and what the translation used.
- When done: each language, its format, its link and how long the link lasts, as the tool says.
- Next step: offer to burn the translated subtitles into the video, or the video-summary-and-highlights guide for a translated clip.
