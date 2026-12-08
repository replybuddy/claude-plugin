# CRM: deals, tasks and funnel settings

A **deal** is a sale on a kanban board of a deal funnel. A conversation has a stage only while it has an open primary deal, and it is that deal's stage: the AI or `set_conversation_stage` moves both (an open stage creates the deal when there is none), and `move_deal` moves the conversation with its deal, in its funnel or into another one. Without an open deal the conversation has no stage and the profile guides the AI. A conversation with an open deal always has a primary one: a deal created for or linked to a conversation without one becomes primary whatever the flag says, the flag decides only beside an existing primary deal, and when the primary deal closes or leaves, the most recently active other open deal takes over. What the AI does on a stage is the stage's AI settings, see [workspace-model.md](workspace-model.md).

## Deals

| Task | Tools |
|---|---|
| Find and read | `list_deals` (filters), `get_deal`, `list_deal_events` (moves, field changes, links) |
| Change | `create_deal`, `update_deal`, `move_deal`, `delete_deal` |
| Contacts of a deal | `link_deal_contact`, `unlink_deal_contact`, `set_primary_deal_contact` |
| Conversation of a deal | `link_deal_conversation` (replaces the current one), `unlink_deal_conversation` |

## Tasks

Manager tasks have assignees and a due date. When the AI calls a person, the conversation gets a «needs human» mark and a reply task. The task and the mark go away when a person answers in the dashboard or in the messenger app, completes the task, sets the work state to `done` (`update_conversation_work_state`) or calls `dismiss_conversation_needs_human`; a reply sent through MCP or an API key keeps them.

- `list_tasks` lists tasks with filters, reply tasks and tasks the AI created included; `get_task_summary` counts open tasks by due group (overdue, today and so on). Without `funnel_id` both cover only the main funnel; tasks of another funnel need its `funnel_id`.
- `create_task` needs `assignee` or `assignees` and either `due_preset` or `due_at`. A calendar `due_at` (`YYYY-MM-DD`) and `due_time` (`HH:MM`) are read in the agent's timezone (`timezone` of `get_deal_settings`: the agent's, else its owner's profile timezone); `timezone` may be omitted. On `update_task`, `assignees` replaces the whole list.
- `list_task_history` lists the changes of one task; `delete_task` deletes it.

## Funnel settings

Each deal funnel has its stages in board order, close reasons, card display and currency (`get_deal_funnel_config`, `update_deal_funnel_config`). Deal fields and task types are defined once for the workspace (`list_deal_fields`, `list_task_types`); a funnel's config chooses which fields it uses and shows on cards. `update_deal_stage` changes a stage's name, color and automations (a task, a message, a reassignment, and `first_message`: the AI writes first to the deal's contact from a personal Telegram or MAX account, by the brief you give, and the deal field `first_message` shows what became of it; in a workspace whose reply mode is copilot the AI writes that message as a draft in the dialog and hands the task «Написать первым» to the person who answers for it, who sends it; `get_first_message_overview` shows what became of these first messages on each stage and how much each personal account sent today against its limit, `update_first_message_account` changes an account's pace, daily limit or pause, and `pause_first_message_stage` holds one stage's leads); its AI settings change with `update_stage_ai`. `save_all_deal_funnels` replaces the whole setup at once: the config of every funnel, deal fields and task types.

| Task | Tools |
|---|---|
| Funnels | `list_deal_funnels`, `create_deal_funnel`, `rename_deal_funnel`, `duplicate_deal_funnel`, `reorder_deal_funnels`, `delete_deal_funnel`, `reset_deal_funnel_stages` |
| Stages | `list_deal_stages`, `create_deal_stage`, `update_deal_stage`, `reorder_deal_stages`, `delete_deal_stage` |
| Deal fields | `list_deal_fields`, `create_deal_field`, `update_deal_field`, `reorder_deal_fields`, `delete_deal_field` |
| Task types | `list_task_types`, `create_task_type`, `update_task_type`, `delete_task_type` |
| Workspace deal settings | `get_deal_settings`, `update_deal_settings` |
