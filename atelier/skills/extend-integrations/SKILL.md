---
name: atelier-extend-integrations
description: Use to add integration hooks (issue trackers, Slack, error tracking, observability, browser automation, multi-model council) to an atelier-built stack. Optional layer — only offers integration questions for phases the pipeline actually includes. Triggers on "/atelier:extend-integrations", "hook up Linear", "add Slack notifications", "wire observability", or when the user wants their stack to talk to external services.
---

# `/atelier:extend-integrations` — Stage 7b: integration hooks (optional)

Only offers integration questions that are relevant to the pipeline the user built. If the pipeline has no design phase, we don't ask about Figma. If the pipeline doesn't start from tickets, we don't ask about issue trackers.

**State file:** reads and writes `.atelier/state.yaml`. See `../../references/state-schema.md`.

## Precondition

Read `.atelier/state.yaml`. Require `wiring` to be non-null — we need to know the pipeline shape and trigger before we can decide which integrations apply. If `wiring` is null:

> "Run `/atelier:wire` first so I know what the pipeline looks like."

## Which integrations are relevant

Enumerate each integration and check its gating condition against state:

| Integration | Gating condition | Common providers |
|-------------|------------------|------------------|
| **Issue tracking** | `wiring.trigger` contains `ticket` OR any phase produces a ticket artifact | Linear, Jira, GitHub Issues |
| **PR-based flow** | `wiring.trigger` contains `pr` OR `wiring.end_condition` ∈ {`pr_opened`, `merged`} | GitHub, GitLab |
| **Communication** | user opts in manually (not gated by pipeline) | Slack, Discord |
| **Design source of truth** | any phase named `design`, `interface`, or `explore` | Figma |
| **Error tracking** | pipeline has a `monitor` phase OR `wiring.end_condition=monitored` | Sentry, Datadog |
| **Observability** | same as error tracking | Datadog, Honeycomb, Grafana |
| **Multi-model council** | any skill in `review` phase has `catalog_choice=cross-model-review` | OpenAI, Gemini, other Claude models |
| **Browser automation** | any skill has `catalog_choice=qa-browser` OR codebase flag includes `ui` | Playwright, browse tooling |
| **Docs / knowledge** | `memory=external_vault` in ethos | Obsidian, Notion |

For each relevant integration, ask one or two questions: "Which provider?" + "Minimum credentials on disk vs env var vs OAuth?"

## Writing integration config

Store under `<plugin_root>/integrations.yaml`:

```yaml
issue_tracker:
  provider: "linear"
  team_key: "ENG"
  credentials: "env:LINEAR_API_KEY"
communication:
  provider: "slack"
  channel: "#eng-alerts"
  credentials: "env:SLACK_WEBHOOK_URL"
error_tracking:
  provider: "sentry"
  org: "my-org"
  project: "my-project"
  credentials: "env:SENTRY_AUTH_TOKEN"
```

Also update relevant skills so they know where to look. Delegate a sub-agent per affected skill:

```
Task: Patch a populated SKILL.md to reference integrations.yaml.
Skill path: <path>
Relevant integration: <provider + config>
Rules: Add a "Reads from" note in the skill body pointing at integrations.yaml. Add a concrete step showing how the skill calls the integration (API shape, expected response, error handling). Don't over-spec; keep the skill composable.
```

Collect results, show diff summary, ask for approval per skill.

## When a trigger needs an integration that isn't set up

If `wiring.trigger` includes `ticket` but no issue-tracker integration is configured, flag it and ask the user to pick one. The pipeline won't actually run until this is resolved.

## End-of-stage prompt

> "Integrations saved to `<plugin_root>/integrations.yaml`. Run `/atelier:extend-env`, `/atelier:extend-voice`, or `/atelier:finalize` when ready."
