# gh-notify-await

A GitHub CLI extension that waits for notifications, then prints a structured description of what happened.

If matching notifications already exist, returns immediately. Otherwise polls until new notifications arrive.

Designed for coding agents that need to react to incoming notifications.

## Install

```
gh extension install juanibiapina/gh-notify-await
```

## Usage

```
gh notify-await [flags]
```

**Flags:**

| Flag | Default | Description |
|------|---------|-------------|
| `--repo <owner/repo>` | all repos | Only match notifications from this repo |
| `--reason <reason>` | all reasons | Only match this reason (mention, review_requested, etc.) |
| `--type <type>` | all types | Only match this subject type (PullRequest, Issue, etc.) |
| `--participating` | false | Only notifications where you're directly involved |
| `--interval <seconds>` | `60` | Poll interval (minimum 10) |
| `--timeout <seconds>` | none | Max wait time (exit 1 if exceeded) |
| `--help` | - | Show help |

**Exit codes:**

| Code | Meaning |
|------|---------|
| 0 | Notification(s) found, description printed to stdout |
| 1 | Timeout exceeded, or runtime error |
| 2 | Bad arguments or usage error |

## Examples

Wait for any notification:

```
gh notify-await
```

Wait for mentions only:

```
gh notify-await --reason mention
```

Wait for PR notifications from a specific repo:

```
gh notify-await --repo owner/repo --type PullRequest
```

Wait with a 5-minute timeout, checking every 30 seconds:

```
gh notify-await --interval 30 --timeout 300
```

Only notifications where you're directly involved:

```
gh notify-await --participating
```

## Example output

```
## Notification 1
Repository: owner/repo
Subject: Fix nil check in parser (PullRequest)
Reason: review_requested
Thread ID: 23402695800
Updated at: 2026-03-30T13:31:05Z
URL: https://github.com/owner/repo/pull/42

### Latest activity
Comment by @reviewer (id: 4153462662)
URL: https://github.com/owner/repo/pull/42#issuecomment-4153462662
Created at: 2026-03-30T13:30:00Z
Body:
LGTM, but please fix the nil check on line 42.

## Notification 2
Repository: owner/repo
Subject: Don't mind me (Issue)
Reason: mention
Thread ID: 23396971921
Updated at: 2026-03-30T09:12:09Z
URL: https://github.com/owner/repo/issues/9

### Latest activity
Comment by @user (id: 4153462663)
URL: https://github.com/owner/repo/issues/9#issuecomment-4153462663
Created at: 2026-03-30T09:11:46Z
Body:
@you Could you take a look at this?
```

## Use with a coding agent

The output is plain text structured for machine consumption. Every notification includes thread IDs, comment IDs, and URLs so an agent can make follow-up API calls.

A typical agent workflow:

1. Run `gh notify-await --participating` to block until a notification arrives
2. Parse the output to understand what happened
3. Use `gh api` with the provided IDs to respond, triage, or take action
4. Loop back to step 1

## How it works

1. **Fetch**: Gets current notifications via the GitHub Notifications API.
2. **Filter**: Applies client-side filters (`--repo`, `--reason`, `--type`). The `--participating` flag is applied server-side.
3. **Check**: If any notifications match, fetches the latest activity content for each and prints the structured output.
4. **Poll**: If no notifications match, sleeps for the interval and checks again.

The extension uses only `gh` CLI commands and `jq`. No external dependencies beyond what `gh` already provides.

### Notification reasons

Common values for `--reason`: `mention`, `review_requested`, `subscribed`, `ci_activity`, `author`, `comment`, `assign`, `team_mention`.

### Subject types

Common values for `--type`: `PullRequest`, `Issue`, `CheckSuite`, `Commit`, `Release`, `Discussion`.

### Rate limits

Each poll cycle makes 1 API call. When notifications are found, it makes 1 additional call per notification (up to 10) to fetch the latest activity content. With the default 60-second interval, this is well within GitHub's rate limits.

## License

MIT
