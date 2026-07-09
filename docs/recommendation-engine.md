# Recommendation Engine

The recommendation engine converts discovery evidence into an explainable next action.

## Inputs

- Proposed capability.
- Business problem.
- Intended users.
- Urgency.
- Constraints.
- Normalized inventory matches.
- Ownership and maturity signals.
- Adoption blockers.
- Extension paths.
- Feature request paths.
- Steamroll Risk.
- Prior decision memory.

## Outcomes

| Outcome | Use when |
|---|---|
| Build | No suitable capability exists and ownership, support, and value are clear. |
| Adopt | A suitable supported capability already exists. |
| Extend | A nearby capability can be expanded or configured. |
| Request | The right owner exists but the capability gap should be handled upstream. |
| Observe | The ecosystem is real but immature, or Steamroll Risk is high enough that the team should monitor before committing. |
| Incubate | Demand is emerging but uncertain; use lightweight experimentation without overbuilding brittle scaffolding. |
| Stop | Evidence does not justify investment. |

## Steamroll Risk lens

The engine should ask whether the proposed capability is durable or whether it is mostly scaffolding around a temporary model, platform, or ecosystem limitation.

High Steamroll Risk should push the recommendation toward:

- **Observe** when model or platform trajectory may soon eliminate the gap.
- **Incubate** when the workflow is promising but the right durable shape is unclear.
- **Request** when the better answer is to influence an upstream platform.
- **Stop** when the artifact would likely become obsolete before it creates durable value.

Lower Steamroll Risk exists when the value is in context, governance, evaluation, integration, ownership, workflow fit, operational trust, or decision memory rather than in compensating for a current model weakness.

## Explainability requirements

Every recommendation should include:

- evidence considered,
- strongest matches,
- strongest gaps,
- owner and contact assumptions,
- risk and maturity considerations,
- Steamroll Risk considerations,
- rationale,
- follow-up actions,
- review date.

The engine should avoid unsupported certainty. If evidence is weak, the recommendation should say so and prefer observe, incubate, or request over pretending the search was exhaustive.
