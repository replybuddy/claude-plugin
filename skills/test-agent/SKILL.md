---
name: test-agent
description: Use when someone wants to see how their ReplyBuddy AI agent answers before real clients do, or to make sure a change did not break it — "try the bot as a parent asking about prices", "check that it asks for the phone number", "run our test cases", "add a regression test for this answer", "did my new prompt make things worse". Also when they want to compare a change on live clients — "set up an A/B test", "which version sells better", "what did the test show". Covers sandbox dialogs, saved agent test cases with expected answers and A/B tests.
---

# Test a ReplyBuddy agent

Three tools for three jobs:

- **Sandbox**: one private dialog per workspace with the agent, using the live configuration. Nothing reaches messengers or real clients. Good for walking a scenario step by step.
- **Test cases**: saved question + expected answer pairs. A run asks every question in a fresh context and judges the answer against the expectation. Good for regressions after every change.
- **A/B tests**: some live clients get a changed version of the agent, and the test compares which version brings more of them to a chosen deal stage, or gets more of them to respond. Good for a change whose effect on clients nobody can know in advance.

## Sandbox dialog

1. Plan the scenario with the user: who the client is, what they write, what the agent must do at each step (which stage, which data to collect, when to hand over).
2. `sandbox_list_messages` shows the current sandbox history (always the whole dialog). Earlier messages influence the agent: a new scenario should start from an empty sandbox, so ask the user before `sandbox_reset` (it clears the sandbox dialog only, but the history is lost). For a check of one question, a test case is cleaner than a sandbox with old history.
3. `sandbox_send_message` with the client's text. The reply is generated asynchronously: wait about 5–10 seconds, call `sandbox_list_messages`, and repeat until a message with `role: "ai"` appears after yours. A reply usually takes 5–20 seconds; the agent may answer with several messages.
4. Read each `ai` message's `content` and `ai_turn`. `reasoning` is why the agent answered this way; `actions` is what it did: knowledge it loaded, tags it set, data fields it collected, tools it called (each has `type`, `status`, `label`, optional `error` and `data`). Messages of one reply share the same `ai_turn.id`. `tool_exchange` (the calls it made and what came back) comes with messages of real dialogs, not with sandbox replies.
5. Continue the dialog as the client would. To get another version of the last reply, `regenerate_sandbox_reply`.
6. Report per step: what the client wrote, what the agent answered, whether it matched the expectation, and what in the configuration explains a miss (identity, a behavior section, a stage's `instruction` or `when_to_enter`, a QA pair, a knowledge entry).

A good answer worth keeping becomes a test case with `save_sandbox_reply_as_test` (the `msg_id` of the `ai` message). It stores the reply word for word as `expected_answer`; rewrite that as criteria with `update_agent_test` (see below).

In `/agents/{id}/…` paths any id works: the server uses the workspace of the call (its id is `agent_id` in `get_workspace_snapshot`).

## Test cases

1. `list_agent_tests` — existing cases, their last `status` (`passed`, `failed`) and `actual_answer`.
2. `create_agent_test` with `question` (what the client writes) and `expected_answer`. Write the expectation as criteria, not as an exact text: "Gives the price range 5.5–9.9k, offers the free diagnostic, asks for the parent's phone; does not promise a grade without conditions." Exact wording fails on every harmless rephrase.
3. `run_agent_tests` runs every case and returns a `job_id`. Poll `get_agent_test_job` with it every 10–20 seconds until `completed` equals `total`. To run one case: `run_agent_test`.
4. For each `failed` case, compare `actual_answer` with `expected_answer` and say whether the agent or the expectation is wrong. Edit a case with `update_agent_test`; delete one with `delete_agent_test`.

## A/B tests

Read the `testing` guide first (`get_guide` with `section: "testing"`): it has the full steps and how to read a result. In short:

1. You prepare a draft and read the result. Launching, finishing and deleting a test are done only by a person in the dashboard, in the agent's «A/B tests» section. One test runs at a time; a workspace without deals has none.
2. `list_experiments` first: if a draft or a running test exists, link it and do not make a second one unless the user means that.
3. Agree on one change and on what counts as success: `goal_stage_id`, a deal stage, or `goal: "replied"` to measure engagement: the client wrote, commented or tapped a button after the agent's first reply. `create_experiment` with `changes`: only what the new version changes (`identity`, behavior sections, `reply_model`, `reply_thinking`, `stage_instructions`, `comment_rules`, `comment_replies`). `comment_replies` compares how the AI answers comments: `strategy`, the commenting strategy as one text (`reply_criteria` of `get_ai_reply_settings`): whom to answer, whom to skip and, on Instagram, VK and Threads, how long after the comment the answer is posted, up to 24 hours. Each value replaces the current one whole, so take the agent's current text from `get_workspace`, `get_stage_catalog` or `list_comment_rules`, change the one place and keep the rest word for word.
4. Try the new version: `sandbox_send_message` with `experiment_id` answers as the draft. Changed stage instructions, comment rule messages and `comment_replies` do not show in the sandbox.
5. `get_experiment_forecast` says whether the test can show anything with this many clients; if not, propose more days, an earlier stage or a bolder change. Then ask the user to launch the test in the dashboard.
6. `get_experiment_results` is complete at `ready_at`; before that it has only the numbers of dialogs, so do not name a winner early. `verdict` is `better`, `worse` or `unclear`. To see where clients stopped, `list_experiment_dialogs` with `reached=false` for each version. Which version to keep is the person's decision when they finish the test.

To the user the versions are the current one and the new one. While a test runs, an edit of a part it compares reaches the test's clients only after it is finished, so check `list_experiments` before changing identity, behavior, a stage instruction, a comment rule's message or the AI reply settings for comments.

## After a configuration change

1. `get_workspace_snapshot` — confirm the runtime sees the change.
2. Rerun the sandbox steps the change was meant to fix.
3. `run_agent_tests` — make sure the other cases still pass.
4. Report what passed, what failed and why, separately from what you did not test.

## Pitfalls

- Each test case is one client message with no dialog history and no deal, so the agent answers it by its profile, not by a stage; scenarios that need several turns belong in the sandbox.
- In the sandbox, stage switches, tasks, collected data fields, tags, notes and catalog skill actions (such as booking a meeting) are simulated: `ai_turn.actions` mark them with `status: "simulated"` and no data changes. Calls of enabled `custom_api` skills are real requests to the business API.
- A saved change has no draft mode: the sandbox and real dialogs use the same saved configuration, so it reaches real clients as soon as it is saved. Test right after saving and be ready to revert (`list_history` shows the previous versions). To try a change before any client sees it, write it as an A/B test draft and talk to it in the sandbox with `experiment_id`.
