# Errors and limits

## Error shape

A failed call is an ordinary tool result with `isError: true` and this text:

```json
{"error": {"status": 400, "code": "validation.invalid_query", "message": "...", "details": {"field": "limit"}, "hint": "..."}}
```

`code` is stable and safe to branch on; `details.field` names the argument to fix; `hint` appears for a read-only token, a forbidden route, the rate limit, an oversized result and server errors. Read the error, fix the call, retry once. Do not retry the same arguments in a loop.

| Code | Meaning | What to do |
|---|---|---|
| `validation.field_required`, `validation.invalid_body`, `validation.invalid_query` | An argument is missing or wrong; `details.field` says which | Fix that argument; the tool's input schema lists the arguments |
| `skill.field_required`, `skill.invalid_config` | The skill body is incomplete | Add the field from `details.field` |
| `funnel.invalid_config`, `funnel.field_code_required`, `funnel.field_code_duplicate_in_payload` | The AI settings of a stage are invalid, or a data field has no code or repeats one | Fix the `update_stage_ai` body |
| `funnel.field_type_conflict` (409) | A data field code already has another value type on another stage; `details.field` names it | Reuse the type from `get_stage_field_schema`, or pick another code |
| `deal.invalid_config` (422) | A deal stage, funnel or reorder body does not match the stored funnel (for reorder: not exactly the current open stages), or `stage_id` is not a stage of this workspace; `details.field` says which | Read the funnel again and rebuild the body |
| `deal_task.invalid_config`, `deal_task.invalid_due_at`, `deal_task.invalid_due_time` (422) | A task argument is wrong, or `type_id` / `deal_id` is not an id of this workspace; `details.field` says which | Fix that argument; read ids with `list_task_types` or `list_deals` |
| `ai_task.due_past` (422) | A task for the AI is due now or earlier in the agent's timezone: on create, on a moved due time, or when a task with a passed due time is assigned to the AI; `details.field` is `due_time` | Do not pick a time yourself: tell the user the current time in the agent's timezone and ask for a later one, then send it as `due_at` (YYYY-MM-DD) and `due_time` together |
| `broadcast.invalid_audience` (422) with `details.field` `message.type` | The message type is the problem, not the audience: the broadcast was stored as an AI broadcast, which no longer exists, or the request asked for one | Ask the user for the text clients should get and create a new broadcast with it; do not reuse the old broadcast's `content`, it is an instruction for the AI. An old AI broadcast can only be cancelled or deleted |
| `message.hide_unsupported`, `message.edit_incoming`, `message.edit_unsupported`, `message.delete_unsupported`, `message.already_deleted`, `platform.unsupported` (400) | The message cannot be hidden, edited or deleted on its platform | Do not retry; only incoming Instagram comments can be hidden |
| `message.conversation_mismatch` (400) | The message belongs to another conversation | Take the message id from `list_messages` of that conversation |
| `deal.amount_out_of_range` (422) | The deal `amount` is outside 0 to 999999999999.99 | Ask the user for the correct amount |
| `skill.test_request_failed` (424) | A test request from the dashboard got no answer from your API | Check that the URL is public, resolves and answers over TLS |
| `skill.secret_in_dashboard` (422) | A key, token or password was sent through this connection | Save the skill without it and give the user `details.dashboard_url` or the `get_dashboard_link` page of the skill, where they enter it |
| `skill.already_connected` (409) | That catalog skill is already on the workspace | `list_skills`, then `update_skill` or `update_custom_api_skill` |
| `auth.insufficient_scope` (403) | The connection has the `read` scope only | Reconnect with write access, or use `/mcp` instead of `/mcp/readonly` |
| `auth.mcp_route_forbidden` (403) | The operation is dashboard-only (channels, members, API keys, workspace deletion) | Give the user the page from `get_dashboard_link`; workspace deletion is done in the dashboard settings |
| `workspace.capability_unavailable` (403) | The workspace's kind has no such section: broadcasts in a personal workspace; `details.capability` and `details.kind` say which | Do not retry; tell the user a personal workspace has no broadcasts |
| `telegram_business.not_connected` (403, or a failed message's `error_reason`) | A Telegram Business chat of a personal workspace: the bot is not connected to the owner's Telegram, or it is turned off or may not reply there | Do not retry; the owner checks Settings → Telegram Business → Chatbots in Telegram and the bot's Telegram Business window in the dashboard |
| `telegram_business.reply_unavailable` (a failed message's `error_reason`) | Telegram refused the reply in that chat: the reply right was taken away, or the chat had no messages for over 24 hours | Do not retry; the owner answers from Telegram |
| `auth.access_denied` (403) | Not your workspace, your role lacks the permission, or the id in the tool's path (`id`, `msgId`, ...) does not exist; an unknown id in the arguments body is a 422 naming the field | Check the id with a list tool; check the user's role |
| `mcp.result_too_large` (413) | A call without paging returned over 40 000 characters (a paged list instead returns the items that fit and a note with the arguments that continue it) | Narrow the filter |
| `skill.test_rate_limited` (429) | More than 20 test requests a minute from the dashboard | Wait a minute and retry |

## Limits

- 200 requests per 10 seconds per client IP on the MCP host, sign-in included. Past it the HTTP request itself gets 429 with `Retry-After`, not a tool result.
- A tool result is at most 40 000 characters. List tools take `limit`; the tool's schema gives its range (knowledge and QA 1–100; deals, contacts and tasks 1–200; most other lists up to 100). Stay inside it: some lists reject a value out of range, others fall back to their default.
- Test requests of a `custom_api` skill in the dashboard: 20 per minute; private and internal addresses are refused.
- Access tokens live 1 hour and refresh tokens 30 days; the client refreshes them. A revoked connection may still list tools for up to 60 seconds, while data calls fail at once.
- A workspace has at most 10 webhook endpoints.
- The owner's plan limits what can be added: a workspace, a channel or a person past it is refused with 402 `billing.limit_agents`, `billing.limit_channels` or `billing.limit_members` (`details`: `tariff`, `limit`, `used`). These steps are done in the dashboard, so no tool here returns these codes; when the user meets one, the workspace owner raises the plan in «Plan and billing» in the account menu of the dashboard. Inside one workspace the plan also limits knowledge documents, ready answers (a question with its answer; a question without one is never refused) and deal funnels: 402 `billing.limit_knowledge`, `billing.limit_qa`, `billing.limit_funnels` with the same `details`, returned by `create_knowledge`, `restore_knowledge`, `create_qa`, `update_qa` and `restore_qa` when a pair gets its answer, `create_deal_funnel` and `duplicate_deal_funnel`. Broadcasts come with Pro and above and with the trial: on Start, `create_broadcast` and `duplicate_broadcast` answer 402 `billing.feature_broadcasts` (`details.tariff`); what exists keeps working. Tell the user what the plan allows and that the owner raises it in «Plan and billing»; do not retry.
