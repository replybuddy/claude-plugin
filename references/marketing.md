# Marketing: automations, lead forms and tracking links

Automations answer on their own and are not broadcasts (see [broadcasts.md](broadcasts.md)). An enabled rule messages clients without a confirmation per message.

- A **comment rule** answers a comment that has its keyword with a public reply and a direct message. On Instagram the same keyword sent in Direct or in a reply to a story runs the rule too (its direct message, no public reply), for every rule with no setting; there the whole message must be the keyword (or, for a contains rule, one word holding it, such as "энергия" for "энерги"), and a keyword without letters or digits (such as "+") does not fire.
- A comment rule's `stats` count `triggers`, public `replies`, `dms` (direct messages sent) and `clicks`: taps on a reply button of its message that delivered the follow-up messages, one per person and comment. `clicks / dms` is the conversion into a click. Taps on a link button are not counted: Instagram does not report them.
- On Instagram a comment rule's direct message that a temporary failure stopped is retried for up to an hour. In the conversation it has status `sending` meanwhile and `failed` if it was not delivered; do not write the same thing by hand while it is `sending`. A person's answer stops the retries; `resend_message` sends a failed one again with its buttons.
- There is no separate story rule: a reply to a story that is a comment rule's keyword runs that rule; any other story reply or reaction goes to the AI reply assignment or the regular agent.
- An **AI reply assignment** lets the agent itself answer comments or story replies under chosen posts.
- A rule's direct message can ask for a subscription first (`subscription_gate`). A file, link or promo code the client should get goes into the message itself: its text, or an attachment in a link's or form's messages.
- Where the AI answers an Instagram comment is one setting for AI replies and comment rules in AI mode alike, `comment_reply_target` in `update_ai_reply_settings`. `direct` (default): one private reply in Direct; when Instagram no longer accepts it (already used, comment older than 7 days, Direct window closed) the AI answers publicly under the comment instead. `public`: always under the comment, one text message without buttons, files or clickable links; a rule in AI mode then skips its own public reply unless it has a subscription gate. Telegram comments are always answered in the discussion group.
- VK: the agent answers comments under wall posts of a connected community, always publicly under the comment, once its AI reply assignment is on. A message from the inbox or send_message to a client who has only commented is public too, until the client writes privately. VK does not let a community message a commenter first, so comment rules are refused for a VK account, and comments cannot be hidden or deleted from ReplyBuddy.
- A comment goes to a keyword rule first, then to auto-moderation, then to the AI reply. `preview_comment_reply` shows which one takes a given text; nothing is sent, hidden or counted, but with AI moderation on each call makes a billed model call.
- **Lead forms** collect contacts and can message the client after a submission; **tracking links** open a chat with the agent and record where clients came from.

| Task | Tools |
|---|---|
| Comment rules | `list_comment_rules`, `create_comment_rules`, `update_comment_rule`, `toggle_comment_rule`, `delete_comment_rule`, `preview_comment_reply` |
| AI replies under posts | `list_ai_reply_assignments`, `create_ai_reply_assignments`, `toggle_ai_reply_surface`, `delete_ai_reply_assignment`, `get_ai_reply_settings`, `update_ai_reply_settings` |
| Comments and moderation | `list_comment_posts`, `list_comments`, `get_comment_stats`, `get_post_analytics` and `get_post_insights` (see [analytics.md](analytics.md)), `check_comment`, `set_comment_hidden`, `get_comment_moderation_settings`, `update_comment_moderation_settings`, `set_comment_post_auto_moderation` |
| Threads | `get_threads_posts`, `get_threads_insights`, `search_threads_posts`, `get_threads_profile` (see [analytics.md](analytics.md)), `publish_threads_post` |
| Lead forms | `list_lead_forms`, `create_lead_form`, `update_lead_form`, `toggle_lead_form`, `archive_lead_form`, `restore_lead_form`, `list_lead_form_submissions` |
| Tracking links | `list_tracking_links`, `create_tracking_link`, `update_tracking_link`, `toggle_tracking_link`, `archive_tracking_link`, `restore_tracking_link`, `get_tracking_link_stats` (clicks recorded from 2026-11-02) |
| Unmatched traffic labels | `list_raw_labels`, `dismiss_raw_label` |
