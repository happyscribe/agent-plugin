---
name: getting-started
description: "Checks that HappyScribe is connected, says what this account can do (plan, role, recent files) and routes the user to the right guide. Use when HappyScribe has just been connected, or when someone asks 'what can HappyScribe do', 'is HappyScribe connected', 'how do I start' or 'what are my recent files'."
---

# Getting started

HappyScribe transcribes audio and video to text, adds and translates subtitles, and takes AI meeting notes. This guide checks the connection and points to the right next guide.

## Steps

1. Check the connection: `get_workspace`. If it fails with a sign-in or permission error, the connector needs to be reconnected in the AI app's connector settings; say so and stop.
2. Read what came back: workspace, role, plan, and the tools this account cannot use. Never offer those.
3. Only if the user asks about minutes or the plan: `get_account_usage`.
4. Show where they are: `list_transcriptions` with `limit: 5` for the latest files, so the user sees their own work.
5. Offer two or three starting points that fit what you saw, and read the matching guide with `get_guide` before starting:

| The user wants to                                    | Guide                              |
| ---------------------------------------------------- | ---------------------------------- |
| Transcribe audio or video to text and get a document | transcribe-audio-and-video-to-text |
| Add subtitles or captions to a video                 | add-subtitles-to-video             |
| Translate a video, audio or transcript               | translate-video-and-audio          |
| A summary, best quotes or key moments of a recording | video-summary-and-highlights       |
| Meeting notes, action items or a follow-up email     | meeting-notes-and-follow-up        |
| Prepare for a call with someone they have met before | meeting-prep                       |
| Control which meetings the AI notetaker records      | ai-notetaker-setup                 |
| Themes and quotes across many recordings             | research-across-recordings         |
| Fix speaker names or misheard words                  | clean-up-transcript                |
| Do the same thing to a whole folder                  | batch-process                      |
| Change a setting, or find something in the app       | account-and-settings               |

## Pitfalls

- A tool a guide names may be missing from your tools: it is not on this account. Skip that step and tell the user plainly.
- A new transcription, subtitles from a new file and a translation use minutes. When the user asked for one, start it and say that it uses plan minutes, with a number only if a tool returned one; ask first only when you are suggesting it yourself. There is no need to check the minutes left first: a job the plan cannot cover is reported and not charged. Subtitles made from an existing transcript are free.
- Export formats depend on the plan. Do not promise vtt or stl: try the export, which names the formats this plan has if it refuses.
- Do not describe plans or prices. If the user asks, `get_account_usage` gives their own plan.

## What to tell the user

- That HappyScribe is connected, to which workspace, and anything their account cannot do.
- Two or three concrete next steps, phrased with their own files when there are any.
