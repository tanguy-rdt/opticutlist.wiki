<!-- Generated from docs/ by publish-wiki.yml. Edit the main repository, not this page. -->

# OptiCutList developer documentation

These guides describe the implementation audited on 17 October 2026. Start with the authoritative [agent instructions](https://github.com/tanguy-rdt/opticutlist/blob/master/AGENTS.md) and [root architecture decisions](https://github.com/tanguy-rdt/opticutlist/blob/master/ARCHITECTURE.md). These guides explain how to navigate the implementation; they do not replace those rules.

## Reading order

1. [Getting started](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-getting-started): environment, commands, repository map and contribution workflow.
2. [Architecture](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-architecture): boundaries, composition, state, routing and discrepancy register.
3. [Domain model](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-domain-model): entities, identities, invariants and ownership.
4. [Features](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-features): current screens and end-to-end workflows.
5. [Optimization](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-optimization): candidate generation, ranking, constraints and editing.
6. [Stock management](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-stock-management): availability, consumption, offcuts, history and deletion.
7. [Persistence and JSON](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-persistence-and-json): stores, transactions and portable formats.
8. [PDF generation](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-pdf-generation): validated document pipeline, rendering and browser output.
9. [Testing](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-testing): regression suites, fixtures, test doubles and required checks.
10. [Safe maintenance](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-maintenance): field, storage, optimizer, inventory and JSON extension recipes.

Detailed references:

- [Storage](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-storage): every table/key/index, repository mechanics, transaction sequences and upgrades.
- [JSON formats](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-json-formats): exact portable envelopes, compatibility matrix and a separately labeled migration proposal.
- [Workflow traces](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-workflows): UI-to-service-to-storage sequences and error paths.
- [Wiki publishing](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-wiki-publishing): GitHub setup, authentication, managed files and offline publication tests.

Existing focused format references remain canonical examples:

- [Parts JSON import, version 1](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-parts-json).
- [Physical stock JSON exchange, version 1](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-stock-json-format).

## Where to start for maintenance

| Change | Read first | Main implementation entry |
| --- | --- | --- |
| Add a project field | Domain model; persistence and JSON | [cutting-project.ts](https://github.com/tanguy-rdt/opticutlist/blob/master/src/domain/model/cutting-project.ts) |
| Change panel selection | Features; stock management | [MaterialsView.vue](https://github.com/tanguy-rdt/opticutlist/blob/master/src/features/materials/MaterialsView.vue) |
| Change optimization ranking | Optimization; root architecture | [optimize-project.ts](https://github.com/tanguy-rdt/opticutlist/blob/master/src/domain/optimizer/optimize-project.ts) |
| Diagnose inventory conflicts | Stock management | [project-stock-service.ts](https://github.com/tanguy-rdt/opticutlist/blob/master/src/application/inventory/project-stock-service.ts) |
| Extend a file format | Persistence and JSON | [application/projects](https://github.com/tanguy-rdt/opticutlist/tree/master/src/application/projects) |
| Change PDF layout | PDF generation | [infrastructure/pdf](https://github.com/tanguy-rdt/opticutlist/tree/master/src/infrastructure/pdf) |
| Add a shared control | Architecture; testing | [shared/ui](https://github.com/tanguy-rdt/opticutlist/tree/master/src/shared/ui) |

## Audit coverage and limits

The audit covered all major `src/` directories: app, application (catalog, export, inventory, optimization, persistence, plans, projects), domain (models, compatibility, geometry, cutting trees, optimizer), every feature directory, infrastructure, shared UI and workers. Configuration, CI, public material manifest and representative unit/integration/regression suites were also inspected. Detailed source links in each guide identify the relevant boundary.

Mermaid diagrams are embedded in the relevant guides: system context/layers/modules/components and project save sequences in architecture; storage ER/read/write/reconciliation/upgrade diagrams in storage; domain values in domain model; user workflows in workflow traces; algorithm flows in optimization; rendering/output in PDF generation.

The [discrepancy register](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-architecture#guidance-and-implementation-discrepancies) records older statements that no longer match code. No application behavior or authoritative guidance was changed during this audit.

Source inspection and automated checks cannot establish real printer fidelity, browser-specific native PDF viewer behavior, production GitHub repository settings, storage quotas on individual devices or real-browser visual/accessibility behavior. Those remain manual verification areas. No browser or system software was installed.

## Keeping these guides current

Update the relevant guide when changing a public contract, ownership rule, store version, worker protocol or PDF pipeline. Keep exact schemas in source and link them instead of copying large schemas into prose. Recommendations are explicitly labeled; descriptions without that label refer to current code. Do not turn historical compatibility fields into newly supported UI features simply because they remain in a schema.

---

# Developer documentation

[Home](https://github.com/tanguy-rdt/opticutlist/wiki/Home)

## Reference

- [Implementation architecture](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-architecture)
- [Domain model and ownership](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-domain-model)
- [Feature map and user workflows](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-features)
- [Getting started](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-getting-started)
- [JSON exchange reference and compatibility](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-json-formats)
- [Safe maintenance and extension guide](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-maintenance)
- [Optimization, constraints and editing](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-optimization)
- [Parts JSON import (version 1)](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-parts-json)
- [PDF document generation](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-pdf-generation)
- [Persistence and JSON contracts](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-persistence-and-json)
- [Physical stock JSON exchange (version 1)](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-stock-json-format)
- [Physical stock management](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-stock-management)
- [IndexedDB storage reference](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-storage)
- [Testing and validation](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-testing)
- [Publishing developer documentation to GitHub Wiki](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-wiki-publishing)
- [End-to-end workflow reference](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-workflows)
