---
name: clean-up-transcript
description: "Fixes a transcript in place: names the speakers, splits wrongly merged speakers, corrects misheard names and jargon in one find-and-replace pass, and saves the terms in a glossary so future transcripts get them right. Use when someone says 'Speaker 1 is Maria', 'name the speakers', 'fix the spelling of our product name everywhere', 'replace X with Y in the transcript' or wants a transcript cleaned up before sharing, quoting or making subtitles."
---

# Clean up a transcript

Speaker identification, find and replace across a transcript, and a custom glossary for names and jargon.

Precondition: a finished transcript in HappyScribe. Every edit saves a new version; earlier versions stay in the editor's version history. Clean up the original transcript, then make subtitles or translations from it: `[sub]` copies do not keep speaker names, and edits to the original do not reach copies made earlier.

## Steps

1. Read it: `get_transcription` with `id: ...` and `display_mode: full_text`. Note the speaker labels exactly as written ("Speaker 1") and the misheard words.
2. Name the speakers.
   - Work out who is who from the content (introductions, "thanks, Maria"), or ask the user. Show your mapping and wait for a yes when you inferred it.
   - `rename_speakers` with `id: ...` and `mapping: { "Speaker 1": "Maria Lopez", "Speaker 2": "Tom Becker" }`. Keys must match the current labels exactly.
   - To link a speaker to a contact as well: find them with `list_people` (or add them with `create_contact` after checking they are not there), then pass `{ "label": "Maria Lopez", "person_id": 123 }` as the value. This works on recordings made with HappyScribe, not on uploaded files.
3. Fix speaker turns that are wrong (two people under one label, a sentence given to the wrong person): `reassign_speakers` with `id: ...` and `segments: [{ from_seconds: ..., to_seconds: ..., speaker: "Tom Becker" }]`. Take the times from the transcript. It returns the new speaker timeline: check it.
4. Fix words.
   - Fixes you found yourself: list them and show them to the user first ("Hapy Scribe" to "HappyScribe", "cooper netties" to "Kubernetes"). Apply a fix the user dictated straight away.
   - Apply them in one version: `replace_text_in_transcript` with `id: ...` and `replacements: [{ find: ..., replace: ... }]`. Matching is exact and case-sensitive, pairs run in order, and pairs that match nothing are reported. Limit a fix to part of the file with `from_seconds: ...` and `to_seconds: ...`.
   - For one fix, pass `find: ...` and `replace: ...` instead of `replacements`.
5. Prevent it next time with a glossary.
   - `list_glossaries` and `get_glossary` to see what exists.
   - Add the terms: `update_glossary` with `add_terms: [...]`, or `create_glossary` with `name: ...`, `source_language: ...` and `terms: [...]`. `organization_default: true` applies it to every new file in the workspace, for teammates too, so ask first.
   - New files then use it automatically, or pass glossary IDs to `create_transcription`.
6. Read the result again with `get_transcription` and report what changed.

## Decision points

- The transcript is in the wrong language, or mostly wrong: `retranscribe` with `language: ...` instead of fixing by hand. It replaces the whole transcript, including speaker names and edits, and may use minutes, so explain that and get a yes first.
- A fix is about what was heard, not spelled (a mumbled word): ask the user before changing the text.
- The user wants the cleaned file: see the transcribe-audio-and-video-to-text guide (export step).

## Pitfalls

- A tool named here may be missing from your tools: it is not on this account. Skip that step and say so plainly.
- `rename_speakers`, `reassign_speakers` and the replace tools change the user's file. Confirm only what you inferred; apply a name or fix the user dictated without asking.
- Replacements are case-sensitive and exact: "acme" does not match "Acme". Add both forms when needed.
- Do not "fix" grammar or filler words unless asked: the transcript should match what was said.
- `retranscribe` loses every edit made so far, including the steps above.

## What to tell the user

- The speaker names set, the fixes applied (and any that matched nothing), and the glossary terms saved.
- That earlier versions remain in the editor's version history.
- Next step: with names and terms right, offer video-summary-and-highlights or research-across-recordings.
