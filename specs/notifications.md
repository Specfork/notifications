# Notifications

**Status:** Draft · **Prefix:** NTFY

## Purpose

One inbox per user for everything requiring specs want to tell them, delivered in-app and by email.

## Data model

| Entity | Field | Type | Required | Limits |
|---|---|---|---|---|
| Notification | id, user, type, subject, title, count, created_at, updated_at | id, id, text, ref, text, int, time, time | yes | type defined by the requiring spec; subject `{kind, id}`; title ≤ 200 chars; count ≥ 1, default 1; one unread per `(user, type, subject)` |
| Notification | actor, body, read_at, archived_at, snoozed_until | id, text, time, time, time | no | body ≤ 2,000 chars |
| Preference | user, type, channel, mode | id, text, enum, enum | yes | channel `in_app`, `email`; mode `on`/`off` for in-app, `off`/`instant`/`daily` for email; default from the requiring spec |
| UserSettings | digest_time | time of day | yes | default 08:00 in the user's time zone |
| EmailSend | notification, attempt, state, at | id, int, enum, time | yes | attempt 1–4; state `sent`, `retrying`, `failed` |

## Requirements

| ID | Requirement | Verified by |
|---|---|---|
| NTFY-1 | Notification: `{id, user, type, subject {kind, id}, actor?, title (≤ 200), body? (≤ 2,000), count, created_at, updated_at, read_at?, archived_at?, snoozed_until?}`. `type` values and their recipients come from the requiring spec. | given a notification of type `made_up` that the requiring spec does not define, when it is created, then the answer is `type_unknown` |
| NTFY-2 | At most one unread notification per `(user, type, subject)`: a new event updates it (`count + 1`, latest actor, `updated_at`) instead of adding another. | given two comments by different people on item 7, when `ann` opens her inbox, then there is one notification for item 7 with `count` 2 and the second commenter as actor |
| NTFY-3 | The actor is never notified about their own action. | given `ann` comments on her own item, when her inbox is read, then no notification was added |
| NTFY-4 | Inbox: newest `updated_at` first; filters `unread`, `archived`, `snoozed`; cursor pagination, 50 per page; unread count shown. | given 120 unread notifications, when the inbox is paged, then there are 3 pages of 50, 50 and 20 and the unread count is 120 |
| NTFY-5 | Mark read or unread, mark all read, archive and unarchive; archived notifications leave the inbox but stay searchable. | given 7 unread notifications, when "mark all read" is used, then the unread count is 0 |
| NTFY-6 | Snooze until a time (in the user's `@specfork/auth:AUTH-1` time zone): hidden until then, then back on top as unread. A new event for a snoozed notification updates it (NTFY-2) but does not bring it back early. | given a notification snoozed until 09:00 tomorrow, when a new event for the same subject arrives today, then it stays hidden with `count` 2; when 09:00 comes, then it is on top and unread |
| NTFY-7 | Preferences per `(type, channel)`, channels `in_app` and `email`; defaults set by the requiring spec. For a type it marks `required`, the in-app channel can't be turned off; its email can, unless the requiring spec marks the email required too (e.g. security notices). | given email turned off for type `comment`, when a comment event arrives, then no email is sent and the notification is in the app |
| NTFY-8 | Email per type: `off`, `instant` (sent within 1 minute) or `daily` (one digest per local day at `digest_time`, default 08:00, skipped when nothing is new). | given type `comment` set to `daily` and 3 notifications on one local day, when 08:00 comes next day, then one email lists all 3 |
| NTFY-9 | Every email has a one-click unsubscribe (RFC 8058) that turns off email for that type only. An email the requiring spec marks required (NTFY-7) has no unsubscribe link and says in one line why it can't be turned off. | given the unsubscribe link of a `comment` email, when it is opened, then email for `comment` is off and email for `mention` is unchanged |
| NTFY-10 | A failed email is retried after 1, 5 and 30 minutes, then marked failed; in-app delivery never depends on email. | given the mail server is down, when a notification is created, then 3 retries happen after 1, 5 and 30 minutes, the email is marked failed and the notification is in the app |
| NTFY-11 | Open sessions see new notifications and the unread count within 5 seconds, with no reload. | given an open session, when a notification is created for that user, then the unread badge changes within 5 s without a reload |
| NTFY-12 | Retention: read and archived notifications are deleted after 90 days, unread after 365. | given a notification read 91 days ago, when the inbox is searched, then it is gone |
| NTFY-13 | When the subject is deleted, its notifications are deleted; when a user loses access to it, they are hidden. | given item 7 is deleted, when the inbox is read, then no notification about item 7 remains |
| NTFY-14 | The inbox can be filtered by `type` and by a scope the requiring spec defines (e.g. project); unread counts are available per type and per scope. | given notifications in projects A and B, when the inbox is filtered by project A, then only A's are listed and the per-scope unread count for A matches |
| NTFY-15 | Mark read for a subject: every notification of the user about that subject becomes read; requiring specs call it when the user opens the subject. | given 3 unread notifications about item 7, when the user opens item 7, then all 3 are read |

## Examples

- 2 comments on item 7 by different people → 1 notification, `count` 2
- own comment on own item → no notification
- 120 unread → pages of 50, 50, 20
- snoozed until 09:00, new event before then → still hidden, `count` 2
- `daily`, 3 notifications → 1 email at 08:00
- mail server down → retries after 1, 5 and 30 min, then `failed`; still in the app
- read 91 days ago → deleted

## Out of scope

- Mobile and web push, SMS, chat integrations: later channels.
- Per-subject subscribe/unsubscribe (watching): the requiring spec decides recipients.

## Decisions

- Grouping by `(user, type, subject)` keeps busy items from flooding the inbox.
- Email digests are per type so urgent types can stay instant.
- 0.2: a snooze holds against new events (NTFY-6); otherwise a busy item cannot be snoozed at all.
- 0.2: `required` means the in-app notification cannot be turned off. Email stays the user's choice unless the requiring spec also requires the email, and then the email carries no unsubscribe link (NTFY-7, NTFY-9); before, the two rows contradicted each other.
