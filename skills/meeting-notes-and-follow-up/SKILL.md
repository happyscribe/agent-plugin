---
name: meeting-notes-and-follow-up
description: "Turns a recorded meeting (Zoom, Google Meet, Microsoft Teams, or a recording uploaded to HappyScribe) into meeting notes: a meeting summary, decisions, action items with owners and exact quotes, then drafts the follow-up email, exports the notes and shares the transcript with attendees. Use when someone says 'what did we decide in my last meeting', 'write the meeting notes', 'send the recap', 'list the action items' or 'share the transcript with the team'. To prepare for a meeting that has not happened yet, use meeting-prep."
---

# Meeting notes and follow-up

AI meeting notes from a recorded call: the meeting summary, decisions, action items with owners, exact quotes, and the follow-up email.

Precondition: the meeting was recorded by the HappyScribe notetaker, or recorded and uploaded to HappyScribe. A recording the user attaches or links is not there yet: transcribe it with the transcribe-audio-and-video-to-text guide, then go to step 3.

## Steps

1. Find the meeting.
   - By time ("my 3pm call", "yesterday's standup"): `list_calendar_events` with `start_time_after: ...` and `start_time_before: ...`. Each event shows its recording status and, once recorded, the transcription ID.
   - By title: `search_transcriptions` with `query: ...`. By person or company: `list_transcriptions` with `scope: mine`, and `person_id: ...` or `company_id: ...` (from `list_people` or `list_companies`) when the user names someone.
   - Without the contacts tools, list recent files with `preview_mode: beginning`, which shows each file's speakers and opening lines, and match by name and date.
   - If several meetings match, list them briefly and ask which one.
2. Check it is ready with `get_transcription_status` (`transcription_id: ...`). If it is still processing, say so and offer to check again later. If the meeting has no recording, see the ai-notetaker-setup guide.
3. Read it.
   - Start with `get_transcription` and `display_mode: summary`: a notetaker meeting has a summary built from its template. Uploaded files often have none ("This file has no summary"): then read `display_mode: full_text`.
   - Read `display_mode: full_text` only when the summary does not answer the question, or for quotes and owners of action items.
   - Several meetings with one contact or company: `list_transcriptions` with `preview_mode: summary` returns the summaries in one call.
4. Want a differently structured summary? Only meetings recorded with HappyScribe can get one. For an uploaded file, `regenerate_summary` is refused: read the full text and write the summary in the chat, in the structure the user wants. For a recorded meeting: `list_summary_templates`, pick one with the user, then `regenerate_summary` with `template_slug: ...` or `template_id: ...`. It replaces the current summary: say so, and ask first unless the user asked for the new one. It runs in the background; read it again with `get_transcription` after a short wait. For a new structure, `create_summary_template` (each `##` heading becomes a section).
5. Draft the follow-up in the chat: decisions, action items with owners and dates as said in the meeting, open questions. Mark anything you inferred rather than heard.
6. Quote people exactly. Pass the quotes to `verify_quotes` (`id: ...`, `quotes: [{ text: ... }]`). Use only the verified text, timestamps and links it returns; drop or rephrase any quote it cannot find. For a link anyone can play, `get_media_link` with `id: ...` and the quote's `start_time: ...` opens that moment (valid one hour).
7. Deliver.
   - The notes as a file: `export_transcription` with `transcription_ids: [...]`, `content: notes` (or `content: notes_and_transcript`) and `format: docx`, `format: pdf` or `format: md`. Uploaded files have no notes to export: give the notes in the chat, and export the transcript only if the user wants it. If it reports processing, `get_export_status`. Links last 24 hours.
   - Share the transcript: `share_transcription` with `transcription_id: ...`, the exact `emails: [...]` and `permission: view` (or edit). HappyScribe emails them, so confirm the addresses and rights with the user first. A public link (`public_link: view`) only on explicit request.
   - The follow-up email itself: hand the user the text. These tools do not send email.

## Decision points

- The user asks about many meetings at once: see the research-across-recordings guide.
- Speakers show as "Speaker 1", "Speaker 2": offer the clean-up-transcript guide before quoting names.
- The meeting is on video and the question is about the screen (a slide, a demo): `get_video_frames` at the right timestamps.
- Tone or something the text cannot capture: say the transcript cannot show it.

## Pitfalls

- A tool named here may be missing from your tools: it is not on this account. Skip that step and say so plainly.
- Never write quotes, timestamps or editor links from memory. `verify_quotes` returns the real ones.
- Never share, invite or make a link public without the user naming the people and the rights.
- Do not invent owners or deadlines that nobody said.

## What to tell the user

- Which meeting you used (title, date) so they can catch a wrong match.
- The recap, then the action items, then verified quotes with their links.
- What was exported or shared, with whom, and the link.
- Next step: before the next meeting with the same people, offer the meeting-prep guide.
