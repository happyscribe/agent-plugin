---
name: add-subtitles-to-video
description: "Adds subtitles and captions to a video: generates them from the speech, sets line length, styles them, and delivers an srt or vtt subtitle file, broadcast stl or scc, or the video with captions burned in for TikTok, Instagram Reels, YouTube Shorts or LinkedIn. Use when someone says 'add subtitles to this video', 'generate captions', 'make an srt file', 'caption this for Reels' or 'burn the subtitles in', or wants to edit how subtitles look. For subtitles in another language, also follow translate-video-and-audio. For a plain transcript document, use transcribe-audio-and-video-to-text."
---

# Add subtitles to a video

An AI subtitle generator and caption generator for any video: automatic subtitles from the speech, an srt or vtt file, broadcast formats, or open captions burned into the video.

Precondition: a video or audio file, or a transcript already in HappyScribe.

## Steps

1. Find the source. If the user names a recording already in HappyScribe, find it with `list_transcriptions` or `search_transcriptions` and note its ID.
2. Line rules: characters per line (16 to 50) and lines per caption (1 or 2). Use what the user gave, short lines for Reels, TikTok or Shorts, otherwise the workspace defaults. Do not ask.
3. Create the subtitles. Two routes:
   - From a finished transcript: `create_subtitles` with `transcription_id: ...` and, if wanted, `max_chars_per_line: 32` and `max_lines: 2`. This is free and leaves the original transcript untouched.
   - From a new file: `create_subtitles` with the file (`url: ...`, the attachment as `media_file: ...`, or `file_id: ...` from `get_upload_url` and `finalize_upload`) and `language: ...` (or `auto`). This starts a subtitles order: when the user asked for subtitles, start it and say that it uses plan minutes, with a number only if a tool returned one. Use this route only for standard line lengths when the user does not also want the transcript. Otherwise transcribe first (`create_transcription`, or `show_upload_box` with `purpose: transcription`), then call `create_subtitles` with the finished transcript's ID: that step is free, and the lines can be changed again later.
   - Pass an attachment as `media_file: ...` even when it was attached in an earlier message. Never ask the user to upload a file they already attached.
   - A file the user cannot attach or link: `show_upload_box` with `purpose: subtitles` (and `language: ...` if known). The box starts the subtitles order itself.
4. Track it with `get_transcription_status` until it reports done. It only reads; wait as long as its poll_after_seconds field says between checks and do not poll forever.
5. Subtitles in another language (optional): follow the translate-video-and-audio guide now, before styling and export. Each translated file is a subtitle file of its own.
6. Before burning captions into the video, show how they will look and offer to change it:
   - `get_subtitle_style` with the subtitle file's `transcription_id: ...` (the new file from step 3 or a translated copy, not the original transcript) gives the current font, size, colours, background and position, and the fonts available for this file.
   - Describe it in plain words ("white text, 20 px, black box, bottom of the screen") and ask whether the user wants another look: bigger text, a brand colour, a see-through box, captions at the top.
   - Apply the changes with `set_subtitle_style` with `transcription_id: ...` and only the settings that change. Each subtitle file has its own style: set it on every file you will burn in, translations included.
   - A vtt file carries this style too, and web players that read vtt styling show it: change it only if the user asks about the look. Skip this step for srt and broadcast files: players draw those captions in their own style.
7. Export each finished file once with `export_transcription` (`transcription_ids: [...]`, `format: ...`):
   - Web and players: `format: srt` or `format: vtt`.
   - Broadcast: `format: stl` (EBU) or `format: scc` (US).
   - Facebook upload: `format: facebook_srt`. Editing suites: `format: premiere`, `format: fcp`, `format: edl`.
   - Captions drawn on the video: `format: mp4_burned_subtitles`, one file per export. It takes a few minutes: when the export reports processing, call `get_export_status` with its export ID, waiting as long as its poll_after_seconds says, until the link is ready. If it reports failed, do not export it again unchanged: tell the user, and offer the srt file and the editor link the tool gives. Some plans add a HappyScribe watermark to this video: say so before the user relies on it, and offer an srt file, which has none.
8. Give the user each download link and how long it lasts, as the tool says: a captioned video is kept for a much shorter time than a file.

## Decision points

- The status reports needs credits: the file is on hold. Say how many minutes it needs; only with the user's yes call `unlock_transcription`.
- A tool says the plan cannot cover the order or the translation: nothing starts. Tell the user plainly, and that they can go to their HappyScribe account to upgrade. Pass on the account link the tool returns, and no other link.
- The user asks for a different look after the video is made: change it with `set_subtitle_style`, then export the burned-in video again.
- The user wants different line rules on subtitles that already exist: call `create_subtitles` again on the original transcript with the new rules (free), then export the new file. Subtitles made straight from a new file have no transcript behind them: the user changes their lines in the HappyScribe editor.

## Pitfalls

- Spending minutes: when the user asked for the job, start it without asking again and say that it uses plan minutes, with a number only if a tool returned one. Ask first when you are suggesting it yourself, it covers several files, or it replaces existing work. There is no need to check the minutes left first: a job the plan cannot cover is reported and not charged.
- A tool named here may be missing from your tools: it is not on this account. Skip that step and say so plainly.
- Never call `create_subtitles` (new file), `create_transcription` or `translate_transcription` (without `estimate_only: true`) a second time to retry. Each starts a new job. Check `get_transcription_status` instead.
- Translate before burning in: burn-in uses the language of the subtitle file you export.
- Export only after the status reports done; an export of a running file fails.
- Do not promise a delivery time for burned-in video. Report what `get_export_status` says.
- Do not quote prices or suggest plans. Only say what the tools report.

## What to tell the user

- When done: the files, their languages and formats, and the links.
- Next step: offer video-summary-and-highlights to pick moments worth a short captioned clip.
