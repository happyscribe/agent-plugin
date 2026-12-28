# HappyScribe skills

Workflow skills for the [HappyScribe](https://www.happyscribe.com) MCP connector. HappyScribe turns audio and video into transcripts with speakers, subtitles in many formats, and meeting notes. These skills teach an AI assistant the order of tool calls for common jobs, the points where it should ask you first, and the mistakes to avoid.

The skills follow the open [Agent Skills](https://agentskills.io) format: one folder per skill with a `SKILL.md`. The same text is served inside the connector by its `get_guide` tool, so assistants that cannot load skills still get it.

## Skills

| Skill                                | Use it when you want to                                                                                   |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `transcribe-audio-and-video-to-text` | transcribe audio or video to text (a file, voice note or public link) and download it as docx, pdf or txt |
| `add-subtitles-to-video`             | add subtitles or captions to a video, style them, export srt, vtt, stl or a video with burned-in captions |
| `translate-video-and-audio`          | translate a video, audio or transcript into 80+ languages as subtitles or a document                      |
| `video-summary-and-highlights`       | summarize a video or podcast and find its best quotes, with links to each moment                          |
| `meeting-notes-and-follow-up`        | get meeting notes with decisions and action items, then send the follow-up or share the transcript        |
| `meeting-prep`                       | prepare for a call from your past recordings with the same people                                         |
| `ai-notetaker-setup`                 | check which meetings the AI notetaker records, pick the summary template, find out why it missed one      |
| `research-across-recordings`         | find themes and exact quotes across many interviews or calls                                              |
| `clean-up-transcript`                | name speakers, fix misheard names and terms, and save them in a glossary                                  |
| `batch-process`                      | run one job on a whole folder or list of files                                                            |
| `account-and-settings`               | change a setting, or find where something is in the app                                                   |
| `getting-started`                    | check the connection and see what your account can do                                                     |

When you ask for something that spends minutes from your plan (a new transcription, subtitles for a new file, a translation), the assistant starts it and tells you that it uses minutes. It asks first when it suggests the job itself, when the job may not fit the minutes you have left, when it covers several files, or when it would replace existing work.

## Install

You need a HappyScribe account. The connector signs you in with OAuth the first time a tool is used.

**Claude Code**

```sh
claude plugin marketplace add happyscribe/agent-plugin
claude plugin install happyscribe@happyscribe
```

The plugin adds the HappyScribe connector (`https://www.happyscribe.com/mcp`) and the twelve skills.

**Claude.ai and Claude Desktop**

Add HappyScribe from the connector directory (Settings > Connectors). Its guides are available through `get_guide`.

**ChatGPT and Codex**

Install HappyScribe from the plugin directory.

**Cursor, VS Code, Codex CLI and other agents**

```sh
npx skills add happyscribe/agent-plugin
```

Then add the MCP server `https://www.happyscribe.com/mcp` (streamable HTTP, OAuth) in your client's MCP settings.

## What the tools can do in your name

The connector works in your own HappyScribe account, with your own rights there. When you ask, it can:

- **Send:** email people an invitation to a file or to your workspace, and send the notetaker into a Zoom, Google Meet or Microsoft Teams call, where everyone sees it join. It can also change which meetings the notetaker joins on its own.
- **Publish:** turn the public link of a file on or off. Anyone with the link can open the file.
- **Change access:** give someone view or edit rights to a file, lower them or take them back, and move files between folders, which can change who sees them.
- **Delete:** move files to the trash, delete empty folders and summary templates, cancel workspace invitations and call the notetaker off. It cannot delete a file permanently.
- **Overwrite:** edit transcript text, speaker names, titles, summaries, notes, contacts and glossaries, transcribe a file again, and replace its subtitles.
- **Use your minutes:** transcriptions, subtitles for new files and translations use minutes from your plan. It cannot buy anything or make payments.

## Data

The skills are plain text: no scripts, hooks or background programs. The package talks to one service, the HappyScribe connector, which works in your own HappyScribe account.

No tool collects your conversation. One tool, `request_missing_capability`, can tell the HappyScribe team that a feature is missing, so they know what to build. The assistant asks you first. It sends one general sentence about the feature and its area, never your messages, a summary of the chat or your files.

## Support

Questions and bugs: support@happyscribe.com or [help.happyscribe.com](https://help.happyscribe.com). Privacy: [happyscribe.com/privacy](https://www.happyscribe.com/privacy).

## License

MIT
