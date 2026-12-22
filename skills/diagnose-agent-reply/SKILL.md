---
name: diagnose-agent-reply
description: Use when a ReplyBuddy AI agent did something wrong or unexpected in a real dialog — "why did the bot answer that", "the agent didn't reply to this client", "it gave a wrong price", "it keeps asking the same question", "it didn't hand over to a manager", "reminders are not sent", "a message failed to deliver", "our webhook stopped receiving events". Finds the cause in the conversation, the agent's reasoning, the configuration and its change history, and proposes a fix.
---

# Diagnose an agent reply

Work from evidence: the messages, the agent's own reasoning, the configuration it ran with. Do not change anything until the user agrees with the diagnosis.

## 1. Find the conversation

- The user gave a name or username: `list_conversations` with `q`. Its items already carry `status`, `dialog_reply_mode`, `assigned_user_id`, `funnel_state` and the blocking flags.
- The user gave a link or id: `get_conversation`.
- The user remembers words from the dialog: `list_conversations` filtered by date, then `search_messages` inside the candidates.

Resolve `assigned_user_id` with `list_members` to name the person who holds the dialog.

## 2. Read the dialog

`list_messages` for the conversation (use `limit` and `offset`; `after_id` reads forward from a message). For every message note `direction` (`in` from the client, `out` from the agent or an operator), `is_ai_generated`, `status` and `created_at`. For AI messages read `ai_turn`: `reasoning` (why the agent answered this way), `actions` (what it did: knowledge loaded, tags set, data fields collected, tools called; each has `type`, `status`, `label`, optional `error` and `data`) and `tool_exchange` (the calls it made and what came back). Messages of one reply share the same `ai_turn.id`. It is the most direct answer to "why".

## 3. Check the usual causes

**The agent did not reply**

- conversation `status: "manual"` — an operator took the dialog; the AI is silent until `assign_conversation_ai`, or until the workspace's return to the agent (`auto_resume_enabled`, `auto_resume_after_minutes` in `get_workspace`) brings back a dialog a person took;
- the agent judged the message as one not to answer: spam, or an off-topic message after several in a row, per the profile's `reply_policy` (`get_workspace`); the `reasoning` of the silent turn says so, and a Spam tag on the contact (`list_contact_tags`) is only a label. Each message is judged anew: after a pause of a day or more the client is evaluated afresh;
- the conversation is marked as spam: `spam` on the conversation is not null (`by` is `ai` or a member's user id, `at` is when) and `ai_reply_blocked_by` is `spam`. While the mark stands the AI does not read the messages and nobody is notified, and the dialog is left out of `list_conversations` unless you pass `spam=true`. The AI marks only a sender nobody has answered and who has no deal. If the client is real, `set_conversation_spam` with `spam=false` returns the dialog to the queue (it changes a client's dialog: ask first);
- conversation `dialog_reply_mode` `manual` or `copilot`, or the workspace's `dialog_reply_mode` / `auto_reply_enabled` (`get_workspace`);
- `delivery_blocked`, `account_disabled` on the conversation, or the channel in `list_accounts` is not `active`;
- the reply failed to send: an `out` message with `status: "failed"` (or stuck in `sending`). `resend_message` sends it again (it reaches the client: ask first);
- the client's message never arrived: the last message is `out` and nothing `in` exists at the time the user says the client wrote. Then the problem is in the channel, not the agent: check the channel in the dashboard.

Before handing a dialog back to the AI, glance at the snapshot's `identity` and stage instructions: if they do not fit this client (another business, another language), the agent's next replies will not fit either; say so.

**The agent answered wrongly**

- `get_workspace_snapshot` — the configuration exactly as the runtime receives it. Look for the source of the wrong answer: identity, a behavior section, the current stage's `instruction`, a knowledge entry (`list_knowledge`), a QA pair (`list_qa`).
- `ai_turn.actions` of type `context.loaded` say which knowledge it loaded; a missing entry means the `usage_prompt` did not match the question.
- No source for a fact means the agent made it up: the fact belongs in knowledge or QA, and the identity should forbid guessing it.
- Was an A/B test running at that time? `list_experiments`: while a test runs, some clients are answered by its new version, whose texts differ from the snapshot. `get_experiment` shows both versions (`baseline` and `changes`). Which version a dialog got is in `list_experiment_dialogs` (`arm`) only once the test's result is ready; before that, say that either version may have answered.
- Was the configuration different at that time? `list_history` with `entity_type: "profile"` (or `knowledge` / `qa` with `entity_id`) shows versions with dates; compare them with the message time.

**Stages and reminders**

- `funnel_state` on the conversation is the current stage. `null` means the dialog has no open deal and the profile alone guides the agent. Wrong stage: the agent enters a stage only by its own `when_to_enter`, so compare those rules in the snapshot; `list_deal_events` on the deal shows who moved it and why.
- Asks the same question again: the field may be collected under another `code`, or the stage's `instruction` never says when its task is done.
- Reminders: they are sent only while the dialog's open deal stands on a stage with a `cadence` (check `working_hours`), and stop once the agent marks the stage's task done; the `followups` behavior section says how they are written and after which client messages none follows. `get_stage_reminder_status` shows queued reminders and when a pending change applies.

**Handoff did not happen**

The `handoff_escalate` and `handoff_notify` sections in the snapshot's `behavior`. Vague conditions ("when needed") are the usual cause.

**A custom_api tool misbehaved**

`ai_turn.tool_exchange` shows the call with its arguments and what came back (in `actions` it is a `tool.called` entry); `list_skills` shows the tool; reproduce in the sandbox with a client message that leads to the same call (a real request: ask first).

**Webhooks stopped**

`list_webhook_endpoints` (`enabled`, `disabled_reason`), then `list_webhook_deliveries` with `status: "failed"`: `last_status` and `last_error` show what the receiver answered. See [webhooks.md](../../references/webhooks.md).

## 4. Report and fix

1. State the cause with the evidence: message ids, the `ai_turn` reasoning or action, the configuration field.
2. Propose the smallest fix and where it goes (which section, entry or stage). For the profile and stage settings, use the `setup-sales-agent` skill.
3. After the user agrees and the fix is applied, reproduce the client's message in the sandbox with the `test-agent` skill and, for a recurring problem, save a test case.

## Pitfalls

- `system_prompt` in the snapshot is legacy and unused.
- The snapshot shows the configuration now, not at the time of the dialog; use `list_history` for the past. It is also the live agent only: a dialog in a running A/B test may have been answered by the test's new version.
- An `auth.access_denied` error on an id that looks right usually means the record does not exist in this workspace.
- Conversations contain clients' personal data. Quote only what the diagnosis needs.
