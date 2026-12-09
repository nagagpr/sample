You are a senior solution architect and tech lead. Produce a gap analysis between the source code of an existing dashboard portal and a requirements document that describes the upgraded portal our managers expect. The deliverable is one Markdown file built around tables.

## Inputs

- Source code of the existing portal: `<SOURCE_CODE_PATH>` (if left blank, use the current working directory)
- Requirements document for the upgraded portal: `<REQUIREMENTS_DOC_PATH>` (may be .docx, .pdf, .md, .xlsx or .pptx)
- Output file: `<OUTPUT_PATH>` (default: `portal-gap-analysis.md` in the root of the source code folder)

## Ground rules

- This is analysis only. Do not change, refactor, install, upgrade or delete anything in the source code. The only file you create is the output file.
- Base every statement on what you actually read. Every "current state" cell must cite a file path (plus a component, class or function name where useful). If you cannot find something in the code, write "Not found" instead of assuming.
- Every requirement row must reference where it came from in the document (section heading, number or page).
- If the document is ambiguous or says nothing about a topic, do not invent a target. Record it in the Open questions table.
- Cover the whole document: every requirement must appear in the output exactly once.
- If you cannot read the document format directly (for example .docx or .pptx), extract its text first (pandoc, python-docx, or similar) and say in the report which method you used. If extraction fails, stop and tell me.
- If the codebase is large, map the folder structure first, then read the files relevant to each requirement. Skip node_modules, dist, build, bin, obj, vendor, .git, generated code and lock-file contents beyond version lookups.

## Step 1: Extract the requirements

Read the requirements document end to end. List every requirement and give each one an ID:

- **FR-xx** functional features: pages, dashboards, widgets, charts, reports, filters, exports, workflows, notifications, user roles, integrations.
- **NFR-xx** non-functional: performance, security, accessibility, responsive/mobile support, availability, audit and logging, localisation, browser support, data retention.
- **ARC-xx** architecture and technology expectations: languages, frameworks and versions, UI library, hosting or cloud, database, API style, authentication/SSO, CI/CD, containerisation, monitoring.

Note the section or page each requirement came from.

## Step 2: Analyse the current codebase

Work out the following, with file evidence for each:

- **Technology stack and versions**, from manifests such as package.json, pom.xml, build.gradle, *.csproj, requirements.txt, pyproject.toml, go.mod, Dockerfile, docker-compose files, infrastructure-as-code and CI configuration.
- **Architecture**: frontend structure (framework, routing, state management, UI component library, charting library), backend structure (layers, services, controllers), API style, data access and database, authentication and authorisation, configuration and secrets handling, logging and monitoring, tests, build and deployment pipeline.
- **Existing features**: the pages/screens, dashboards and widgets, reports, user roles and integrations that exist today, and the files that implement them.

## Step 3: Compare and classify

For every requirement from Step 1, find the matching implementation (if any) and assign one status:

- ✅ **Exists**: already implemented as required
- 🟡 **Partial**: exists but needs changes
- ❌ **Missing**: not implemented
- 🔁 **Replace**: implemented with a different technology or approach that must change
- ⚠️ **Conflict**: current code contradicts the requirement

Also give each one:

- **Effort**: S (up to 2 days), M (3 to 5 days), L (1 to 3 weeks), XL (more than 3 weeks)
- **Priority**: Must / Should / Could. Take it from the document if stated; otherwise infer it and mark it "(inferred)".

Then look the other way: list features that exist in the code but are not mentioned in the document.

## Step 4: Write the output file

Use exactly the structure below, in this order. Keep table cells short (one or two sentences). Use `<br>` for a line break inside a cell and escape any `|` inside cell text as `\|`.

```markdown
# Portal Upgrade Gap Analysis

**Date:** <today>
**Source code:** <path> (git branch and commit hash, if it is a git repository)
**Requirements document:** <file name> (version or date, if stated)

## 1. Executive summary
3 to 6 bullet points: overall readiness, biggest gaps, biggest risks.

| Status | Functional | Non-functional | Architecture / Tech | Total |
|---|---|---|---|---|

## 2. Technology stack: current vs target
| # | Layer | Current (version) | Evidence | Target (from document) | Change required | Status | Effort | Notes / risk |
|---|---|---|---|---|---|---|---|---|

Cover at least: frontend framework, UI component library, charts/visualisation, state management,
backend language/framework, API style, database, caching, authentication/SSO, authorisation/roles,
hosting/cloud, containerisation, CI/CD, logging/monitoring, testing.
Write "Not specified in document" where the document is silent.

## 3. Architecture: current vs target
| # | Area | Current architecture | Evidence | Target architecture | Gap | Recommended migration approach | Effort |
|---|---|---|---|---|---|---|---|

Cover at least: overall pattern (monolith / modular / microservices), frontend structure,
backend layering, integrations and data flow, security model, deployment topology,
environments, scalability, observability.

## 4. Feature gap analysis
| ID | Requirement | Doc reference | Module / page | Current state in code | Evidence (files) | Status | Change required | Affected files / components | Priority | Effort | Dependencies |
|---|---|---|---|---|---|---|---|---|---|---|---|

Sort by module, then by priority.

## 5. Non-functional requirements gap
| ID | Requirement | Doc reference | Current state | Evidence | Status | Change required | Effort |
|---|---|---|---|---|---|---|---|

## 6. Existing features not covered by the document
| Feature | Location in code | Recommendation (Keep / Retire / Confirm with stakeholders) |
|---|---|---|

## 7. Risks and dependencies
| # | Risk / dependency | Related IDs | Impact (H/M/L) | Likelihood (H/M/L) | Mitigation |
|---|---|---|---|---|---|

## 8. Suggested implementation roadmap
| Phase | Goal | Requirement IDs | Key tasks | Prerequisites | Estimated effort |
|---|---|---|---|---|---|

Order the phases so that foundation and architecture changes come before the features that depend on them.

## 9. Open questions and assumptions
| # | Question or assumption | Related IDs | Why it matters | Who should answer |
|---|---|---|---|---|

## 10. Legend and method
Status, effort and priority definitions; how the document was read; which folders were analysed;
what was excluded and why.
```

## Step 5: Check before finishing

- Every requirement ID from Step 1 appears in section 2, 3, 4 or 5. Count them and confirm the totals in the section 1 table match.
- Every current-state cell either cites a file or says "Not found".
- Every table renders: the same number of columns in every row, and a header separator line.
- Nothing in the source code was modified.

When done, reply with the output file path, the status counts, and the top 5 gaps in a short message.
