# AI Tool Discovery Gate

Concept-preview repository for a preventative AI-tool governance assistant.

## What this is

AI Tool Discovery Gate helps a builder pause before creating another team, org, or department AI tool. Its core mode is:

> Grill Me Before You Build

The assistant challenges the builder to prove they have reasonably checked what already exists before starting development.

## Problem

AI makes it easy to create useful tools quickly. That speed also creates AI tool sprawl: overlapping agents, scripts, dashboards, plugins, and workflows that may duplicate enterprise platforms or adjacent team work.

The goal is not to block useful experimentation. The goal is to make the pre-build decision evidence-based.

## Intended outcome

Given a proposed AI tool idea, the assistant should produce a decision packet:

- problem statement,
- intended users,
- business urgency,
- existing platforms checked,
- existing agents/tools checked,
- extension paths checked,
- feature requests or roadmap asks identified,
- adoption blockers,
- duplication risk,
- recommendation: build, adopt, extend, request, or stop.

## Grill Me Before You Build questions

1. What business problem are we solving?
2. Who needs this, and what outcome changes if it works?
3. Which enterprise platforms already address this problem or adjacent workflows?
4. Which agents, plugins, skills, dashboards, scripts, or team-owned tools already exist?
5. Can an existing platform be extended through APIs, plugins, marketplace packages, agents, skills, config, or knowledge sources?
6. If the platform is close but incomplete, have we drafted a targeted feature request?
7. Is the blocker missing capability, missing access, missing docs, missing onboarding, or unfamiliarity?
8. What breaks if we wait for, extend, or request changes in the existing platform instead of building now?
9. What is uniquely specific about this need?
10. If we build anyway, when should we retire, integrate, or hand off the tool?

## What this is not

- Not a blanket anti-build policy.
- Not a replacement for platform teams.
- Not a compliance approval system.
- Not an autonomous blocker that prevents teams from experimenting.
- Not an executable product yet.

## Status

Concept preview. No executable code is included yet.

Any future implementation should complete security, privacy, and governance review before release or distribution.

