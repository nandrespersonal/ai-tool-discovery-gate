# Steamroll Risk

## Purpose

Steamroll Risk is the risk that a proposed AI tool, workflow, automation, agent, plugin, or startup-like idea is displaced because the underlying model, platform, or ecosystem improves faster than the surrounding scaffold can justify itself.

This is a pre-build evaluation lens for AI Tool Discovery Gate.

## Origin of the phrase

Sam Altman described the risk in an interview:

> "There are two strategies to build on AI right now. There's one strategy which is to assume the model is not going to get better and then you kind of build all these little things on top of it. There's another strategy which is build assuming that OpenAI is going to stay on the same rate of trajectory and the models are going to keep getting better at the same pace... when we just do our fundamental job because we have a mission, we're going to steamroll you."

The quote is intentionally blunt. The product lesson is not to avoid building. The lesson is to avoid over-investing in brittle scaffolding around temporary model or platform limitations.

## Definition

Steamroll Risk asks:

> Is this work durable, or is it mostly compensating for a limitation that the next model, platform release, catalog, or ecosystem improvement may erase?

## What gets steamrolled

- Prompt wrappers that only compensate for weak model reasoning.
- Thin agents that exist only because a platform lacks a near-term workflow.
- Glue code around missing product features that are likely to arrive soon.
- Local catalogs or registries that duplicate emerging authoritative sources.
- Manual orchestration layers that better models or platform APIs may absorb.
- Tools whose value is only "the model cannot do this yet."

## What is more durable

- Context and memory layers.
- Trust, safety, review, and governance mechanisms.
- Evaluation harnesses.
- Workflow ownership and domain-specific decision records.
- Integration with systems of record.
- Observability, reliability, and operational-readiness patterns.
- Human-in-the-loop review and escalation paths.
- Decision memory explaining why build/adopt/extend/request/observe/incubate/stop decisions were made.

## Evaluation questions

Before recommending build, ask:

1. Is the value in the workflow, or only in compensating for current model weakness?
2. Would this still matter if the model gets substantially better in six months?
3. Would this still matter if the platform exposes the missing feature directly?
4. Does the artifact preserve durable context, governance, trust, integration, or ownership?
5. Can the work become an adapter, policy layer, evaluation layer, memory layer, or workflow layer if models improve?
6. What is the planned retirement, upstream, or integration path?
7. What evidence would prove the work should stop rather than continue?

## Recommendation impact

| Risk signal | Recommended bias |
|---|---|
| The idea is mainly scaffolding around model weakness | Observe or stop |
| The need is real but the durable shape is unclear | Incubate |
| A platform owner is likely to solve the gap | Request |
| The artifact creates reusable context, governance, evaluation, or integration | Extend or build |
| The local tool validates a durable workflow but overlaps with an emerging platform | Bridge, then course-correct |

## Relationship to course correction

AI Tool Discovery Gate evaluates Steamroll Risk before investment.

AI Tool Course Correction handles the post-overlap moment when a useful local artifact has already been steamrolled or partially displaced by a larger model, platform, or organizational release.
