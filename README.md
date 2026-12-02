# Vindaris Work Graph Schema

Vindaris is the AI context layer for strategy execution. It analyzes work activity across all your tools and tells employees their highest priority every day.

The Work Graph is the data model behind that. It connects a company's strategy to the goals, KPIs, projects and tasks meant to deliver it, and it attaches the work activity Vindaris observes in connected tools such as Jira, Slack, Microsoft 365 and meeting transcripts. This repository documents the model so that developers and AI agents know what they can ask of it.

- Product: [vindaris.com](https://vindaris.com)
- MCP server for AI agents: `https://app.vindaris.com/api/mcp` ([setup guide](https://vindaris.com/ai-agents))
- Strategy check on this model, for AI agents: [vindaris-cli](https://github.com/Vindaris/vindaris-cli). Ask Claude to install it and it checks your own goals and work, or run `npx vindaris demo`.

## The model in one picture

```mermaid
graph BT
  T[Task] -->|CONTRIBUTES_TO| P[Project]
  P -->|CONTRIBUTES_TO| K[KPI]
  P -->|CONTRIBUTES_TO| G[Goal]
  K -->|CONTRIBUTES_TO| G
  G -->|CONTRIBUTES_TO| S[Strategy]
  T -.->|ALIGNED_TO| K
  P -.->|BLOCKED_BY| P2[Project]
  Pe[Person] -->|MEMBER_OF| Te[Team]
  Pe -->|REPORTS_TO| M[Person]
  Sig([Signal]) -.-> T
  Sig -.-> P
  A{{Alert}} -.-> T
```

## Object types

| Type | What it is |
|---|---|
| `STRATEGY` | The top of the plan: vision, mission, narrative and pillars. |
| `GOAL` | An outcome the organization wants to reach. |
| `KPI` | A measured value with a start, a target and a due date. |
| `PROJECT` | A body of work that moves a goal or a KPI. |
| `TASK` | A unit of work, usually synced from a tool such as Jira or Asana. |
| `PERSON` | Someone who owns items, holds tasks or acts in a signal. |
| `TEAM` | A group of people with members and leads. |
| `MEETING` | A meeting with a transcript. |

Every plan item carries two separate values. `humanStatus` is the status a person set by hand. `observedState` is the state Vindaris derives from work activity: `ON_TRACK`, `AT_RISK`, `BEHIND`, `BLOCKED` or `NO_DATA`.

Full definitions: [`schema/nodes.schema.json`](schema/nodes.schema.json)

## Link types

| Type | From, to | Meaning |
|---|---|---|
| `CONTRIBUTES_TO` | Runs upward through the plan | The source moves the target forward and counts in its progress. |
| `ALIGNED_TO` | For example Task to KPI | The source supports the target without being its child in the plan. |
| `BLOCKED_BY` | Project to Project | The source cannot finish until the target does. |
| `MEMBER_OF` | Person to Team | |
| `LEADS` | Person to Team | |
| `REPORTS_TO` | Person to Person | |

A plan link has an `origin`. `HUMAN` means a person drew it, and automation never changes it. `AUTO` means the Work Graph added it from work activity, and a person can undo it.

Full definitions: [`schema/edges.schema.json`](schema/edges.schema.json)

## Signals

A signal is one piece of work activity that Vindaris observed in a connected tool and attached to objects in the graph. Examples: a Jira task changed status (`TASK_STATUS_CHANGED`), someone said in a Slack thread that a project is blocked (`STATEMENT_BLOCKED`), a meeting named a priority that matches nothing in the plan (`UNPLANNED_PRIORITY_RAISED`).

Vindaris derives every observed state and every alert from signals. Nobody writes a status update for it.

Full list of signal kinds: [`schema/signals.schema.json`](schema/signals.schema.json)

## Confidence and weights

Vindaris grades every signal before it counts. A status change in Jira is hard evidence. A sentence in a meeting transcript is soft evidence, and it carries a confidence between 0 and 1. Older signals count less than recent ones. A soft signal with low confidence counts only when a second, independent signal on the same item supports it.

Links carry a weight, which sets how much a project or KPI counts in the progress of its goal. Links that Vindaris adds on its own carry a confidence, and a person can undo them.

This repository describes the fields. The scoring values, decay rates and thresholds are part of the product and are not published here.

## Alerts

An alert tells named people that an object needs attention. It carries its reasons in plain language, with the signals behind each reason and the path from the object up to the strategy it serves.

| Type | Raised when |
|---|---|
| `KPI_BEHIND_PACE` | A KPI is below the pace it needs to reach its target by its due date. |
| `ITEM_AT_RISK` | A goal, project or strategy is behind or at risk, by its own pace or by the work connected to it. |
| `WORK_BLOCKED` | A task or project is blocked, by its status or by a statement in a meeting or thread. |
| `FORGOTTEN_WORK` | An open task has had no activity for a while. |
| `SLOWING_DOWN` | A project or goal had clearly fewer completions and updates lately than before. |
| `FOCUS_DRIFT` | A person's recent work activity moved away from their assigned work or from what the rest of their team is working on. |
| `UNPLANNED_PRIORITY` | Work outside the plan draws activity from several people, or a meeting names a priority that matches nothing in the plan. |
| `SPINE_GAP` | An item is missing a link up to an outcome or down to tasks. |
| `DATE_PUSHED` | The due date of a goal, KPI or project was moved later several times. |
| `TARGET_LOWERED` | The target of a KPI was made easier to reach while the KPI was behind pace. |
| `OWNER_CHURN` | A goal, KPI or project changed owner several times. |
| `WEIGHT_CUT` | The weight of a link was reduced while the linked item was behind, at risk or blocked. |

Each organization chooses which alert types are on.

Full definitions, including statuses and recipient roles: [`schema/alerts.schema.json`](schema/alerts.schema.json)

## Examples

- [`examples/sample-graph.json`](examples/sample-graph.json): a small fictional company with a blocked task and an unplanned priority from a meeting.
- [`examples/agent-queries.md`](examples/agent-queries.md): questions an AI agent can answer over the Vindaris MCP server.

## Scope

This repository describes the structure of the Work Graph. It is a reference model: field names in the Vindaris MCP server and REST API can differ, and each tool's own description is the authority for its inputs and outputs. The engine that derives states and alerts from signals is part of the Vindaris product and is not published here.

## License

[CC BY 4.0](LICENSE). You may reuse and adapt the schema if you credit Vindaris.
