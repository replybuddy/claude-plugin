# ReplyBuddy plugin for Claude

[ReplyBuddy](https://replybuddy.io) is an AI agent that answers clients in messengers (Telegram, Instagram, MAX, Avito, Zalo) and has a built-in CRM. This plugin lets you set up, test and debug that agent from Claude, and connect it to your own backend, without clicking through the dashboard.

It adds the ReplyBuddy MCP server (`https://mcp.replybuddy.io/mcp`) and six skills that teach Claude how to use it well.

## What the server can do

The ReplyBuddy MCP server does not only read. On your request Claude can use it to take actions that reach real people or cannot be undone. In plain words:

- **Send messages to your clients.** Write, edit, resend and delete messages in a client dialog (`send_message`, `edit_message`, `resend_message`, `delete_message`), write first to a lead from a connected personal Telegram or MAX account (`open_contact_dialog`), and send or schedule a broadcast to many clients at once (`send_broadcast`, `schedule_broadcast`).
- **Publish and moderate in public.** Publish a post to a connected Threads account (`publish_threads_post`), turn on rules that answer comments under your posts on their own (`create_comment_rules`, `create_ai_reply_assignments`, `toggle_ai_reply_surface`), and hide comments (`set_comment_hidden`).
- **Delete data.** Delete contacts, conversations, messages, deals, deal funnels and stages, deal fields, tags, tasks, notes, broadcasts, skills, tests and webhook endpoints (`delete_*`), archive knowledge, QA answers, lead forms and tracking links (`archive_*`), and replace whole sets at once (`replace_*`, `save_all_deal_funnels`, `update_deal_funnel_config`, `reset_deal_funnel_stages`, `sandbox_reset`).
- **Change access and who answers.** Hand a dialog to the AI, to the operator queue or to a specific team member (`assign_conversation_ai`, `assign_conversation_operator`, `assign_conversation_user`), switch the AI off for a dialog or a whole account (`set_conversation_reply_mode`, `set_account_manual_mode`), disconnect a connected messenger account (`disconnect_account`) and rotate a webhook signing secret (`rotate_webhook_secret`).
- **Send data to your own systems.** Create webhooks that push dialogs and deals to a URL you give, send test and repeated deliveries to it (`create_webhook_endpoint`, `send_test_webhook`, `redeliver_webhook`), and let the agent call your API through `custom_api` skills.
- **Writing first, with consent only.** Writing first from a personal account (`reply-to-leads` skill, `open_contact_dialog`, the stage automation `first_message`) and broadcasts are for people who contacted the business or left a request themselves and agreed to be contacted. Bought, scraped or shared lists are not allowed. Every first message tells the person how to refuse. When someone asks to stop, the agent stops its reminders and its own scheduled messages in that dialog and does not write again on its own; the manager closes the deal and leaves the contact out of later first messages and broadcasts.
- **Payments.** The server has no tools that pay, charge or move money.

Your client asks before each of these calls unless you allowed the tool (see [tools](references/tools.md#how-the-client-asks-before-acting)). The server never does any of this on its own: it acts only when Claude calls a tool for your request. If you do not want Claude to be able to do any of it, connect the read-only address `https://mcp.replybuddy.io/mcp/readonly` or choose read-only access on the consent screen.

## What you can ask

- "Set up our agent for the spring course: here is the price list and the FAQ. It should collect the parent's phone number and hand over to a manager."
- "Why did the bot tell this client the wrong price yesterday?"
- "Add a stage 'Invoice sent' after 'Qualified' and create a call task for the deal owner when a deal gets there."
- "When a client asks about their order, the agent should check it in our API at `https://api.example.com/orders/{id}`."
- "Send new client messages and deal changes to our backend, and write the endpoint that verifies the signature."
- "Run our test cases and tell me what broke after today's change."

## Skills

| Skill | When Claude uses it |
|---|---|
| `setup-sales-agent` | Setting up or reworking the agent: identity, behavior, knowledge, QA answers, deal stages with their AI settings (data to collect, reminders), catalog skills |
| `connect-backend` | Linking ReplyBuddy with your system: `custom_api` skills (the agent calls your API), signed webhooks (ReplyBuddy calls your backend), API keys (your backend calls ReplyBuddy) |
| `configure-crm` | Deal funnels, stages and their automations, deal fields, task types |
| `reply-to-leads` | Helping a manager write first, from a personal Telegram or MAX account, to people who left a request; pace of the accounts and warnings |
| `test-agent` | Sandbox dialogs and saved test cases, before real clients see a change |
| `diagnose-agent-reply` | Finding out why the agent answered, stayed silent or acted the way it did in a real dialog |

Claude picks the skill from your request; you can also call one directly, for example `/replybuddy:test-agent`.

## Install

You need a ReplyBuddy account with access to a workspace. Setup changes need the owner or admin role; members with other roles can read and work with the inbox and CRM within their permissions.

**Claude Code**

```
/plugin marketplace add replybuddy/claude-plugin
/plugin install replybuddy@replybuddy
```

Then run `/mcp`, choose `plugin:replybuddy:replybuddy` and sign in. On the ReplyBuddy consent screen tick the workspaces Claude may use and choose the access level.

**Codex**

```
codex plugin marketplace add replybuddy/claude-plugin
codex plugin add replybuddy@replybuddy
```

Then run `codex mcp login replybuddy` and sign in. On the consent screen tick the workspaces Codex may use and choose the access level.

**claude.ai and Claude Desktop**

Install the plugin from the directory. Until it is listed there, add the connector `https://mcp.replybuddy.io/mcp` under Settings → Connectors and upload a zip of this repository under Customize → Plugins for the skills.

**Without the plugin**

Any MCP client can connect to `https://mcp.replybuddy.io/mcp` directly. For a connection that can only read, use `https://mcp.replybuddy.io/mcp/readonly`. For CI and headless agents, use an API key instead of a browser sign-in: see [references/api-keys.md](references/api-keys.md).

## How it works

- A connection covers only the workspaces you tick at sign-in. With one workspace Claude never passes a workspace id; with several, each call names the workspace it runs in.
- Every operation has its own tool, about 200 in all: agent setup, the inbox, contacts, the CRM and its settings, broadcasts, marketing, webhooks, analytics and testing. The REST reference is `https://mcp.replybuddy.io/openapi.json`.
- Read tools run without asking. By default your client asks before every change to existing data and every outward-facing action: edits, moves and deletions, sending messages and broadcasts, replacing whole sets, webhooks and test requests to your API. Creating something new can be allowed once. [You can turn the questions off](references/tools.md#running-without-confirmations) in your client.
- Connecting messenger channels, managing members, creating API keys and deleting a workspace are possible only in the ReplyBuddy dashboard.

Details: [workspace model](references/workspace-model.md), [tools](references/tools.md), [errors and limits](references/errors-and-limits.md), [webhooks](references/webhooks.md), [API keys](references/api-keys.md), [custom_api skills](references/custom-api-skills.md), and the other files in [references](references). The same texts come from the server's `get_guide` tool, so a client without this plugin reads them too; the files here are copies of the server's guides, not edited by hand.

## Data: what is sent where

The plugin contains only Markdown instructions and the server address. It runs no code and sends nothing by itself.

- Claude talks only to `https://mcp.replybuddy.io` over HTTPS, using an OAuth token you grant (access token 1 hour, refresh token 30 days, revocable at any time).
- Tool results come from your workspace and may contain your clients' personal data: names, usernames, phone numbers, message texts, deal data. They become part of your Claude conversation.
- Changes go to ReplyBuddy only when Claude calls a write tool for your request.
- ReplyBuddy sends data outside only where you configure it: your `custom_api` URLs, your webhook URLs, and messages to clients when you ask Claude to send them.

Full table: [references/data-handling.md](references/data-handling.md). Privacy policy: https://replybuddy.io/legal/en/PrivacyPolicy.html. Terms: https://replybuddy.io/legal/en/TermsOfService.html.

## Support

support@replybuddy.io. Issues and suggestions for the skills: open an issue in this repository.

## License

MIT, see [LICENSE](LICENSE).
