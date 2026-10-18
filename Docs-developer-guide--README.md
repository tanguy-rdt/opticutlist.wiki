<!-- Generated from docs/ by cd.yml. Edit the main repository, not this page. -->

# Developer Guide

[Documentation home](https://github.com/tanguy-rdt/opticutlist/wiki/Home) / Developer Guide

Technical reference for contributors and maintainers. For installation and everyday use, start with the [User Guide](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-user-guide--README).

OptiCutList is an open-source, browser-based workspace for planning rectangular panel cuts. It connects materials, finished parts, physically owned stock, optimization and printable fabrication documents. Business data stays in the browser's IndexedDB by default; optional self-hosting uses one shared SQLite database while optimization stays in the browser.

This guide covers the implementation: find the owning module, understand its invariants, and follow a change safely from UI to persistence.

## Start here

| Your goal | Start with | Then explore |
| --- | --- | --- |
| Run the project locally | [Developer setup](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--getting-started#environment) | [Repository map](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--getting-started#repository-map) |
| Understand the system | [Architecture](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--architecture) | [Domain & business rules](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--domain-model) |
| Find a feature's implementation | [Application & UI](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--features) | [End-to-end workflow traces](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--workflows) |
| Make a safe first change | [Contribution workflow](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--getting-started#contribution-workflow) | [Testing](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--testing) · [Maintenance recipes](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--maintenance) |

### Your first contribution

1. **Run it.** Use the [local setup instructions](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--getting-started#environment); create a disposable project and explore Materials → Parts → Optimization → Cutting Plans → Stock.
2. **Trace it.** Choose a screen in the [feature map](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--features) and follow its [workflow trace](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--workflows) into the application service.
3. **Understand the boundary.** Read the relevant [domain invariant](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--domain-model#invariant-enforcement-and-failure-consequences) and [test suite](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--testing#test-boundaries).
4. **Change and verify.** Follow a [maintenance recipe](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--maintenance), add focused coverage, and run the [required checks](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--testing).

## Explore the documentation

| Area | Guides & references |
| --- | --- |
| **Architecture & domain** | [System architecture](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--architecture) · [Entities, ownership & invariants](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--domain-model) |
| **Data & persistence** | [Persistence overview](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--persistence-and-json) · [IndexedDB tables & transactions](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--storage) · [Self-hosted deployment & API](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--storage#self-hosted-storage) · [Docker & Portainer](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--deployment#standalone-docker-deployment) · [Standalone archive](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--deployment#standalone-archive) |
| **Optimization & inventory** | [Optimization engine](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--optimization) · [Physical stock & offcuts](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--stock-management) |
| **Application & documents** | [Screens & interactions](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--features) · [Workflow traces](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--workflows) · [Cutting plans & PDF](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--pdf-generation) |
| **Import & compatibility** | [JSON contracts](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--json-formats) · [Parts import](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--parts-json) · [Stock exchange](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--stock-json-format) |
| **Development** | [Developer setup](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--getting-started) · [Testing](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--testing) · [Safe contributions](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--maintenance) · [CI & releases](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--ci-cd) · [Wiki publishing](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--wiki-publishing) |

## Architecture at a glance

Vue features call injected application services. Pure domain code owns geometry and cutting rules; infrastructure implements persistence and document adapters. The optimizer runs in a Web Worker, while accepted-result persistence coordinates inventory changes.

```mermaid
flowchart TD
  UI[Vue UI and Pinia] --> Services[Application services and ports]
  Services --> Domain[Pure domain rules]
  Adapters[Dexie and PDF adapters] --> Services
  Adapters --> Domain
  Worker[Optimization worker adapter] --> Domain
```

This diagram shows dependency direction, not execution order. For composition and runtime flows, see [architecture](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--architecture#layers-and-dependency-direction). The configured storage backend is persistent truth; selection, hover, zoom and undo history are [transient state](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--architecture#data-flow-and-state-lifetime).

> **Two distinctions to learn early:** Catalog references are not owned inventory. A collision-free layout is not necessarily an executable guillotine cutting plan. Read [stock ownership](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--stock-management#owned-stock-versus-references) and [independent validation](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--optimization#geometry-and-independent-validation) before changing either boundary.

## Where do I find…?

| I need to… | Go directly to… |
| --- | --- |
| Locate a component, route or shared control | [Feature map](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--features) · [Routing](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--architecture#routing) · [Shared UI](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--architecture#shared-ui-and-assets) |
| Add a field without breaking existing projects | [Domain-field recipe](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--maintenance#introduce-a-domain-field) · [JSON compatibility](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--json-formats#compatibility-matrix-implemented-behavior) |
| Understand a table, index or migration | [Table catalog](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--storage#complete-table-catalog) · [Upgrade path](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--storage#implemented-upgrade-path-and-future-migrations) |
| Diagnose why a panel was chosen | [Stock preference & ranking](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--optimization#multi-panel-schedules-and-stock-preference) · [Search limitations](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--optimization#search-limitations-and-termination) |
| Investigate stock availability or a reconciliation conflict | [Contextual availability](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--stock-management#availability-is-contextual) · [Atomic reconciliation](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--storage#stock-reconciliation-transaction-trace) |
| Change PDF layout, preview, print or download | [PDF renderer map](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--pdf-generation#renderer-module-reference) · [Output lifecycle](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--pdf-generation#output-sequence-and-cleanup-ownership) |
| Debug an import or preserve a legacy file | [JSON compatibility matrix](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--json-formats#compatibility-matrix-implemented-behavior) · [Transfer workflows](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--workflows#file-transfers-and-settings) |
| Choose the right regression test | [Test boundaries](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--testing#test-boundaries) · [Invariant assertions](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--testing#assertion-patterns-that-catch-business-regressions) |

## Contribute with confidence

Read [AGENTS.md](https://github.com/tanguy-rdt/opticutlist/blob/master/AGENTS.md) and [ARCHITECTURE.md](https://github.com/tanguy-rdt/opticutlist/blob/master/ARCHITECTURE.md) before editing; they remain authoritative. Keep technical claims grounded in source, preserve identities and inventory history, and follow the [safe contribution guide](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--maintenance). Documentation changes follow the same review discipline as code.

These pages live in `docs/` and are [published automatically](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--wiki-publishing) to the Wiki. Edit the repository source, not generated Wiki pages. Stable page paths keep links working across both views.

## About this reference

The technical reference was audited on 17 October 2026 across the major source layers, configuration and representative regression suites. Detailed guides retain source links, compatibility guidance, limitations and explicitly labeled proposals. See the [discrepancy register](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--architecture#guidance-and-implementation-discrepancies) when historical guidance differs from code.

Source inspection does not establish real-printer fidelity, browser-native PDF behavior, production repository settings, device storage quotas or visual/accessibility behavior in real browsers. These remain manual verification areas. Update the relevant guide when changing a contract, ownership rule, database version, worker protocol or PDF pipeline.

---

**Continue exploring:** [Developer setup](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-developer-guide--getting-started) · [User Guide](https://github.com/tanguy-rdt/opticutlist/wiki/Docs-user-guide--README) · [Documentation home](https://github.com/tanguy-rdt/opticutlist/wiki/Home)
