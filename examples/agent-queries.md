# Agent queries over the Vindaris MCP server

The Vindaris MCP server runs at `https://app.vindaris.com/api/mcp` and signs users in with OAuth. An agent sees the same Work Graph the user sees in Vindaris, limited to that user's permissions. Setup guide: [vindaris.com/ai-agents](https://vindaris.com/ai-agents).

Each example names the question a person asks and the tools an agent calls to answer it.

## What needs my attention today?

1. `get_work_graph_alerts` returns the open alerts for the signed-in user, highest priority first.
2. For each alert, the agent opens the object behind it with `get_task`, `get_project`, `get_kpi` or `get_goal`.

## Which projects under a goal are stuck?

1. `list_goals` to find the goal.
2. `get_goal` to get its links, including the projects and KPIs that contribute to it.
3. `get_work_graph_alerts`, keeping alerts of type `WORK_BLOCKED`, `FORGOTTEN_WORK` and `SLOWING_DOWN` whose object sits under that goal.

## Is this KPI going to reach its target?

1. `list_kpis` to find the KPI.
2. `get_kpi` for start, current and target values with the due date.
3. `get_work_graph_alerts`, keeping `KPI_BEHIND_PACE` and `TARGET_LOWERED` for that KPI.

## Does the task I am about to start serve the strategy?

1. `list_tasks` to find the task.
2. `get_task` for the project it contributes to.
3. `get_project`, then `get_goal`, then `get_strategy` to follow the `CONTRIBUTES_TO` links upward.

A task with no path to a goal is unaligned work. The agent can say so before the person spends a day on it.

## Write a board update from what happened, with no status meeting

1. `list_strategys` and `get_strategy` for the plan.
2. `get_work_graph_alerts` for what is at risk and why.
3. `generate_summary` for the state of the whole workspace: every strategy, goal, KPI, project and task with its status, progress and links.

## Turn meeting notes into tracked work

1. `ingest_content` with the items the agent found in the notes or the email.

Vindaris creates the tasks, goals or projects and can link them to the right objective in the same call.

## Connect a new task to the plan

1. `create_task`.
2. `align_entities` to link it to its project, goal or KPI.

## Tools at a glance

| Purpose | Tools |
|---|---|
| Look up plan items | `list_strategys`, `list_goals`, `list_kpis`, `list_projects`, `list_tasks`, and `get_` for each type |
| Alerts | `get_work_graph_alerts` |
| Change the plan | `create_` and `update_` for each type, `align_entities`, `remove_alignment` |
| Add context | `ingest_content`, `push_comment` |
| Summaries and nudges | `generate_summary`, `trigger_reminder`, `toggle_risk_bell` |
