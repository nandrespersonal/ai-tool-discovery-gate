# Conceptual Architecture

AI Tool Discovery Gate is organized around six conceptual layers.

## 1. Intake

Captures a proposed capability idea, including problem, users, desired outcome, urgency, constraints, and expected operating model.

## 2. Federated discovery

Queries existing capability sources without replacing them:

- AI plugin catalogs,
- agent catalogs,
- MCP registries,
- internal inventories,
- repository indexes,
- automation libraries,
- script collections,
- package registries,
- documentation and roadmap sources.

## 3. Inventory adapters

Each source has an adapter that knows how to pull structured inventory. Adapters record extraction method, schema, refresh time, failures, and ownership assumptions.

## 4. Evidence normalization

Normalizes source-specific records into a common capability reference model with names, types, descriptions, owners, contacts, URLs, keywords, freshness, maturity, and component counts.

## 5. Recommendation engine

Compares the proposed capability against normalized evidence and returns a recommendation: build, adopt, extend, request, observe, incubate, or stop.

## 6. Decision memory

Stores each evaluation as an organizational artifact that can be reviewed, reused, and aggregated for learning.
