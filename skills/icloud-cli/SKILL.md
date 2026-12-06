---
name: icloud-cli
description: Use the shared authenticated Linux iCloud CLI for Apple Reminders and Calendar read/write operations, and Find My reads. Load for reminders, tasks, calendar events, iCloud access or authentication troubleshooting. All local agents reuse one Apple session.
---

# Shared iCloud CLI

## Location and access

Local agents should use one administrator-configured CLI installation and shared session under the same OS service account. Do not install another client, copy credentials/session files, or authenticate separately per agent.

Executable: `icloud-cli` on the configured PATH.

Invoke through an available `exec` or `bash` tool. Use the configured executable (an absolute installation path is preferred for unattended jobs). This is a local CLI, not a remote HTTP API. Remote instances need an authenticated service/bridge; network routing alone does not confer auth.

## Procedure

1. Load this skill and check command syntax with `--help` when needed. For non-sensitive installation checks run `icloud-cli --version` and `login --help`.
2. For a requested read, run the relevant command using JSON output where useful. Read only data needed for the request; do not dump credentials, session files, or unrelated personal data.
3. Before writes resolve the exact target list/calendar and item ID. Use fetched IDs rather than guesses. Editing existing items preserves omitted fields. Do not move items or delete/complete arbitrary records. User authorization is needed for the actual operation; skill access is not blanket permission to mutate data. Ask before destructive operations unless explicitly requested.
4. Perform the requested mutation once. Read the specific item afterward to verify. If the mutation times out or verification fails, inspect state before any retry; it may already have happened.
5. Report the actual result and any backend limitation. Never call offline tests proof of live Apple behavior.

## Reminders (Linux CloudKit backend)

Feature availability depends on Apple and the backend version; validate operations against your account before unattended use.

```bash
icloud-cli --format json reminders lists list
icloud-cli --format json reminders list
icloud-cli --format json reminders list --list 'Shopping' --completed
icloud-cli reminders add --title 'Buy milk' --list 'Shopping'
icloud-cli --format json reminders show '<reminder-id>'
icloud-cli reminders update '<reminder-id>' --title 'Buy oat milk' --priority 1 --flagged
icloud-cli reminders update '<reminder-id>' --description '' --clear-due
icloud-cli reminders complete '<reminder-id>'
icloud-cli reminders uncomplete '<reminder-id>'
icloud-cli reminders delete '<reminder-id>'
```

Check `reminders --help` / subcommand help for current syntax. Priority is 0 none, 1 high, 5 medium, 9 low. Bare due dates are all-day; timed inputs without an offset are treated as UTC, not laptop local time. Use an explicit offset for instants. Updating a due date resets its timezone; unrelated edits retain it. Recurrence/alarms/attachments/list moves are not exposed. Completing a recurring reminder is not verified to create the next occurrence.

## Calendar (shared Apple web session, not separate CalDAV credentials)

```bash
icloud-cli --format json calendar list --from today --to tomorrow
icloud-cli --format json calendar show '<event-id>' --calendar 'Personal'
icloud-cli calendar add --title 'Meeting' --start '2026-12-10 10:00' --end '2026-12-10 11:00' --calendar 'Personal'
icloud-cli calendar update '<event-id>' --experimental --calendar 'Personal' --title 'Revised meeting'
icloud-cli calendar delete '<event-id>' --calendar 'Personal'
```

Calendar updates remain experimental and Apple-unverified. Use only disposable test events with explicit user opt-in, not ordinary production calendar edits. Read-only/recurring/meeting/alarm/attachment events are refused. Update read-back confirms requested fields but does not prove atomic conflict rejection. Dates are wall-clock in the existing event timezone; offset inputs are rejected. All-day boundaries must be midnight with exclusive end. `--calendar` for show/update/delete selects the existing calendar, not a move. Without it discovery is limited to +/-365 days. No separate CalDAV/app-specific password is required or permitted as a silent fallback.

## Authentication / failures

```bash
icloud-cli status --session-only
```

This checks local session presence only, not live validity, without keyring/network access. Session files are private but not encrypted; never read or print them. If authentication expires, ask the user to run via their own SSH terminal:

```bash
ssh -t <service-account>@<reachable-host>
icloud-cli login --no-store
```

The route/hostname can be replaced by any reachable address. User enters the normal Apple password and 2FA privately; never request them in chat or tool arguments. No-store saves only sensitive session tokens and cannot renew the password unattended. Default login uses an available secure OS keyring with no plaintext fallback. `logout --local-only` clears local sessions without touching saved passwords or caches; don't log out shared agents without explicit user request.

- `TRY_AGAIN_LATER` / indexing / throttling: respect Apple's retry delay, no immediate loop or full-sync fallback. A failure is not an empty list. For future agent retries use cron, not sleep/poll loops.
- `-900007`: initial SRP refusal, exact meaning undocumented; not proof of wrong password. Avoid repeated sign-ins and ask user to check browser access; don't disable account security or delete session files.
- Error response or uncertain write: do not blindly retry. Redact raw Apple response bodies/identifiers from reports when unnecessary.

## Other services / limits

Find My read: `icloud-cli --format json findmy list`. Location is sensitive; fetch only on request. Sound/Lost Mode are disruptive and require explicit authorization.
Notes CLI is currently disabled under unified auth even though updated pyicloud has a possible Notes backend; do not use IMAP or request a second password. Messages require BlueBubbles, not this CLI (use your approved messaging integration). Mail/Contacts/Drive/Photos are not exposed by this installed CLI. Don't infer support just from pyicloud dependency capabilities.
