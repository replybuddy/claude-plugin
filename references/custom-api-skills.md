# custom_api skills: the AI agent calls your API

A `custom_api` skill gives the AI agent functions it may call while talking to a client: look up an order, check stock, create a booking. A workspace may have several `custom_api` skills; each holds one or more tools (endpoints).

## Shape

Save the skill with `connect_custom_api_skill`; saving sends no request to your API.

```json
{
  "when_to_use": "When the client asks where their order is and gives an order number.",
  "is_enabled": false,
  "config": {
    "name": "Order status",
    "tools": [{
      "name": "get_order_status",
      "description": "Returns status and delivery date of one order by its number.",
      "method": "GET",
      "url": "https://api.example.com/orders/{order_id}",
      "parameters": [
        {"name": "order_id", "location": "path", "dataType": "string", "required": true, "description": "Order number the client gave, digits only."}
      ],
      "authentication": "none"
    }]
  }
}
```

Rules the server checks:

- `when_to_use` is required: the agent decides from it whether to use the skill at all.
- Tool `name` and parameter `name` are snake_case. A tool name is unique across all `custom_api` skills of the workspace.
- Every `{placeholder}` in `url` needs a parameter with that name and `location: "path"`. Other locations: `query`, `body`, `header`.
- A `{placeholder}` goes in the path or query, never in the host. A URL with `user:password@` is refused; use `authentication` instead.
- `dataType`: `string` (default), `number`, `boolean`. `required` defaults to `true`.
- `authentication`: `none` (default), `bearer`, `api_key` (header in `apiKeyHeader`, default `X-Api-Key`), `basic` (`basicUsername`). Create the tool with `none`: the user then picks the authentication and enters the key, token or password in the dashboard, see Secrets. `bearer`, `api_key` or `basic` without a stored secret is refused with 422 `skill.invalid_config`. Constant headers go to `fixedHeaders: [{"name", "value"}]`.
- JSON keys inside a tool are camelCase (`apiKeyHeader`, `dataType`, `fixedHeaders`).

## Secrets

Secrets are entered only in the ReplyBuddy dashboard: the user opens the skill under Agent → Skills, chooses the authentication and types the key, token or password there. A request through this connection that carries a secret is refused with 422 `skill.secret_in_dashboard`, so it never passes through the chat. Save the skill without the secret, then give the user the page of that skill: `details.dashboard_url` of the error when it names one, or `get_dashboard_link` with `target` skill and the `skill_id`. `list_skills` then shows whether the secret is set (masked as `******`). The same applies to the `schedule_meeting` calendar token. `fixedHeaders` and the URL are ordinary settings, returned as written: keep secrets out of them.

Responses mask secrets as `******`. On `update_custom_api_skill`, leave them as `******` or leave them out to keep the stored value while the URL keeps its scheme and host. A stored secret never moves to another host: after changing the host, the call fails with 422 `skill.invalid_config` until the user enters the secret again in the dashboard (`details.dashboard_url` of that error). Send every tool of the skill to `update_custom_api_skill` with its `name` unchanged (and its `id` when `list_skills` shows one): a stored secret is matched to its tool by `id`, then by `name`. Delete a skill with `delete_skill`. ReplyBuddy stores the secrets and uses them only to call the tool's URL; they never come back through the API.

## Testing a tool

Check a saved skill in the sandbox: `sandbox_send_message` with a client message that should make the agent call the tool, then `sandbox_list_messages`; the reply's `ai_turn` shows the call, its arguments and what your API answered. The user can also send one real request without a dialog from the skill's settings in the dashboard (Agent → Skills). A `424 skill.test_request_failed` there means your API did not answer (connection, TLS or timeout); it is not a ReplyBuddy outage. A host that does not resolve, or a private or internal address, is refused before any request goes out; the limit is 20 test requests per minute.

Both are real requests to your API: test against a read-only endpoint or a staging backend when the call changes data.

## Writing good tools

- One tool per business action, named the way a person would describe it (`get_order_status`, not `orders_v2_get`).
- The `description` says when to call it and what comes back; parameter descriptions say where the value comes from ("the order number the client wrote").
- Return compact JSON with the fields the agent needs to answer. Large or nested responses slow the reply and confuse the agent.
- Answer errors with a clear message ("order not found") and a 4xx status, so the agent can tell the client.
