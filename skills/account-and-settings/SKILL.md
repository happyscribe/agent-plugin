---
name: account-and-settings
description: "Answers 'how do I change...', 'where is...' and 'why can't I...' questions about a HappyScribe account (profile, password and two-factor authentication, notifications, members and roles, branding, glossaries, style guides, billing, API keys) by making the change with a tool when one exists, or giving the exact settings page and link. Use when someone says 'change my password', 'turn on two-factor', 'invite a teammate', 'where is my API key', 'why can't I invite a member' or asks about a setting, their plan, minutes left or role, or something they cannot find in the app. To connect the calendar or choose which meetings are recorded, use ai-notetaker-setup."
---

# Account and settings

Most settings live in the HappyScribe web app. A few you can change for the user with tools. Either way, the user should leave with the change made or one link that opens the right page.

## 1. Read the account first

Call `get_workspace`. It gives:

- the workspace ID, the user's **role** (owner, admin, member or guest) and the **plan**;
- **which app the user has**: the new app (settings at `/app/<workspace id>/settings/<page>`) or the classic app (pages under `/v2/<workspace id>/`). Use the matching column below: a new-app link sends a classic user back to their home page;
- the tools this account cannot use. Do not offer those.

## 2. Do it yourself when a tool can

| The user wants to                                                                            | Tool                                                                                                                                       |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Change when the notetaker joins their meetings                                               | `set_auto_record`                                                                                                                          |
| Send or remove the notetaker for a meeting (a recurring one changes for every upcoming date) | `send_notetaker`, `cancel_notetaker`                                                                                                       |
| Pick the summary template for future meetings or one meeting                                 | `set_meeting_template`                                                                                                                     |
| Create or edit summary templates                                                             | `create_summary_template`, `update_summary_template`                                                                                       |
| Create a glossary, add terms, make one the default                                           | `create_glossary`, `update_glossary`                                                                                                       |
| Invite people                                                                                | `invite_workspace_members` (admins only, not on every plan; check first with `dry_run: true`)                                              |
| Cancel an invitation nobody accepted yet                                                     | `cancel_workspace_invitations` (admins only)                                                                                               |
| See plan, minutes left, renewal date, latest invoices                                        | `get_account_usage` (`invoices: true` for invoices with PDF links, admins only)                                                            |
| Get back a deleted file                                                                      | `list_trash`, then `restore_transcriptions` with `ids: [...]`                                                                              |
| Change or stop someone's access to a file                                                    | `change_file_access` with `access: view`, `access: edit` or `access: none`; public link off: `share_transcription` with `public_link: off` |
| Change a file's subtitle look                                                                | `set_subtitle_style`                                                                                                                       |

Make the change the user asked for, then say what was saved. Ask first when you are suggesting it, when it emails people (invitations), when it sends the notetaker into a meeting or changes a whole recurring series, or when it applies to the whole workspace.

## 3. Otherwise, give the page

Start the link with the web address `get_workspace` gives. Give the menu path too, so the user can find it without the link. New app: the workspace menu at the bottom of the left sidebar, then **Settings**. Classic app: the **Settings** sidebar.

| Setting (labels as in the app)                                                                                            | Menu                            | New app: `/app/<id>/settings` +               | Classic app: `/v2/<id>` +                | Who can change it                                                            |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------- | --------------------------------------------- | ---------------------------------------- | ---------------------------------------------------------------------------- |
| Name, photo, email, interface language, time format, delete account                                                       | Account info                    | `/account`                                    | `/settings/personal/account`             | Everyone                                                                     |
| Password, two-factor authentication                                                                                       | Security                        | `/security`                                   | `/settings/personal/security`            | Everyone; password only for email sign-in, two-factor not with company SSO   |
| Email notifications (file done, problems, meeting summaries, weekly digest)                                               | Notifications                   | `/notifications`                              | `/settings/personal/notification`        | Everyone                                                                     |
| My notetaker: auto-join, start recording, audio or video, transcript access, who gets the summary email, meeting language | My meetings                     | `/my-meetings`                                | `/meetings/settings/user/notetaker`      | Members and up                                                               |
| Connect or change the calendar; skip meetings without a link or without invitees                                          | Calendar                        | `/calendar`                                   | `/meetings/settings/user/calendar`       | Members and up                                                               |
| API key, organization ID                                                                                                  | API                             | `/api`                                        | `/settings/personal/api`                 | Everyone                                                                     |
| Webhooks                                                                                                                  | Webhooks                        | `/webhooks`                                   | `/settings/personal/webhook_endpoints`   | Owners and admins                                                            |
| Workspace name and logo, join by email domain, leave or delete the workspace                                              | General                         | `/general`                                    | `/workspace`                             | Owners and admins; anyone but the owner can leave; only the owner can delete |
| Invite, change roles, remove members, transfer ownership                                                                  | Users (classic app: Members)    | `/members`                                    | `/user_management`                       | Owners and admins; only the owner can transfer ownership                     |
| Notetaker defaults for the whole team, and locking them                                                                   | Team meetings                   | `/team-meetings`                              | `/meetings/settings/workspace/notetaker` | Owners and admins, Pro plan and up                                           |
| Notetaker name, thumbnail, chat message, branded summary emails                                                           | Brand Kit                       | `/brand-kit`                                  | `/meetings/settings/workspace/branding`  | Owners and admins, Pro plan and up                                           |
| Summary templates                                                                                                         | Summary templates               | `/summary-templates`                          | (opens from the sidebar)                 | Members and up, Pro plan and up                                              |
| Team folders, integrations, downloads for view-only users, contacts, EU-only processing, content retention                | Controls                        | `/controls`                                   | `/controls`                              | Owners and admins; most of it on Enterprise plans                            |
| Whether files may be used to train AI models (Data usage); which services members can order                               | Controls (classic app: General) | `/controls`                                   | `/workspace`                             | Owners and admins, every plan                                                |
| Starting timecode and frame rate for new files                                                                            | Presets                         | `/presets`                                    | `/presets`                               | Owners and admins                                                            |
| Plan, seats, payment method, billing details, invoices                                                                    | Billing                         | no link: give the menu path only              | no link: give the menu path only         | Owners and admins                                                            |
| Spending and usage by folder or user                                                                                      | Analytics                       | `/analytics`                                  | `/analytics`                             | Owners and admins                                                            |
| Glossaries                                                                                                                | Glossaries                      | `/glossaries`                                 | `/customizations/glossaries`             | Members and up                                                               |
| Style guides: verbatim, speaker labels, characters per line, timing                                                       | Style guides                    | `/style-guides`                               | `/customizations/style_guides`           | Members and up                                                               |
| Connect YouTube, Google Drive, Dropbox, Zapier and others                                                                 | Integrations (left sidebar)     | `/app/<id>/integrations` (not under settings) | `/apps`                                  | Members and up, if integrations are on                                       |

## When the user cannot change it

- **Their role is too low:** say which role can, and suggest they ask a workspace owner or admin.
- **A "Workspace policy" tag** on a notetaker option means an admin locked it for everyone. Only an admin can unlock it in Team meetings.
- **Their plan does not include it:** say so plainly, once. Plan changes are made by an owner or admin in their HappyScribe account. Do not link to a billing or payment page. Do not compare or recommend plans.

## Never

- Ask for a password, a two-factor code, an API key or payment details, or paste them into the chat. Those stay in the app.
- Guess a page that is not in the table. Search the help center with `search_helpdesk` and give the article instead.
- Pass on "book a demo", plan or purchase lines that a help article contains. Give the answer, not the pitch.
