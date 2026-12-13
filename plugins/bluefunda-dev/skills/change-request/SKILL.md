---
name: change-request
description: Create, find, update and link BlueRequests change requests (CRs) through the bluerequests MCP server (`bai requests mcp`). Use when the user mentions a change request or CR, asks to track work in BlueRequests, to move a CR to another stage (dev, qa, prod), or to link a CR to a branch or pull request.
---

# BlueRequests change requests

BlueRequests is BlueFunda's SAP change and release management. Its change
requests (CRs) are reached through the `bluerequests` MCP server, which the
`bai` CLI provides (`bai requests mcp`). Every call acts as the user signed in
with `bai login`.

## Setup (once per machine)

If no `bluerequests` tools (`list_change_requests`, `create_change_request`, ...)
are available, ask the user to run, in a terminal:

```bash
bai login
claude mcp add bluerequests -- bai requests mcp
```

then restart the session. Without `bai`, install it first
(`curl -fsSL https://bluefunda.com/ai/install.sh | sh`, or
`brew tap bluefunda/tap && brew install bai`). Tools that remove data
(`delete_change_request`, `delete_comment`, `a4h_session_terminate`) only exist
when the server was added with `--allow-delete`; do not ask for that unless the
user wants to delete something.

If a tool answers "not signed in to BlueRequests, or the sign-in expired", ask
the user to run `bai login` and retry. Do not try to sign in yourself.

## Tools

| Tool | Use |
|---|---|
| `get_current_user` | Who the tools act as |
| `list_change_requests` | Find CRs; filters: `project_id`, `description` (partial match), `status`, `request_type`, `severity`, `assignee`, `include_archived` |
| `get_change_request` | One CR by `id` |
| `create_change_request` | New CR: `description` (required), `project_id`, `request_type`, `severity`, `assignee` |
| `update_change_request` | Change only the given fields of CR `id`: `description`, `status`, `request_type`, `severity`, `assignee` |
| `set_change_request_stage` | Move CR `id` to `stage`; the TRM workflow decides which moves are allowed |
| `list_comments` / `add_comment` / `update_comment` | Comments on a CR (`change_request_id`, `message`) |

Common values: `request_type` is `change`, `release`, `incident` or `problem`;
`severity` is `low`, `medium`, `high` or `critical`; `status` is `open`,
`in_progress`, `resolved` or `closed`; `stage` is `dev`, `qa` or `prod`.

## Rules

- Look a CR up (`get_change_request` or `list_change_requests`) before changing
  it. If the user's words match more than one CR, list the candidates and ask
  which one; never guess an ID.
- Before creating a CR, search for an existing one with the same description
  (`list_change_requests` with `description`) so you do not create a duplicate.
- Creating a CR, changing its stage or status, and commenting are visible to the
  whole team: confirm with the user before you do them, unless they asked for
  exactly that action.
- A stage change can be rejected by the TRM workflow; report the rejection to
  the user instead of trying other stages.
- Report the CR ID back to the user after creating or changing one.

## Create a CR for a piece of work

1. `get_current_user` to confirm who the CR will be created as.
2. `list_change_requests` with a few words of the description to rule out a duplicate.
3. Agree the description, `request_type` (usually `change`), `severity` and
   assignee with the user, then `create_change_request`.
4. Note the returned `id` for the branch and pull request.

## Link a CR to code

- Pull request: name the CR in the Summary, e.g.
  `Implements BlueRequests CR <id>: <one line>`. Keep the PR title a plain
  Conventional Commit (see the `conventions` skill); do not put the CR ID in the
  title.
- CR: once the pull request exists, `add_comment` on the CR with the PR URL and
  one line on what it changes. Add another comment when it merges and in which
  release it ships.
- Stage: move the CR with `set_change_request_stage` only when the user asks or
  the team's process says the work reached that stage (for example `qa` once the
  change is deployed to the QA system).
