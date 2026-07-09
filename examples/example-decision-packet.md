# Example Decision Packet

## Proposal

**Name:** Support handoff summarizer

**Summary:** A proposed assistant that summarizes long support handoff threads, extracts unresolved questions, and drafts next-step recommendations.

**Intended users:** Support engineers, incident responders, and team leads.

## Business need

Handoffs are inconsistent, and responders spend time reconstructing current status from long discussion threads.

Expected outcome: faster handoffs, clearer ownership, fewer repeated questions.

## Search scope

| Source | Status | Notes |
|---|---|---|
| Internal agent catalog | Inventory extracted | Found adjacent summarization agents. |
| Workflow automation library | Inventory extracted | Found reusable thread-parsing scripts. |
| Plugin registry | Checked | No exact handoff workflow match. |
| Architecture docs | Checked | Existing platform supports workflow extensions. |

## Evidence examined

| Evidence | Relevance | Notes |
|---|---|---|
| Generic thread summarizer agent | High | Strong summarization fit, weak support workflow fit. |
| Handoff template automation | Medium | Useful output structure but no AI summarization. |
| Platform extension model | High | Existing owner can add domain-specific extraction. |

## Recommendation

**Decision:** Extend

Do not immediately build a standalone tool. Extend the existing summarization capability with support-specific handoff fields, ownership metadata, and unresolved-question extraction.

## Rationale

The core summarization capability already exists. The differentiated need is workflow shape, output schema, and domain-specific prompts. Extending avoids duplication while preserving the ability to meet the specific support handoff need.

## Decision memory

| Field | Value |
|---|---|
| Owner | Support platform steward |
| Decision date | 2026-01-15 |
| Review date | 2026-04-15 |
| Follow-up actions | Contact platform owner; validate extension path; define handoff output schema. |
