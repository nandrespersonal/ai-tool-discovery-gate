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
- Prior decision memory.

## Outcomes

| Outcome | Use when |
|---|---|
| Build | No suitable capability exists and ownership, support, and value are clear. |
| Adopt | A suitable supported capability already exists. |
| Extend | A nearby capability can be expanded or configured. |
| Request | The right owner exists but the capability gap should be handled upstream. |
| Observe | The ecosystem is real but immature; monitor before committing. |
| Incubate | Demand is emerging but uncertain; use lightweight experimentation. |
| Stop | Evidence does not justify investment. |

## Explainability requirements

Every recommendation should include:

- evidence considered,
- strongest matches,
- strongest gaps,
- owner and contact assumptions,
- risk and maturity considerations,
- rationale,
- follow-up actions,
- review date.

The engine should avoid unsupported certainty. If evidence is weak, the recommendation should say so and prefer observe, incubate, or request over pretending the search was exhaustive.
