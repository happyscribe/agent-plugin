---
name: ai-notetaker-setup
description: "Sets up the HappyScribe AI notetaker for Zoom, Google Meet and Microsoft Teams, from connecting the calendar to the first recorded meeting: chooses which meetings it joins, explains how to let it in and allow recording, adds it to or removes it from a meeting, picks the meeting summary template, and finds out why it did not join or record. Use when someone says 'set up the notetaker', 'connect my calendar', 'record my meetings automatically', 'will my 3 pm call be recorded', 'add the notetaker to this meeting', 'stop recording my one-on-ones' or 'the bot didn't show up'. For notes from a meeting already recorded, use meeting-notes-and-follow-up."
---

# AI notetaker setup and troubleshooting

The HappyScribe AI notetaker joins Zoom, Google Meet and Microsoft Teams calls from the user's calendar, records them and writes the meeting summary.

## Steps: first-time setup

1. Check the calendar: `list_calendar_events` with `start_time_after: ...` and `start_time_before: ...` for the next 7 days. If the reply says no calendar is connected, do step 2. Otherwise go to step 3, even when the week is empty.
2. Connect the calendar. Only the user can do this, because it signs in to Google Calendar or Outlook: in the HappyScribe app, Home, then the calendar choice, or Settings, Calendar (the account-and-settings guide has the link). Then check again with `list_calendar_events`.
3. Choose which meetings it joins on its own. `set_auto_record` with no mode reads the current setting. Explain the choices in plain words: every meeting with a video link (`mode: all`), only meetings the user hosts (`mode: only_when_host`), none, so it joins only when sent (`mode: none`), or by kind of meeting (`mode: custom` with `categories: [...]`). Set it once the user picks; a setting the workspace admin locked keeps the admin's value.
4. Explain what makes the first meeting work:
   - The notetaker joins as a participant named after the user, and everyone in the call sees it. Suggest telling attendees that the meeting is recorded.
   - The host admits it from the waiting room and allows it to record. Being in the call is not recording: the notetaker's video tile shows Recording once it records. On Zoom, the host's Zoom account needs two recording settings turned on once, then the host clicks Allow in the meeting.
   - In the meeting chat: `!record` starts or resumes, `!pause` pauses, `!remove` sends it away and keeps what was recorded, `!help` lists the controls.
   - For the steps on their platform, `search_helpdesk` (for example "let the notetaker into your meeting" or "Zoom recording") and share the article with `get_helpdesk_article`.
5. Other choices live in the app, Settings, My meetings: whether it records as soon as it joins or waits for `!record`, who gets the summary email, who can see the transcripts, and the meeting language. The summary format is step 3 of the next section.
6. Offer a test: `send_notetaker` with `meeting_url: ...` for a call happening now, or with `calendar_event_id: ...` for the next meeting. After it, follow the meeting-notes-and-follow-up guide.

## Steps: see and change what gets recorded

1. List the meetings: `list_calendar_events` with `start_time_after: ...` and `start_time_before: ...` (for example the next 7 days). Each event says whether it will be recorded. For a recurring meeting, pass `series_ids: [...]` to see every instance.
2. To add or remove the notetaker for a meeting, or change which meetings it joins:
   - `send_notetaker` (now, or at the start of a calendar event), `cancel_notetaker` and `set_auto_record` (which meetings it joins on its own).
   - On a recurring meeting that has not started, send and cancel apply to every upcoming occurrence. If the user meant one date, say so and ask before calling. Once a meeting is in progress, `cancel_notetaker` only makes the notetaker leave that call.
   - There is no rule for one-on-ones: find them with `list_calendar_events` (two participants) and use `cancel_notetaker` on each. Say that new one-on-ones still follow the automatic setting.
   - Before sending, confirm the meeting and the time, and remind the user that attendees see the notetaker join. For the rest, do what the user asked and say what changed.
   - If those tools are not listed, say the change is made in Settings, My meetings, in their HappyScribe account.
3. Choose the summary format for future meetings.
   - `list_summary_templates` shows private, workspace and built-in templates; `get_summary_template` shows one template's sections.
   - One meeting, or every upcoming instance of a recurring one: `set_meeting_template` with `scope: meeting`, `calendar_event_id: ...` and `template_slug: ...` or `template_id: ...`.
   - Every future meeting of this user: `set_meeting_template` with `scope: default`.
   - A new format: `create_summary_template` (each `##` heading becomes a section), then set it as above.
   - Already recorded meetings keep their summary; use `regenerate_summary` on one of them only if the user asks.

## Steps: the notetaker did not join or record

1. Find the event with `list_calendar_events` around the meeting time.
2. Call `get_meeting_diagnostics` with `calendar_event_id: ...`. It reports the event details, whether recording was planned, the bot's status, and why it did not join or why the recording failed.
3. Read the report in this order and explain what you find in plain words:
   - Meeting URL "None": the invite had no video-call link, so there was nothing to join.
   - Recording Decision and Recording Rule: the meeting was set not to be recorded, by hand or by the user's rule.
   - Bot Status and Status Reason: the notetaker tried to join and was not let in, was removed, or the call ended.
   - Sync Enabled and Last Synced on the calendar: a calendar that stopped syncing means new meetings are not seen.
4. Give the fix that matches the reason, for the next meeting (for example: admit the notetaker from the waiting room, add the call link to the invite, change the recording rule, reconnect the calendar).
5. If the diagnostics show a recording with a transcription ID, the meeting was recorded after all: follow the meeting-notes-and-follow-up guide.
6. If the reason is unclear, `search_helpdesk` for the error and share the article with `get_helpdesk_article`.

## Pitfalls

- A tool named here may be missing from your tools: it is not on this account. Skip that step and say so plainly.
- Never send or cancel the notetaker, or change auto-record, unless the user asked for it or agreed.
- A meeting that was not recorded cannot be recovered afterwards. Say so plainly and focus on the next one.
- Do not guess the cause. Report what `get_meeting_diagnostics` says.
- Calendar times are in the user's calendar time zone; repeat them back as the user sees them.

## What to tell the user

- For first-time setup: that the calendar is connected, which meetings it will join, and how to let it in on their platform.
- For changes: which meetings will be recorded and with which summary template, after the change.
- For troubleshooting: what happened, why, and the one thing to do differently next time.
- Next step: after the meeting, offer the meeting-notes-and-follow-up guide.
