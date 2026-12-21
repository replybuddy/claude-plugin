# Analytics: clients and deals over a period

`get_user_analytics`, `get_deal_analytics` and `get_ai_analytics` compare a period with another one.

- `get_user_analytics` counts new and active clients, their messages, who answered them and how fast, by day, hour, source and tag (see below).
- `get_deal_analytics` covers deals: conversion by stage, sources, managers, loss reasons, revenue, tasks and first response.
- `get_ai_analytics` shows how the AI agent works: how many dialogs it led without a person, handed over or called a person in, and which knowledge articles it opens (see below).
- `get_post_insights` reads the latest Instagram posts live from Instagram: likes, comment counts and, with the insights permission, views, reach and saves (see below).
- `get_threads_posts` and `get_threads_insights` read Threads posts and the Threads profile live from Threads; `search_threads_posts` and `get_threads_profile` read other people's public Threads posts and the replies under them (see below).
- `get_post_analytics` compares posts by what their comments led to: comments, direct messages, deals and revenue per post (see below). It has no comparison period.

For one stage's current load (conversations with an open deal on it, open deals, queued reminders) use `get_workspace_overview`; dialogs without a deal stand on no stage and are listed by `list_conversations` with `without_stage=true`; for tracking link clicks, `get_tracking_link_stats` (see [marketing.md](marketing.md)).

## Periods

A period is local dates `from` and `to` in `timezone`: `from` is counted, `to` is not, so the period is every day from `from` to the day before `to`. These tools and `get_tracking_link_stats` read periods the same way; `date_to` of `get_post_analytics`, `get_comment_stats`, `list_conversations` and `list_contacts` is different: it is the last day counted, not the day after.

- "Today" is today's date in the timezone of the count. A period through today ends tomorrow: the last 7 days are `from` = today minus 6 days, `to` = tomorrow. Today minus 7 days would count 8 days.
- The comparison period is usually the same number of days just before: for the last 7 days, `compare_from` = today minus 13 days, `compare_to` = `from`; for a calendar month, the previous calendar month. Pass whole dates: while the current period still runs, the server cuts the comparison at the same elapsed time (today until 10:15 against the day a week ago until 10:15), and the cut is shown in `comparison.to_at`; say so when comparing.
- Name a period to a person by the days counted: `range.from` through the day before `range.to`. `range.from_at` and `range.to_at` are the same bounds as UTC instants, not days to name; `comparison.to_at` is where the comparison was cut. `current` counts `range`, `previous` counts `comparison`. `timezone` in the response is the zone actually used.
- Without `timezone` the days are counted in the workspace timezone (`timezone` in `get_deal_settings`), the same zone the dashboard's Analytics page counts in.

## Who answers clients, and how fast

`current.replies` and `previous.replies` of `get_user_analytics` count requests, not messages: a request is one or several client messages in a row, answered by whatever was sent next.

- `answered` is `by_ai` + `by_automation` + `by_person`. Automations are comment rules, welcome messages, lead forms and other replies written in advance. The share without a person is (`by_ai` + `by_automation`) / `answered`. It says who replied, not that the client's question was solved.
- Requests nobody has answered are not in the numbers. Many need no answer ("thank you"), so do not present them as missed clients. `inbound` counts messages and `answered` counts requests, so their difference is not the number of unanswered clients.
- `median_seconds` is the middle time from the start of the request to the answer of the AI or a person; `median_seconds_ai` and `median_seconds_person` split it by who answered, null when there were no such answers. Automations are not in it: they answer at once and their exact time is not measured.
- A broadcast is not an answer. The first answer decides who answered: when the AI replied and a person wrote later, the request is `by_ai`.
- `buckets[]` holds the same split by the day the client asked (`answered_by_ai`, `answered_by_automation`, `answered_by_person`), `previous_buckets[]` the days of the comparison period.
- `inbound_by_hour` is client messages by weekday (7 rows from Monday) and hour of `timezone` (24 numbers): it shows when clients write. One busy day can make the peak, so look at `buckets[]` before advising on a schedule.

## The AI agent: calls for a person and knowledge articles

`get_ai_analytics` counts dialogs, not events. `dialogs` are those where the AI replied or called a person in the period; the other numbers are parts of it, so give them as shares of `dialogs`.

- `escalated`: the AI handed the dialog over and stopped answering; handoffs without a reply to the client made before 2026-12-21 are missing, so a rise against an earlier period may not be real. `notified`: it called a person and kept answering. One dialog can be in both, so do not add them.
- `person_joined`: a person wrote after the AI's reply although the AI had not called anyone. This includes dialogs where the AI's reply failed or a stage automation assigned the person. Many of these may mean the AI misses cases it should hand over: read a few dialogs before saying so.
- `without_person`: dialogs in none of the three: not handed over, no call, no person's message after the AI's reply. `buckets[]` gives `dialogs` and `without_person` by the day of the AI's first reply or call in the period. It counts dialogs, the share in `replies` counts requests: the AI can answer a request and still call a person in the same dialog, so the two shares differ and neither replaces the other.
- `with_knowledge`: dialogs where the AI opened at least one article. QA pairs are not counted.
- `articles` lists the current articles, also with `dialogs` 0, and archived ones the AI opened in the period. Later replies usually reuse an opened article; it is opened again after a settings change or in a long dialog. So compare articles by `dialogs`, not by `replies`. A dialog that opened the article before the period and continued inside it is not counted.
- How often an article is opened shows demand, not quality. `called_person` is how many of its dialogs also had a call for a person: a high share is a reason to read those dialogs and maybe extend the article.
- Suggest moving an article into the profile only when it is opened in most dialogs and is short (`chars`): the profile is sent with every reply. An article with `dialogs` 0 may be new (`created_at`), seasonal, or have a title and usage hint that do not tell the AI when to open it.
- `handoffs` are the latest 20 calls with the AI's own `reason`; read them to see what the knowledge base lacks. An empty `reason` was not recorded.

## Posts: which content brings clients

`get_post_analytics` answers "which post worked": for every post with incoming Instagram comments in the scope (`date_from`, `date_to`, or one `post_id`) it returns `comments`, `commenters`, `keyword_comments`, `labels`, `dm_clients`, `deals`, `won` and `revenue`, and `totals` over all posts of the scope. `sort` is `comments`, `deals` or `revenue`.

- Everything starts from the comments in the scope. The period is the dates of the comments, not of the post or the deal: a deal created or won after `date_to` still counts when the comment that led to it is inside.
- `dm_clients` are commenters who wrote a direct message after their first comment under the post. A client who commented under two posts and then wrote counts under both, so do not add `dm_clients` of different posts.
- A deal counts for one post only: the last post its client commented under before the deal was created. So `deals`, `won` and `revenue` of different posts add up to `totals`. A deal of a client who never commented, a deal without a conversation and a deleted deal are in no post; `get_deal_analytics` counts the first two.
- `won` and `revenue` are the state now: credited deals that are won today and the sum of their amounts as stored, in the workspace's deal currency (`currency` of `get_deal_analytics`).
- `labels` are the AI labels of `get_comment_stats`, made only while auto-moderation is on; a missing key is zero. Names of `custom:<id>` labels are in `get_comment_moderation_settings`.
- A post appears only after its first comment, and views, reach and saves are not known here. `caption` and `permalink` are missing when the post could not be read from Instagram. Other channels' comments are not counted.
- "A comment led to a deal" means the order of events in one dialog, not a proven cause: say "after commenting under the post", not "because of the post".

### What Instagram itself knows about a post

`get_post_insights` asks Instagram at the moment of the call and stores nothing. It returns the latest posts of every active Instagram account, also posts nobody commented on, which `get_post_analytics` cannot see.

- `likes` and `comments_count` come for every account. `comments_count` is Instagram's own number and can differ from `comments` of `get_post_analytics`, which counts the comments saved here in a period.
- `insights` holds views, reach, saved, shares and total_interactions as Instagram returned them, for the whole life of the post. They can lag up to 48 hours.
- `insights_missing` says why a post has none: `album` (Instagram gives no insights for albums) or `no_permission_or_unavailable` with Instagram's message in `insights_error`. For most accounts this is the normal state: the account was connected without the statistics permission. Say that reach and views are not available for this account yet and still answer with likes and comments; do not ask the person to reconnect unless they were told the permission is available.
- Stories are not listed. Each post costs one request to Instagram, so ask for a small `limit` first.
- To put both views together, match `post_id` of the two tools: reach and saves from Instagram, direct messages, deals and revenue from `get_post_analytics`.

### Threads

A Threads profile is connected in the dashboard like a channel, but Threads has no direct messages: it answers no client and has no dialogs. Its posts and statistics are read live from Threads and stored nowhere.

- `get_threads_posts` returns the latest posts of every connected Threads profile with `insights`: views, likes, replies, reposts, quotes and shares for the life of the post, as Threads returned them. Replies under replies are not counted. `insights_missing` is `repost` for a repost of someone else's post, or `no_permission_or_unavailable` with Threads' message in `insights_error`. Each post costs one request to Threads, so ask for a small `limit` first.
- `get_threads_insights` returns the profile for a period: `views` as a daily series, likes, replies, reposts, quotes and link clicks as totals, and `followers_count` as the number now, whatever the period. Without `from` and `to` Threads takes yesterday and today. There is no data before 2024-04-13, and figures can lag up to 48 hours.
- `accounts` is empty when no Threads profile is connected: say so and point to the Connections page; do not guess numbers.
- `publish_threads_post` publishes at once and visibly to everyone; Threads has no drafts. Write the post, show the person the exact text and media, and publish only after they approve that version. Text is up to 500 characters; images and videos are public https URLs. The answer has the post's link: give it to the person.

#### What people say in Threads

`search_threads_posts` and `get_threads_profile` read other people's public posts with a connected Threads profile and store nothing. Use them when the person wants to know what an audience thinks about a topic, which thoughts resonate, or what to write about next.

- `search_threads_posts` finds posts for `q`: the order `top` (default) is Threads' own "popular" order, `recent` the newest. Each post with `has_replies` comes with its latest top-level `replies` (newest first, `replies_per_post`, default 10). `days` keeps only recent posts, `author_username` one author.
- `get_threads_profile` reads one public profile by its exact username: `profile` (follower_count and 7-day likes, replies, reposts, quotes, views) and its latest posts with replies. Threads finds only public profiles with at least 100 followers.
- Threads gives no like or view counts for other people's posts or replies. Do not invent them: judge resonance by Threads' popular order, by how many replies a post gathered here, by replies with `has_replies` (a sub-discussion), and above all by how many different people repeat one thought.
- To find thoughts close to the person's position: ask for their position in one or two sentences if it is not known, search with a few wordings of the topic, then group the replies and posts into repeated thoughts. For each thought give how many different people said it, one or two short quotes with the post link, and whether it agrees with the person's position, disagrees, or adds something new. Suggest how the person could retell the strongest ones in their own words; do not copy anyone's text into a post.
- Until Meta approves these permissions for the app, search returns only the connected profile's own posts and profiles open only for @meta, @threads, @instagram and @facebook. An empty search or a refusal for another profile then means "not approved yet", not "nobody writes about it": say so.
- A refusal comes as `threads.refused` with Threads' message in `platform_message`. Search allows 2,200 queries and profiles 1,000 requests per connected profile in 24 hours.
