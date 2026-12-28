---
name: transcribe-audio-and-video-to-text
description: "Transcribes audio and video to text: a meeting, interview, lecture, podcast, voice note, mp3 or mp4 file, or a YouTube link becomes a HappyScribe transcript with speakers and timestamps, in 150+ languages, handed back as a Word (docx), pdf or txt file. Use when someone says 'transcribe this', 'convert this audio to text', 'video to text', 'turn this voice note into text' or 'get me the transcript of this YouTube video', or asks whether a transcript is ready or wants one downloaded. For subtitles or captions, use add-subtitles-to-video. For another language, use translate-video-and-audio."
---

# Transcribe audio and video to text

Audio to text and video to text for any recording: meetings, interviews, lectures, podcasts, voice notes, mp3, mp4 and other files, and public links such as YouTube.

Precondition: the user has a recording (attachment, file in your sandbox, public link, or a file only on their device) or a transcript already in HappyScribe.

## Steps

1. Find out whether the file is already transcribed. If the user names an existing recording, find it with `list_transcriptions` (pass `scope: mine` for "my files") or `search_transcriptions`, and go to step 6.
2. Pick the upload route. Only one applies:
   - The host passes the attachment as a file parameter: `create_transcription` with the attachment in `media_file: ...`.
   - The file sits in your own sandbox: `get_upload_url` (file name, mime type and size in bytes), one HTTP PUT of the bytes to the returned URL with exactly that Content-Type, `finalize_upload` with its file ID, then `create_transcription` with `file_id: ...`.
   - A public link (YouTube, Dropbox, a direct URL): `create_transcription` with `url: ...`.
   - Anything else, including "I want to upload something": `show_upload_box`. The box starts the transcription itself, so do not call `create_transcription` for its files.
3. Transcription uses minutes from the user's plan. When the user asked for it, start it without asking again and say that it uses plan minutes, with a number only if a tool returned one. Ask first when you are suggesting it yourself, it covers several files, or it replaces existing work. There is no need to check the minutes left first: a job the plan cannot cover is reported and not charged.
4. Set the language: the code when the user or the title says which language is spoken (`language: en-US`), otherwise `language: auto`. Do not ask, and do not assume it is the language the user writes in. Add `operation: subtitles` only when the user wants captions (see the add-subtitles-to-video guide).
5. Track progress with `get_transcription_status` (the order UUID from step 2, or `transcription_id: ...`). It only reads. Wait as long as its poll_after_seconds field says between checks and stop polling after a few checks: tell the user it is still running and that they can ask again anytime. HappyScribe does not message the chat when it finishes.
6. When the status is done:
   - To show it in the chat: `show_transcript` (one card per file).
   - To read, summarize or quote it yourself: `get_transcription` with `display_mode: full_text`, or `display_mode: summary`.
   - To give the user a file: `export_transcription` with `transcription_ids: [...]` and `format: ...` (docx, pdf, txt, md, html, json, csv, xlsx; srt or vtt for subtitles). Several files in one call come back as one zip. If the export reports it is still processing, call `get_export_status` with its export ID. Links last 24 hours.
7. To translate the finished transcript into another language, follow the translate-video-and-audio guide; export the translated file like any other.

## Decision points

- Status reports needs credits: the file is uploaded and on hold. Tell the user how many minutes it needs and ask whether to spend them. Only with a clear yes, call `unlock_transcription` with its ID. Never start a new order for the same file.
- `unlock_transcription` or `create_transcription` says the plan has too few minutes: nothing starts. Tell the user plainly, and that they can go to their HappyScribe account to upgrade. Pass on the account link the tool returns, and no other link.
- Status reports failed: say so, and offer to try again with `create_transcription` only if the user wants to.
- The file was transcribed in the wrong language: `retranscribe` with the right `language: ...`, after the user agrees (it replaces the transcript and their edits).

## Pitfalls

- A tool named here may be missing from your tools: it is not on this account. Skip that step and say so plainly.
- Never call `create_transcription` twice to retry. It starts a second order. Check `get_transcription_status` instead.
- Never read a large file's bytes into the conversation. Use the upload routes above.
- Do not invent transcript IDs or download links. Take them from tool results.
- Do not quote plan prices or suggest a plan. Only say what the tools report.

## What to tell the user

- When the job starts: the file name, the language, and that you will check progress (or that they can ask later).
- When done: show or attach the result, with the export link and its 24-hour lifetime.
- Next step: offer subtitles (add-subtitles-to-video) for a video, or a recap (meeting-notes-and-follow-up) for a meeting.
