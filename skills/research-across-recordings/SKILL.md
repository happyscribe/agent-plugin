---
name: research-across-recordings
description: "Answers a question across many recordings (customer interviews, user research, focus groups, sales calls, podcasts) with themes, counts and exact quotes linked to the moment they were said. Use when someone says 'what did customers say about onboarding', 'find the patterns across these interviews', 'how many people mentioned X' or 'give me quotes I can cite', or wants a research synthesis or qualitative analysis. For one recording, use video-summary-and-highlights."
---

# Research across recordings

Qualitative research across interview transcripts: themes, counts and verified quotes with links to the moment.

Precondition: the recordings are already transcribed in the user's HappyScribe workspace.

## Steps

1. Settle the scope (a folder, a date range, a person or company, a project) and the question. Ask only for what the request leaves out.
2. Collect the candidate files.
   - A word, name or phrase: `search_transcriptions` with `query: ...` (add `created_after: ...`, `person_id: ...` or `company_id: ...` to narrow). Depending on the plan it searches what was said or only file names (its description says which), so also browse as below.
   - A folder or period: `get_folder_hierarchy`, then `list_transcriptions` with `folder_path: ...` and dates. Page with `offset: 20`.
   - A person or company: `list_people` or `list_companies` for the ID, then `list_transcriptions` with `person_id: ...` or `company_id: ...`.
   - A project the user names by ID or link: `get_project` lists its files and instructions.
3. Triage cheaply. `list_transcriptions` with `preview_mode: summary` returns 20 summaries per call; drop files that are clearly off-topic. Uploaded files often have no summary: triage those by name, date, length and folder instead. Tell the user how many files are in scope before reading them in full.
4. Read the relevant files in full: `get_transcriptions` with `ids: [...]` (up to 5 per call) and `display_mode: full_text`. Note for each finding the file ID, the speaker and the words used.
5. Synthesize: themes, how many files or people raised each one, disagreements, and what is missing. Keep counts honest (files read, not files guessed).
6. Verify every quote: `verify_quotes` once per file with `id: ...` and `quotes: [{ text: ... }]`. Use the returned text, timestamp and link. Drop any quote it cannot find, or rephrase it as a paraphrase. For a quote the user wants to hear, `get_media_link` with `id: ...` and `start_time: ...` gives a link that plays that moment (valid one hour).
7. Save the findings if the user wants them kept (only for a project). `update_project_notes` replaces all the notes, so first read the current ones with `get_project` (the AI Memory section). Then call `update_project_notes` with `id: ...` and `notes: ...` holding the existing notes plus the new findings, short and factual.

## Decision points

- Too many files to read: say how many, propose a sample (the most recent, or one per customer) and let the user choose.
- Speakers are unnamed ("Speaker 1"): ask whether to fix names first (clean-up-transcript guide) or attribute by role.
- Something the transcript cannot show (tone, laughter, a slide on screen): `get_video_frames` at a timestamp for what was on screen; say the transcript cannot show tone.

## Pitfalls

- A tool named here may be missing from your tools: it is not on this account. Skip that step and say so plainly.
- Never quote from memory or from a summary. Only `verify_quotes` output is a quote.
- Never write editor links or timestamps yourself; take them from `verify_quotes`.
- Search on non-Business plans matches names only: no hits does not mean nobody said it.
- Keep personal details to what the recordings contain. Do not look people up elsewhere.

## What to tell the user

- The scope used (files, dates, filters) and what was left out.
- Themes with counts, each backed by one or two verified quotes with links.
- Open questions the recordings do not answer.
- Next step: offer to tag the files in scope with `tag_transcriptions`, or video-summary-and-highlights for the strongest quotes.
