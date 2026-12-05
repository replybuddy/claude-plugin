# How a ReplyBuddy workspace is put together

A **workspace** is one AI agent together with its messenger channels, contacts, inbox and CRM. One MCP connection covers the workspaces ticked on the consent screen when you sign in. With one workspace, tools take no workspace or agent id: the server fills it in from the token. With several, call `list_workspaces` and pass the chosen id as `agent_id`. If the request does not make clear which workspace it is about, ask the user before changing anything.

## What the agent's reply is built from

| Part | What it is | Tools |
|---|---|---|
| Profile | `identity` (who the agent is, tone, language, rules, including what the agent must not discuss, and how it meets a client who has no deal yet), `client_fields` (data the agent collects in every dialog, in the shape of a stage's data fields), reply mode, reply quality, response delay (seconds the AI waits after the client's last message before its automatic reply), typing imitation (whether the client sees "typing…" while the AI prepares a reply), return to the agent (`auto_resume_enabled`, `auto_resume_after_minutes`: a dialog a person took from the AI while it is on goes back to it that many minutes after the person's last message, or after the takeover; not a dialog the AI handed to a person itself, and never on personal accounts; the AI answers the client's next message), media and voice settings | `get_workspace`, `update_workspace` (`client_fields`, when sent, replaces the whole list) |
| Behavior sections | Short instructions, each up to 4000 characters: `formatting`, `message_split`, `reply_policy`, `handoff_notify` (when to notify a human but keep replying), `handoff_escalate` (when to stop and hand the dialog to a human), `followups` (how reminders are written and after which client messages none follows; stages hold only the schedule), `deals` (when to leave a task for a manager) | `update_workspace` with `behavior: {...}`; only the sections you send change |
| Knowledge | Documents the agent searches while answering. Each entry has `title`, `data` and `usage_prompt` (when to use it) | `list_knowledge`, `create_knowledge`, `update_knowledge`, `toggle_knowledge`, `reorder_knowledge`, `archive_knowledge`, `restore_knowledge` |
| QA pairs | A frequent question with an exact `answer`, an `instruction` on how to answer it (applies with the answer, or instead of it), or both; the agent reads a pair once it has either. Keep the instruction empty when the answer says it all | `list_qa`, `create_qa`, `update_qa`, `archive_qa`, `restore_qa` |
| Skills | Actions the agent can take: `capture_question` (save questions it could not answer), `web_search`, `schedule_meeting` (Calendly or Google Calendar), `custom_api` (calls your HTTP API; several per workspace) | `list_skills`, `connect_custom_api_skill`, `connect_web_search_skill`, `connect_capture_question_skill`, `update_skill`, `update_custom_api_skill`, `toggle_skill` |
| Stage AI settings | What the agent does, on top of the profile, while a dialog's open deal stands on a stage: `instruction`, `when_to_enter` (entry rule), data fields to collect and a reminder cadence for when the client goes quiet | `get_stage_catalog`, `update_stage_ai`, `create_deal_stage` with `ai` |

`get_workspace_overview` is the first call to see what is set up and the current load, as counts and flags: channels, knowledge, skills, every stage with its AI settings and the conversations, deals and reminders on it, automations, broadcasts, tests.

`get_workspace_snapshot` returns all of this exactly as the AI runtime receives it, with skill secrets masked. Use it before and after a change. Its `system_prompt` field is legacy and unused; `config_version_id` grows by one on every change.

## Stages, deals and dialogs

- **Deal stages** belong to CRM deal funnels (`/deal-funnels`, `/deal-stages`) and show deals on a kanban board. A dialog has a stage only while it has an open primary deal, and it is that deal's stage; `funnel_state` on a conversation names it and is `null` without one. The AI moves the dialog and its deal together, and `move_deal` or `set_conversation_stage` by a person does the same; entering an open stage creates the deal. A dialog with an open deal always has a primary one: a deal created for it or linked to it becomes primary when it has none, and when the primary deal closes the most recently active other open deal takes over.
- A dialog **without an open deal** has no stage: the profile alone guides the agent, with its `client_fields`, and no reminders are sent. When the deal is closed, unlinked or deleted, the dialog goes back to the profile. `list_conversations` with `without_stage=true` lists these dialogs.
- Reminders belong to a deal: a stage's cadence applies only to dialogs whose open deal stands on it; the `followups` section says how they are written. When the AI marks the stage's task done, reminders on that stage stop until the dialog leaves it.
- The AI moves a dialog onto a stage only by that stage's own `when_to_enter`, checked against the whole conversation, and that opens the deal on an open stage. A stage without `when_to_enter` is entered only by a person, an automation or a questionnaire. There is no completion-condition setting: a stage's `instruction` can say when its task is done, and the AI moves the dialog on when another stage's entry rule fits. The `deals` section says only when to leave a task for a manager.
- A stage is a processing status, not a request type: request types are tags plus QA instructions.
- When the agent calls a person, the dialog gets a «needs human» mark and a task «reply in dialog». The task and the mark go away when a person answers in the dashboard or in the messenger app, completes the task, sets the work state to `done` (`update_conversation_work_state`) or calls `dismiss_conversation_needs_human`; a reply sent through MCP or an API key keeps them.

## Reply modes

- `auto_reply_enabled` on the workspace switches AI replies on or off as a whole.
- `dialog_reply_mode`: `auto` (the AI replies), `copilot` (the AI drafts, a human sends), `manual` (no AI replies). A conversation may override it with its own `dialog_reply_mode`.
- A conversation with `status: "manual"` is handled by an operator and the AI stays silent until `assign_conversation_ai`, or until the return to the agent brings it back.
- A manager's personal Telegram or MAX account (`telegram_user`, `max_user`; `list_accounts` shows it next to the bots, and the `platform` filter of `list_conversations` takes these values) works like any other channel, the AI writing first included, with three differences: a dialog its owner started stays the owner's, a reply the owner types in the messenger app hands that dialog to the owner, and broadcasts never go through it. A newly connected account has AI replies on; an account connected before the AI could answer there keeps the draft mode (manual mode on) until `set_account_manual_mode` turns it off. Opening a dialog with a new client through a personal account, by phone number or @username, is done in the dashboard from the contact or the task: no MCP tool does it.
- `reply_quality`: `fast`, `standard`, `thorough` or `auto`; slower modes think longer before replying.

## What only the dashboard does

Connecting messenger channels (Telegram and MAX bots and personal accounts, Instagram, WhatsApp, Facebook Messenger, VK, Avito, Zalo; a manager connects their own personal account), inviting members, creating API keys and deleting the workspace are done in the ReplyBuddy dashboard at https://app.replybuddy.io. No MCP token can reach these operations.
