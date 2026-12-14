# Broadcasts: one message to a chosen audience

A broadcast sends one message text, as written, to the clients an audience filter selects. Nothing is sent until `schedule_broadcast` or `send_broadcast`.

A personal workspace (`kind` `personal` in `get_workspace`) has no broadcasts: every broadcast tool there fails with 403 `workspace.capability_unavailable`, because its contacts are the owner's own chats.

1. `create_broadcast` makes a draft with audience filters and the message; `update_broadcast` edits it. `generate_broadcast_message` writes a text with AI: poll `get_broadcast_message_job` for it.
2. `count_broadcast_audience` counts the clients the filter selects and `preview_broadcast_audience` shows a sample of them; neither sends anything.
3. `schedule_broadcast` or `send_broadcast` starts it.

While it runs: `list_broadcasts` shows status and schedule, `pause_broadcast` and `resume_broadcast` stop and continue sending, `cancel_broadcast` cancels it. `duplicate_broadcast` copies one into a new draft; `delete_broadcast` deletes a draft only; a broadcast in any other status cannot be deleted.

Every recipient gets the same text: there are no placeholders, so `{name}` reaches clients as typed. A broadcast where the AI writes each client their own message no longer exists: when the user asks for one, say so and offer one common text, which `generate_broadcast_message` can draft from the user's words. Its `type` only picks how it drafts (`static` polishes a draft, `ai` writes from a brief); the broadcast itself always has `message.type` `static`.

A broadcast stored before that change reads `message.type` `ai`. Its `content` is an instruction once given to the AI, not a text for clients: never send it, copy it into another broadcast, use it as a brief for `generate_broadcast_message` or switch its type to `static`; ask the user for the text clients should get. Such a broadcast can be listed, cancelled or, while a draft, deleted; sending, scheduling, resuming or copying it is refused with `broadcast.invalid_audience`, `details.field` `message.type`.
