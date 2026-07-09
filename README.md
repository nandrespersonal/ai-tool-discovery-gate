# AI Tool Discovery Gate

AI Tool Discovery Gate is a documentation-first concept repository for a federated AI capability discovery and governance platform.

It helps organizations make better engineering decisions before creating another AI tool, agent, plugin, skill, script, automation, MCP server, or workflow assistant.

## What this is

AI Tool Discovery Gate is a decision-support and governance system. It connects to existing capability sources, normalizes their metadata into searchable evidence, and produces an explainable recommendation.

Supported recommendation outcomes:

- **Build** - create a new capability because the need is real and existing options do not fit.
- **Adopt** - use an existing capability.
- **Extend** - add to or configure an existing capability.
- **Request** - ask an owning team or platform for a feature, integration, or access path.
- **Observe** - monitor an immature ecosystem before committing.
- **Incubate** - encourage lightweight experimentation because demand is emerging but uncertain.
- **Stop** - do not invest because the need, evidence, ownership, or differentiation is insufficient.

## What this is not

- Not an AI marketplace.
- Not another catalog.
- Not a replacement for architecture, security, privacy, legal, or compliance review.
- Not a blanket anti-build policy.
- Not an autonomous blocker.

## Core thesis

Organizations suffer from AI tool sprawl because teams repeatedly build capabilities that already exist, cannot discover existing capabilities, or lack durable decision records explaining why prior build/adopt decisions were made.

The product should connect to existing catalogs and inventories rather than replace them. The primary output is not search results. The primary output is an explainable recommendation supported by evidence.

## Repository map

- [Product Vision](docs/product-vision.md)
- [Problem Statement](docs/problem-statement.md)
- [Conceptual Architecture](docs/conceptual-architecture.md)
- [Federated Discovery Model](docs/federated-discovery-model.md)
- [Recommendation Engine](docs/recommendation-engine.md)
- [Decision Memory](docs/decision-memory.md)
- [Organizational Learning](docs/organizational-learning.md)
- [Governance Model](docs/governance-model.md)
- [Privacy & Boundaries](docs/privacy-boundaries.md)
- [Roadmap](docs/roadmap.md)
- [Product Spec](docs/product-spec.md)
- [Schemas](schemas/)
- [Example Payloads](examples/)
- [Prompt Templates](prompts/)

## Documentation-first quality bar

This repository is intentionally concept-first. The goal is to define the operating model, governance boundaries, data contracts, and decision artifacts before implementation.

Any implementation should preserve the core boundary: the system improves decision quality and reduces organizational duplication; it does not become the marketplace it queries.

## Related Concepts

This repository is part of a broader portfolio exploring AI-assisted engineering, engineering systems, and organizational effectiveness.

Related repositories:

- **Architecture-as-Code** - Converts architecture intent into structured, reviewable manifests and derived engineering artifacts.
- **Intelligent Work Intake** - Explores portfolio-aware work intake and AI-assisted decision support for attention allocation.
- **Operational Intelligence Patterns** - Captures operational judgment patterns that improve visibility, learning, and decision quality.
