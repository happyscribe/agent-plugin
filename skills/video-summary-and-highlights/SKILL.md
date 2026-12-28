---
name: video-summary-and-highlights
description: "Summarizes a video, podcast, webinar, talk or YouTube video in a few lines, and finds its best quotes and moments for a social post, a newsletter, a trailer or a highlight reel, each verified against the transcript with its timestamp and a link that plays that moment. Use when someone says 'summarize this video', 'what are the key points of this podcast', 'find the best quotes', 'give me soundbites' or 'clip ideas from this episode'. For a meeting recap with action items, use meeting-notes-and-follow-up. For themes across many recordings, use research-across-recordings."
---

# Video summary and highlights

A video summarizer and highlight finder: the key points of a recording, then the quotes and moments worth sharing, each with a timestamp and a link to the moment.

Precondition: the recording is transcribed in HappyScribe. A new video, audio file or YouTube link: transcribe it first with the transcribe-audio-and-video-to-text guide.

## Steps

1. Do what the request says: a summary, highlights, or both. If highlights come with no count or purpose, pick five and say the user can ask for more or shorter ones.
2. Read the transcript: `get_transcriptions` with `ids: [...]` and `display_mode: full_text`.
3. Summary: three to six key points in the speaker's terms, then one line on what the recording is for. If the user wants only the summary, stop here.
4. Pick candidates that stand on their own: a clear point, a strong or surprising line, a story with an end. Skip moments that need earlier context to make sense.
5. Verify each one: `verify_quotes` with `id: ...` and `quotes: [{ text: ... }]`. Keep its exact text, speaker, timestamp and editor link. Drop anything it cannot find.
6. Add a play link for each: `get_media_link` with `id: ...` and `start_time: ...` (the verified timestamp). The link opens the player at that moment and works for one hour.
7. Offer what comes next:
   - captions for the video: the add-subtitles-to-video guide, or translate-video-and-audio for another language;
   - mark the file for later: `tag_transcriptions` with `ids: [...]` and `add: ["Highlights"]`.

## Pitfalls

- HappyScribe does not cut clips. Give the timestamps and play links; the user cuts the clip in their editor.
- Never write a timestamp yourself; take it from `verify_quotes`.
- Play links expire after an hour. Share the editor link for anything the user keeps.
- Keep the speaker's words. Fix nothing inside a quote; put any trimming in brackets.

## What to tell the user

- Summary: the key points as a short list.
- A numbered list: the quote, who said it, the timestamp, a play link and the editor link.
- One line per highlight on why it works for the purpose.
