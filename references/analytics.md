# Analytics: clients and deals over a period

Both analytics tools compare a period with another one.

- `get_user_analytics` counts new and active clients and their incoming and outgoing messages, by day, source and tag.
- `get_deal_analytics` covers deals: conversion by stage, sources, managers, loss reasons, revenue, tasks and first response.

For one stage's current load (conversations with an open deal on it, open deals, queued reminders) use `get_workspace_overview`; dialogs without a deal stand on no stage and are listed by `list_conversations` with `without_stage=true`; for tracking link clicks, `get_tracking_link_stats` (see [marketing.md](marketing.md)).

## Periods

A period is local dates `from` and `to` in `timezone`: `from` is counted, `to` is not, so the period is every day from `from` to the day before `to`. These tools and `get_tracking_link_stats` read periods the same way; `date_to` of `get_comment_stats`, `list_conversations` and `list_contacts` is different: it is the last day counted, not the day after.

- "Today" is today's date in the timezone of the count. A period through today ends tomorrow: the last 7 days are `from` = today minus 6 days, `to` = tomorrow. Today minus 7 days would count 8 days.
- The comparison period is usually the same number of days just before: for the last 7 days, `compare_from` = today minus 13 days, `compare_to` = `from`; for a calendar month, the previous calendar month. Pass whole dates: while the current period still runs, the server cuts the comparison at the same elapsed time (today until 10:15 against the day a week ago until 10:15), and the cut is shown in `comparison.to_at`; say so when comparing.
- Name a period to a person by the days counted: `range.from` through the day before `range.to`. `range.from_at` and `range.to_at` are the same bounds as UTC instants, not days to name; `comparison.to_at` is where the comparison was cut. `current` counts `range`, `previous` counts `comparison`. `timezone` in the response is the zone actually used.
- Without `timezone` the days are counted in the workspace timezone (`timezone` in `get_deal_settings`), the same zone the dashboard's Analytics page counts in.
