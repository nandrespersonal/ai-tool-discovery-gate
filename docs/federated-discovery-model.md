# Federated Discovery Model

AI Tool Discovery Gate uses a federated discovery model. It does not centralize all capabilities into a new marketplace. It connects to existing systems and produces evidence for decisions.

## Source categories

| Category | Examples |
|---|---|
| Plugin catalogs | AI plugins, workflow plugins, domain-specific plugin registries |
| Agent catalogs | Production agents, experimental agents, assistant directories |
| Skill catalogs | Reusable prompt/process skills, agent capabilities |
| MCP registries | Model Context Protocol servers and tool bundles |
| Internal inventories | Service catalogs, operational tools, approved automation |
| Repositories | GitHub, internal source control, examples, templates |
| Automation libraries | Script collections, workflow packages, runbook automation |
| Package registries | npm, NuGet, Python, container registries, internal feeds |
| Documentation | Architecture docs, roadmap docs, governance docs |

## Source adapter lifecycle

1. Identify source.
2. Confirm it is a catalog, registry, inventory, repository, or evidence source.
3. Document access method.
4. Build extraction method.
5. Export normalized inventory.
6. Schedule or trigger periodic refresh.
7. Track failures and schema drift.
8. Use inventory in decision packets.

## Evidence quality levels

| Level | Meaning |
|---|---|
| Named | A source is known by name only. |
| Reachable | A concrete URL, command, or API endpoint exists. |
| Searchable | A user can search or browse the source. |
| Inventory extracted | The system can pull structured records. |
| Owner validated | A source owner has confirmed meaning, coverage, or status. |
| Operational | The source has a repeatable refresh process and stable schema. |
