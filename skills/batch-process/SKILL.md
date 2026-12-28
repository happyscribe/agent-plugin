---
name: batch-process
description: "Runs the same job on many files at once: bulk transcription of a list of links or uploads, subtitles for every video, translating a whole folder, exporting a folder, or tagging the results, with a cost check before anything that uses minutes. Use when someone says 'transcribe all these links', 'add subtitles to all my videos', 'translate every file in this folder' or 'export the whole folder'. To answer a question or find themes across many recordings, use research-across-recordings."
---

# Batch process many files

Bulk transcription, subtitles, translation and export for a folder, a tag, a date range or a list of files.

## Steps

1. List the files the user named:
   - a folder: `get_folder_hierarchy`, then `list_transcriptions` with `folder_path: ...`;
   - a tag: `list_tags`, then `list_transcriptions` with `tags: [...]`;
   - a period: `list_transcriptions` with `created_after: ...` and `created_before: ...`.
     Page with `offset: ...`. Say how many files are in scope before doing anything. Titles starting with `[sub]` are subtitle copies and `[fr-FR]`-style prefixes are translations: for a translation batch, leave out existing translations, keep either the original or its `[sub]` copy, and skip languages a file already has.
2. Check the cost of anything that uses minutes:
   - translation: `translate_transcription` with `transcription_ids: [...]`, `target_languages: [...]`, `result: subtitles` or `result: transcript`, and `estimate_only: true`. Each call takes at most 20 files and 5 languages, all in one source language: group the files by their Language field and add up the estimates. For subtitles, the estimate refuses transcripts: tell the user this adds one free subtitle file per transcript, and once they agree run `create_subtitles` on each, wait until they are done, and use the new files' IDs in the estimate and the translation;
   - minutes left, once for the whole batch: `get_account_usage`.
     Show the total and ask for a go-ahead.
3. Run it:
   - translate: the same calls without `estimate_only: true`;
   - subtitles: `create_subtitles` once per file with `transcription_id: ...`;
   - new recordings: `create_transcription` once per link or attached file. For files on the user's device, `show_upload_box` takes several at once and starts them itself;
   - export: one call with `folder_path: ...` (and `include_subfolders: true`) or `transcription_ids: [...]` (up to 20), plus `format: ...`. A folder export packs up to 500 files.
4. Follow progress with `get_transcription_status` or `get_export_status`. Report done, still running and failed.
5. Offer to label the results: `tag_transcriptions` with `ids: [...]` and `add: [...]`.

## Pitfalls

- A call that uses minutes and errored may still have started. Check its status before calling it again.
- A call that runs out of minutes stops before starting. Tell the user they can add minutes in their HappyScribe account, once; do not compare plans.

## What to tell the user

- What ran, on how many files, and the minutes used when a tool gave the number.
- What failed and why, file by file.
- Where the results are: the export link, the folder or the tag.
