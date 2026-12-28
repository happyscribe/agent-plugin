---
name: meeting-prep
description: "Prepares the user for an upcoming meeting from their past HappyScribe recordings with the same people or company: who they are, what was discussed, what was promised, open questions, with quotes linked to the moment. Use when someone says 'prep me for my call with Acme', 'what did we discuss last time with Dana', 'what should I bring up tomorrow' or 'what did I promise this client'. For notes from a meeting that just ended, use meeting-notes-and-follow-up."
---

# Meeting prep

Precondition: earlier meetings with these people were recorded or uploaded to HappyScribe.

## Steps

1. Find the meeting: `list_calendar_events` with `start_time_after: ...` (now) for the next ones, or take the name, email or company the user gives.
2. Find the people and the company:
   - by email: `get_person` with `email: ...`; by name: `list_people` with `search: ...`;
   - the company: `get_company` with `domain: ...`, or the company shown on the person.
3. Find past conversations: `list_transcriptions` with `person_id: ...` or `company_id: ...` and `preview_mode: summary`. If those tools are missing, list recent files with `list_transcriptions` and `preview_mode: beginning`, which shows each file's speakers; `search_transcriptions` may match file names only.
4. Read the most recent one to three in full: `get_transcriptions` with `ids: [...]` and `display_mode: full_text`.
5. Write the brief:
   - who will be there and how many times you have met each;
   - what was discussed last time, with dates;
   - what each side promised, and whether it has come up since;
   - their concerns and goals, in their words;
   - three questions worth asking.
6. Verify anything you quote: `verify_quotes` with `id: ...` and `quotes: [{ text: ... }]`. Use its timestamp and link.
7. Offer to record the meeting if it is not scheduled: `send_notetaker`, after the user says yes.

## Pitfalls

- Only use what the recordings and HappyScribe contacts contain. Do not look people up anywhere else.
- No past recordings: say so, and offer to record this one.
- Several people with the same name: ask which one before reading anything.
- Never quote from a summary. Only `verify_quotes` output is a quote.

## What to tell the user

- A one-screen brief: people, last conversations with dates, open promises, their concerns, suggested questions.
- Which recordings it is based on, with links.
- Next step: offer to record the meeting, or after it, the meeting-notes-and-follow-up guide.
