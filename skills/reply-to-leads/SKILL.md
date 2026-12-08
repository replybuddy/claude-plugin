---
name: reply-to-leads
description: Use when a manager wants help writing first, from their personal Telegram or MAX account, to people who left a request and expect a manager to contact them — "write to everyone who filled in the form today", "here are the requests from the expo, message them from my Telegram", "the AI should text new leads from my account", "how many leads did we reach this week". Covers where the requests come from, the first message the AI writes or the manager sends, the pace of each account and the warnings to watch.
---

# Manager's assistant: reply to requests through a personal account

People who leave a request on a website form, a ReplyBuddy lead form or at an event expect a manager to write to them. A manager's personal Telegram or MAX account connected to ReplyBuddy (`telegram_user`, `max_user`) can do that: the AI writes the first message by a brief on a deal stage, or the manager opens the dialog and sends it. This is for people who asked to be contacted. It is not a mailing: a bought or scraped list of numbers does not belong here, so say so and stop if the manager describes one.

See [workspace-model.md](../../references/workspace-model.md) and [crm.md](../../references/crm.md).

## 1. Check the accounts

1. `list_accounts`: the personal accounts of the workspace. An account in draft mode (`is_manual`) is never used by the automation; `set_account_manual_mode` changes it only when the manager asks.
2. `get_first_message_overview`: the stages that already write first, what became of their leads, and each account's dialogs today, daily limit, pace and pause.

No personal account: the manager connects one in the dashboard at https://app.replybuddy.io. No tool does it.

## 2. Where the requests come from

Ask the manager where and when these people left their request, and keep the answer: it goes into `source` of each deal and tells the manager later where a lead came from.

- **A ReplyBuddy lead form.** `list_lead_forms` shows the stage each form puts its deals on (`deal_stage_id`). New submissions reach that stage by themselves.
- **Contacts already in ReplyBuddy.** `list_contacts`, `list_deals`.
- **A list the manager gives** (a table, a CRM export, notes). Create one deal per person with `create_deal` on the chosen stage: `new_contact` with `name` and `phone`, and `source`. Show the manager how many people and on which stage before creating them. Your own backend can send the same requests through the API; see the `connect-backend` skill.

## 3. Who writes the first message

**The AI writes, on a stage.** Add the automation `first_message` to the stage the requests land on (`update_deal_stage`; read the stage with `get_deal_funnel_config` first and keep its other automations):

```json
{"automation": {"first_message": {"brief": "…", "channels": ["telegram_user", "max_user"]}}}
```

- `brief` (up to 2000 characters) is what the AI must say and must not say. Write it with the manager and show it before saving. A good first message names who writes, recalls the request ("you left a request for … on our website"), asks one simple question, and does not push.
- `channels` is the order to look the person up in; `account_ids` limits the accounts. Every deal that enters the stage from now on gets one first message; a deal that already had one does not get another.
- In a workspace that answers with drafts (copilot) the AI writes the message as a draft and hands the task «Написать первым» to the manager, who sends it.

**The manager writes, one by one.** `open_contact_dialog` finds the contact through the manager's own account and opens the dialog without sending anything. Write the text with the manager, then `send_message` it to that conversation after they approve it.

## 4. Pace

Each account opens a limited number of new dialogs a day for the automation: `careful` 5 (the default), `normal` 10, `fast` 15, or a limit of its own from 1 to 100. Messages go out on working hours (10:00–20:00 when the stage has none), a few minutes apart. Telegram and MAX restrict accounts that start many dialogs with strangers, so start careful. Change the pace with `update_first_message_account` only when the manager asks, and say what it risks.

## 5. Watch and warn

Read `get_first_message_overview` when the manager asks how it goes, and after a few days of work. Nothing stops by itself on complaints: you warn, the manager decides.

- **An account is paused after a restriction** (`pause_reason`: `spam_restricted` or `account_frozen`): the messenger itself restricted it, and the automation rests it for a few days. Tell the manager. Offer to lower the pace, or to resume (`update_first_message_account` with `paused: false`) only if they ask.
- **Many `not_delivered` or `not_found`**: the numbers may be wrong, or people block strangers. Tell the manager the counts and ask whether to pause the stage (`pause_first_message_stage`), fix the brief or check the source of the list.
- **Few replies** (`replied` against `sent`): suggest a shorter, more personal brief.

## Pitfalls

- The limits bind the automation only. A manager who opens dialogs by hand (`open_contact_dialog`) has the account's own daily and hourly limits of new dialogs.
- Pausing a stage keeps its leads waiting; they are written to after it resumes.
- A real person receives every first message. Never test on real contacts: use the sandbox (`test-agent` skill) to check the agent's later replies.
