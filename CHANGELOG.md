# Changelog

All notable changes to **RiskControl OS** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [4.0.0] — 2026-12-30

### Added
- **Initial public GitHub release** of RiskControl OS (`risk-controls-v4 (4).html`).
- **Enterprise Risk Dashboards** with three tabs: Executive Overview, Controls Analytics, and Compliance & Tags.
- **Interactive Domain × Severity Heatmap** and clickable Severity Donut chart.
- **Force-Directed Knowledge Graph** on HTML5 Canvas connecting Domains, Risks, Frameworks, Controls, and Tags with layer toggles, zoom/pan, drag physics, node search, and floating inspector.
- **Risk & Control Registry** with full-text search, sorting, pagination, active filter chips, and filtering by Severity, Domain, Framework, Tag, and Status (`Baseline` / `Proposed`).
- **Controls Register** flattening all controls with filters for Type (`P`/`D`/`C`/`Dr`), Owner, Effectiveness, Effort, Timeline, and Status.
- **Tags & Regulatory Frameworks Explorer** with live search and direct cross-filtering into the Risk Registry.
- **Slide-Over Detail Panel** with structured **How to Implement** and **How to Test** checklists for every control.
- **Expanded Risk Dataset:**
  - Baseline risks (`id` 1–422), including Deep Cybersecurity Risks (345–358), framework-specific cyber risks (359–368), business process risks (369–404), expanded framework risks (405–414), and deep framework review risks (415–422).
  - Proposed Excel expansion risks (`NEW-001`–`NEW-059`) covering 7 additional domains: Enterprise Governance, AI Governance, Third-Party & Supply Chain, Financial & Internal Controls, Data Governance, Environmental & Social, and Strategic & Reputational.
  - Framework-specific clause/section references (`FW_REFS`) for ISO 27001, ISO 28000, ISO 31000, NIST AI RMF, FCPA, UKBA, SOCI, SAMA, SEBI, and SOX.
- **GitHub Repository Documentation & Automation:** `README.md`, `LICENSE` (MIT), `ARCHITECTURE.md`, `DATA_SCHEMA.md`, `DEPLOYMENT.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, issue/PR templates, and automated GitHub Pages workflow.
