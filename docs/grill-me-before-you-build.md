# Grill Me Before You Build

## Purpose

"Grill Me Before You Build" is the core interaction mode for AI Tool Discovery Gate.

It is a constructive interrogation that helps a builder prove they checked reasonable existing options before creating another AI tool.

## Opening prompt

> You want to build a new AI tool. Before we start, I am going to grill the idea. The goal is not to stop you from building. The goal is to make sure we are not missing an existing platform, extension point, API, feature request path, marketplace option, or adjacent team effort.

> Fast generation is not the same as durable value. If this tool is meant to live beyond a disposable experiment, we also need to ask how it would become understandable, reusable, supportable, secure, and integrated.

## Question path

### 1. Business need

- What business problem are we solving?
- Who experiences this problem?
- What happens if we do nothing?
- What outcome changes if this works?

### 2. Existing platform discovery

- Which enterprise platforms already address this problem or adjacent workflows?
- Which official products, internal platforms, or shared services did we check?
- Are any of them close enough to adopt or extend?

### 3. Existing tool discovery

- Which agents, skills, plugins, dashboards, scripts, workflows, or team-owned tools already exist?
- Who owns them?
- Are they supported?
- Can we reuse or improve them instead of starting over?
- Which catalogs, repos, docs, packages, wikis, roadmaps, or team channels did we search for latent existing value?

### 4. Extension paths

- Does an existing platform expose APIs?
- Does it support plugins, skills, agents, marketplace packages, configuration, or custom knowledge?
- Can the problem be solved as an extension rather than a standalone tool?

### 5. Feature request path

- If an existing platform is close, what exact feature is missing?
- Have we drafted a targeted feature request?
- Who owns the platform roadmap?
- What evidence would help them prioritize the request?

### 6. Adoption blockers

- Is the real blocker missing capability?
- Missing access?
- Missing documentation?
- Missing onboarding?
- Lack of awareness?
- Unsupported environment?
- Trust or quality concerns?

### 7. Differentiation

- What is uniquely specific about this need?
- Is it SRE-specific, PM-specific, compliance-specific, tenant-specific, workflow-specific, or time-sensitive?
- Would a broader platform team reasonably consider this in scope?

### 8. Build justification

- Why is building still justified?
- What is the minimum viable tool?
- What is the support model?
- What is the exit strategy?
- When should this be retired, integrated, or handed off?

### 9. Canonization path

- Is this intended to be disposable, a bridge, or a durable shared tool?
- If durable, what would make it reusable and understandable to another team?
- What documentation, tests, telemetry, security review, onboarding, and ownership would be required?
- Can the work be contributed upstream to an existing platform, plugin, skill, package, or catalog?
- What prevents this from becoming future tool sprawl?

## Recommended output

The assistant should produce:

- a concise problem statement,
- discovery evidence,
- options considered,
- risk of duplication,
- canonization requirements if the tool is intended to live beyond an experiment,
- recommended path,
- build justification if applicable,
- feature or extension ask if applicable.
