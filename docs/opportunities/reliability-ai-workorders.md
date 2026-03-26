# Opportunity Card: Reliability AI to Work-Order Decisions

## Why This Matters

Many industrial programs stop at monitoring. The value step after that is simple to state and hard to implement: use AI to improve actual maintenance decisions.

## Why Now

- `Confirmed`: reliability monitoring already appears in the narrative
- `Confirmed`: predictive-maintenance intent is linked to the sensor-to-lake story
- `Workshop Hypothesis`: the next maturity step is prioritization and recommendation support for work orders

## Sponsor and Users

| Sponsor | Core users | Main value levers |
|---|---|---|
| Maintenance leadership | Reliability engineers, planners, maintenance supervisors | Less unplanned downtime, better maintenance timing, higher planner productivity |

## Core Data and Systems

- historian and sensor data
- alarms and events
- inspection notes
- work-order history
- spare parts and asset hierarchy

## AI Pattern

Time-series anomaly detection plus recommendation support grounded in maintenance history and asset context.

## Suggested First Pilot Scope

Choose one critical asset family with clear downtime economics. The pilot should:

1. predict or flag deteriorating behavior
2. attach evidence and similar-failure context
3. recommend maintenance action or inspection priority
4. require planner approval before action

## KPIs

- unplanned downtime hours
- precision of early warnings
- ratio of planned to unplanned interventions
- mean time to diagnose or triage

## Risks and Constraints

- not enough historical maintenance quality
- recommendations that are too vague for planners to trust
- failure to integrate with CMMS/EAM workflows
- safety concerns if recommendations are misread as autonomous decisions

## Best Companion Opportunities

- [Industrial Lakehouse Unification](industrial-lakehouse.md)
- [Ask the Plant Knowledge System](ask-the-plant.md)
- [AI Governance & Secure Rollout](ai-governance-rollout.md)

## Evidence Anchors

- OYAK traction narrative
- Microsoft manufacturing thesis
