# Product Spec: AI Tool Discovery Gate

## Summary

AI Tool Discovery Gate is a federated discovery, inventory, and decision-support system for organizations managing fast-growing AI capability ecosystems.

Its job is to help a team answer:

> Should we build this, adopt something that already exists, extend an existing capability, request a platform change, observe the market, incubate a lightweight experiment, or stop?

The system is not a marketplace and not another catalog. It connects to existing sources and converts their inventory into decision-quality evidence.

## Users

- Engineers considering a new AI tool, plugin, skill, agent, script, or automation.
- Engineering leaders reviewing new investment proposals.
- Platform owners receiving extension or feature requests.
- Governance teams seeking durable decision records.
- Product and operations teams tracking repeated demand patterns.

## Minimum viable workflow

1. Capture a proposed capability idea.
2. Clarify the business problem, users, urgency, and expected outcome.
3. Select relevant discovery sources.
4. Pull structured inventory from existing catalogs, repositories, registries, and automation libraries.
5. Compare the proposed capability against existing capabilities.
6. Identify owners, contacts, extension paths, feature request paths, maturity, and adoption blockers.
7. Produce a recommendation: build, adopt, extend, request, observe, incubate, or stop.
8. Store the evaluation as Decision Memory.
9. Use aggregate Decision Memory for Organizational Learning.

## Inventory extraction requirement

The product is not only a list of catalog URLs. For every supported source, it must document how to pull inventory into a structured reference table.

Each source adapter should capture:

- entry point URL or API endpoint,
- authentication model,
- backing API, JSON file, static HTML selector, repository scan, package feed query, or DOM extraction strategy,
- pagination and chunking rules,
- extracted fields such as name, type, capability, owner, contact, source URL, category, keywords, component counts, freshness, maturity, and status,
- output schema,
- refresh timestamp,
- adapter version,
- extraction failure mode.

A source is only operationally integrated when the system can produce a repeatable inventory artifact that can be searched, compared, and cited.

## Recommendation outcomes

| Outcome | Meaning |
|---|---|
| Build | A new capability is justified because existing options do not satisfy the need. |
| Adopt | An existing capability should be used as-is. |
| Extend | An existing capability is close and should be expanded, configured, or integrated. |
| Request | The appropriate next step is a feature request, access request, or roadmap ask to an owner. |
| Observe | A capability or ecosystem exists but is immature; monitor before committing. |
| Incubate | Demand is emerging but uncertain; allow lightweight experimentation without production commitment. |
| Stop | Investment is not justified by the evidence. |

## Primary artifact

The primary output is a decision packet, not a search result list. The decision packet records:

- search scope,
- evidence examined,
- matching or adjacent capabilities,
- recommendation,
- rationale,
- owner,
- decision date,
- review date,
- follow-up actions.

## Success criteria

- Teams can show what they checked before building.
- Existing capabilities are adopted or extended more often.
- Duplicate investment is identified earlier.
- Capability gaps become visible across repeated decisions.
- Decision records remain useful after the original reviewers move on.
