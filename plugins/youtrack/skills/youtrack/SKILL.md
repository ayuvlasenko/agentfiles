---
name: youtrack
description: Work with YouTrack issues through the bundled `yt` CLI, against the YouTrack configured for the current project. Read an issue with its comments, download and look at its screenshots and other attachments, trace its change history, search with the YouTrack query language, list project fields and saved searches. Only when the user asks, add a comment or apply a command (status, assignee, tag, link). Use it whenever the user mentions a YouTrack issue by ID (PROJ-123, 2PRJ-45) or by a YouTrack link, asks to look up, find, list, filter or summarize issues or comments, asks for "my open tasks", tasks by status, sprint, tag, assignee or date, asks what a ticket's screenshot shows or when a ticket changed status or assignee, asks to comment on a ticket, move it to another status, assign, tag or link it, or when work on a branch like feature/PROJ-123-... needs the ticket text.
---

# YouTrack

The CLI is `scripts/yt` in this skill's directory. Run it as `bash <skill directory>/scripts/yt <command>`, with the absolute path of this skill's directory. Below it is written as `yt`.

## Configuration

`yt` needs the address of the YouTrack and a token. It takes each from the first place that has it:

1. The environment variables `YOUTRACK_URL` and `YOUTRACK_TOKEN`.
2. The `[env]` of the mise config of the current directory, for example `mise.local.toml` in the project root. `yt` reads it with `mise env` itself, so this works even when the shell has not activated mise.
3. For the token only: the macOS Keychain (service `youtrack-mcp`), then the file `~/.config/youtrack/token`.

So `yt` works inside a project that configures YouTrack. Elsewhere it fails with "No YouTrack configured for <dir>". That happens in a scratch directory or in a worktree without the project's local mise config. Then take the values from a place that has them and pass them in the environment:

```bash
YOUTRACK_URL=https://youtrack.example.com yt issue PROJ-123
YOUTRACK_URL=$(cd <project dir> && mise env --json | jq -r .YOUTRACK_URL) yt issue PROJ-123
(cd <project dir> && yt issue PROJ-123)
```

The last form takes both the address and the token from that project. When you do not know which project or YouTrack an issue belongs to, ask the user.

Never print, log or pass the token on. Do not echo `YOUTRACK_TOKEN`, do not show the output of `mise env`, and do not read the token file or the Keychain entry yourself.

## Commands

| Need | Command |
| --- | --- |
| One issue in full: fields, links, attachments, description, comments | `yt issue PROJ-123` or `yt issue <link>` |
| Download attachments | `yt attachments PROJ-123 <dir> [name regex]` |
| Change history: status, fields, links, tags, attachments, comments | `yt history PROJ-123` |
| Issues that match a query | `yt search '<query>' [N]` (N defaults to 20) |
| Fields of a project with their allowed values | `yt fields PROJ` or `yt fields PROJ-123` |
| Saved searches | `yt saved` (your own), `yt saved '<name regex>'` (all visible) |
| Add a comment | `yt comment PROJ-123 <file>`, or the text on stdin |
| Apply a command | `yt command [--check] PROJ-123 '<command>'` |
| Any other read, raw JSON | `yt get '/api/...?fields=...'` |
| Token check | `yt me` |

## Reading an issue

Descriptions and comments are long, and the latest decisions usually sit in the last comments. Read an issue once and work from what you read. When it is long or you will come back to it, save it to a scratch file (`yt issue PROJ-123 > <scratchpad>/PROJ-123.md`) and read that file in parts. Do not pipe `yt issue` into `head`: that cuts off the comments and hides the exit code.

`yt search` prints one tab-separated line per issue:
`ID  states  assignee  updated  summary  links`.
`states` lists every state field joined with ` / `, for example a ticket status and a product status. `links` lists links as `<link name> <ID>`, for example `depends on PROJ-120, subtask of PROJ-100`, or `-`.

Fields are often empty: no assignee, no sprint, no links. Treat `-` as "unknown", not as "none". When the order of work or a dependency matters, read the descriptions too.

### Screenshots and other attachments

Bug reports often say little more than "see the screenshot". The error text, the request ID, the broken screen or the expected layout is in the image. An image shows up in a description or comment as `![](Screenshot_1029.png){width=291px}`. The `## Attachments` section of `yt issue` lists each file once, with its size and where it is attached: `issue`, or `comment by <author> <date>`, matching the header of that comment.

When an attachment bears on the task, download it and look at it before you draw conclusions. That covers a bug to reproduce, an error to trace, a layout to match, a log or a data file:

```bash
yt attachments PROJ-123 <scratchpad>/PROJ-123
```

It prints one tab-separated line per file: `local path  size  where`. Open an image with the Read tool, which shows it to you. When an issue carries many or large files, pass a case-insensitive regex to fetch only the ones you need, for example `'Screenshot_10(29|30)'`. A repeated file name with different content gets the attachment ID as a prefix.

Skip the attachments only when the text alone settles the question. When you report on an issue whose images you did not open, say so.

### History

`yt history` prints a timeline, oldest first: `time  author  field: old -> new`. A `+` or `-` marks a value that was added or removed. It answers questions such as when an issue went to review, who reassigned it, which link or tag appeared when, and what happened around a given comment. For a description edit it shows only that the edit happened and the length before and after. Read the current text with `yt issue`.

## Queries

Search by criteria with the YouTrack query language. Combine terms with spaces. Put a multi-word value in `{}`. Exclude a value with a leading `-`.

| Criterion | Query |
| --- | --- |
| My open issues | `for: me #Unresolved` |
| Project and state | `project: PROJ State: {In Progress}` |
| Free text in a project | `project: PROJ payment timeout` |
| No assignee | `project: PROJ #Unassigned #Unresolved` |
| Field is empty | `has: -<field name>` |
| Tag | `tag: {to be tested}` or `#<tag>` |
| Links of one issue | `links: PROJ-123` |
| Dependencies | `Depends on: PROJ-123`, `Subtask of: PROJ-100`, `Parent for: (#Unresolved)` |
| Dates | `updated: Today`, `updated: {This week}`, `created: {minus 7d} .. Today`, `created: 2026-10-01 .. 2026-10-21` |
| I commented | `commenter: me` |
| Several IDs | `issue id: PROJ-123, PROJ-124` |
| Sort | append `sort by: updated desc` |

Field names and values belong to the particular YouTrack and are often localized: the status field may have another name than `State`, with values in another language. Before you filter on a field or set one that you have not seen in this session, run `yt fields <project>`. It lists every field of the project with its type and its allowed values, and users as `Full Name (login)`. Do not guess a field name: a wrong name returns an error or matches nothing.

When the user refers to a team's standard search, look for it with `yt saved '<part of the name>'`. It prints `name  owner  query`. Run its query with `yt search`, or adapt it.

When the user describes the criteria in words ("my tasks in review this sprint"), build the query, run it, and show the query you used together with the result. Then the user can correct it.

## Writing to an issue

`yt comment` and `yt command` change a shared tracker. Every watcher gets a notification, and a status change moves the card on the team's board. So write only when the user asked for this change in the current conversation. Finishing the code, opening an MR, or reading the ticket is not such a request.

The user must know the exact content before it is sent:

- When the user dictated the change itself ("move PROJ-123 to review", "assign it to me", "post this comment: …"), the request is the go. Run it and report the result.
- When you wrote the comment text or chose the command yourself, show the exact text or command as the final message of your turn and wait for the go.

### Comments

Comments are Markdown. Pass the text as a file or as a quoted heredoc, so that the shell leaves `$`, backticks and quotes alone:

```bash
yt comment PROJ-123 <<'EOF'
Fixed in <MR link>: the handler now retries on 429.
EOF
```

It prints the link to the new comment.

### Commands

A command uses the syntax of the YouTrack command dialog. Take the field names and values from `yt fields`. A multi-word value goes without braces here, unlike in a query.

| Change | Command |
| --- | --- |
| Status | `State In Progress`, with the name of the status field |
| Assignee | `Assignee <login>`, `Assignee me` |
| Several fields at once | `State In Progress Assignee me` |
| Multi-value field | `<field> <value>`, `remove <field> <value>` |
| Tag | `tag <name>`, `untag <name>` |
| Link | `relates to PROJ-124`, `subtask of PROJ-100`, `depends on PROJ-120` |
| Remove a link | `remove relates to PROJ-124` |

`yt command` first asks the server to parse the command. This is the same check that the command dialog does, and it changes nothing. It prints what each part will do, one line per part, in the language of the YouTrack. If any part fails, it prints `ERROR: …` and applies nothing. `--check` stops after this step. Use it to verify a command before you show it to the user. After applying a command, `yt command` prints the issue's search line with its new state.

Read the parsed lines before you apply. `tag <name>` with an unknown name creates a new tag, and the parsed line says so. When you meant an existing tag, fix the name.

## Rules

- The ID in a branch name like `feature/PROJ-123-...` is the issue ID. Pass it to `yt` as it is.
- Use the token only through `yt`. Do not call the API with `curl` yourself. `yt` writes only comments and commands. When the user asks for another change, such as editing the description, uploading a file or deleting something, say that `yt` cannot do it.
- On an error the script prints the API answer to stderr and exits non-zero.
  - "No YouTrack configured for <dir>": see Configuration.
  - "No YouTrack token found" or HTTP 401: the token is missing, expired or revoked. Ask the user to create a token in YouTrack (Profile, Account Security, Tokens, scope YouTrack) and to run `bash <skill directory>/scripts/yt login` in a terminal inside the project, with the absolute path filled in. `yt login` reads the token interactively, so never run it yourself.
  - HTTP 403 on a write: the user has no permission for that change in that project. Report it, and do not look for a way around it.
