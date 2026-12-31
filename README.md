# RiskControl OS

**Enterprise Risk, Controls & Knowledge Graph** — an open, zero-backend, browser-based GRC (Governance, Risk & Compliance) intelligence workspace built as a single self-contained HTML application.

[![License: MIT](https://img.shields.io/badge/License-MIT-0F6E56.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-2563EB.svg)](DEPLOYMENT.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-10B981.svg)](CONTRIBUTING.md)
[![Zero Dependencies](https://img.shields.io/badge/Runtime-Zero%20Backend-0D9488.svg)](#quick-start)

> **Free & Open Access:** This repository is publicly available under the [MIT License](LICENSE). Anyone can view, fork, self-host, or deploy it directly via GitHub Pages.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Risk Domains Covered](#risk-domains-covered)
- [Regulatory & Compliance Frameworks](#regulatory--compliance-frameworks)
- [Quick Start](#quick-start)
- [Repository Structure](#repository-structure)
- [Architecture & Data Schema](#architecture--data-schema)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)
- [Author](#author)

---

## Overview

**RiskControl OS** organizes enterprise risks, preventive/detective/corrective/directive controls, risk tags, and global regulatory frameworks into a fast, interactive web interface. Everything runs purely client-side in your browser—no servers, databases, build steps, or API keys are required.

Whether you are an internal auditor, GRC leader, CISO, compliance analyst, or student, you can use RiskControl OS to:

- Explore enterprise risk posture across **19 domains** (12 core + 7 proposed expansion domains).
- Trace relationships visually with an interactive **force-directed Knowledge Graph**.
- Filter and inspect **baseline risks** and **proposed Excel expansion risks (`NEW-001`–`NEW-059`)**.
- Review practical **"How to Implement"** and **"How to Test"** step-by-step guides for every control.
- Cross-reference risks against major global regulatory standards and clause-level references.

---

## Key Features

### 1. Enterprise Risk Dashboards
- **Executive Overview:** KPI cards (Total Risks, Total Controls, Critical Risks, Mapped Frameworks & Tags), Domain Distribution bar chart, interactive Severity Donut chart, and a clickable **Domain × Severity Risk Matrix** heatmap.
- **Controls Analytics:** Distribution by Control Type (`P` Preventive, `D` Detective, `C` Corrective, `Dr` Directive), Effectiveness profile, and Top Control Owners.
- **Compliance & Tags:** Top mapped frameworks bar chart and interactive tag cloud—every chart element cross-filters the Risk Registry.

### 2. Interactive Knowledge Graph
- Built on an HTML5 `<canvas>` with a custom **force-directed physics simulation**.
- Connects **Domain Hubs**, **Risks**, **Frameworks**, **Controls**, and **Tags**.
- Supports layer toggles, single-domain focus vs. all-domain cluster overview, node search, zoom/pan, node dragging, hover tooltips, and a floating node inspector.

### 3. Risk & Control Registry
- Paginated, searchable table (20 rows/page) covering title, description, tags, domain, controls, and frameworks.
- Multi-facet filtering by **Severity**, **Domain**, **Framework**, **Tag**, and **Status** (`Baseline` vs. `Proposed`).
- Sorting by Severity, Title, Most Controls, or Domain, plus removable active filter chips.

### 4. Controls Register
- Flattened inventory of all controls linked back to their parent risk and domain.
- Filters by **Control Type** (`P`, `D`, `C`, `Dr`), **Owner**, **Effectiveness**, **Effort**, **Timeline**, and **Status**.

### 5. Tags & Regulatory Frameworks Explorer
- Searchable directory of all extracted risk tags and mapped regulatory/compliance frameworks with risk counts and direct click-to-filter navigation.

### 6. Slide-Over Detail Panel
- Opens on any risk or control row click.
- Displays full risk description, mapped framework badges, control attributes (owner, effectiveness, effort, timeline), clickable tags, and structured **How to Implement** / **How to Test** checklists.

---

## Risk Domains Covered

| Core Enterprise Domains (12) | Proposed Expansion Domains (7) |
|---|---|
| Financial | Enterprise Governance |
| Cybersecurity | AI Governance |
| Operational | Third-Party & Supply Chain |
| Environmental | Financial & Internal Controls |
| Health & Safety | Data Governance |
| Geopolitical | Environmental & Social |
| Legal | Strategic & Reputational |
| Technology | |
| Supply Chain | |
| Reputational | |
| Strategic | |
| Human Capital | |

---

## Regulatory & Compliance Frameworks

RiskControl OS maps risks to global cybersecurity, privacy, financial, ESG, AI governance, and operational resilience frameworks, including (non-exhaustive):

- **Cybersecurity & IT:** ISO/IEC 27001, ISO/IEC 27002, ISO 27005, ISO 27017, ISO 27018, NIST CSF, NIST SP 800-53, NIST SP 800-161, NIST SP 800-171, NIST SP 800-207 (Zero Trust), NIST SP 800-218, CIS Controls, CSA CCM, COBIT, SOC 2, CMMC, FedRAMP, IEC 62443, EU CRA, ISO 29147, TISAX, ISO/SAE 21434, SWIFT CSCF
- **AI Governance:** ISO/IEC 42001, ISO/IEC 23894, ISO/IEC 42005, NIST AI RMF, EU AI Act, Google SAIF
- **Privacy & Data:** GDPR, ISO/IEC 27701, CCPA/CPRA, HIPAA, HITRUST, India DPDPA
- **Financial & Internal Controls:** SOX, COSO IC-2013, COSO FRM, IIA GIAS 2024, Three Lines Model, PCI-DSS, FATF Recommendations
- **Sector & Regional Regulations:** DORA, NIS2, EBA, APRA, FFIEC, MAS TRM, SAMA CSF, SEBI CSCRF, CERT-In, SOCI
- **ESG, Governance & Compliance:** ISO 31000, ISO 31050, ISO 22301, ISO 22316, ISO 28000, ISO 20400, ISO 37001, ISO 37002, ISO 37301, ISO 38500, ISO 19011, ISO 9001, ISO 14001, ISO 45001, CSRD, EUDR, GHG Protocol, TNFD, FCPA, UKBA, UNGP, OECD MNE

> Detailed clause and section references are included for key frameworks via `FW_REFS` (e.g., ISO 27001 Annex A, ISO 28000, ISO 31000, NIST AI RMF, FCPA, UKBA, SOCI, SAMA, SEBI, SOX).

---

## Quick Start

### Option 1: Open Locally (No Setup Required)
1. Clone or download this repository:
   ```bash
   git clone https://github.com/riskconsulting/RiskControls.git
   cd RiskControls
   ```
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari).

> **Note:** If you haven't copied the source app file yet, copy `risk-controls-v4 (4).html` into the repository root and rename it to `index.html` so GitHub Pages serves it automatically.

### Option 2: Live Hosted via GitHub Pages
Follow the steps in [DEPLOYMENT.md](DEPLOYMENT.md) to publish a free, public live URL at:
```text
https://riskconsulting.github.io/RiskControls/
```

---

## Repository Structure

```text
RiskControls/
├── index.html                           # Self-contained RiskControl OS application (copy from risk-controls-v4 (4).html)
├── README.md                            # Project overview & quick start
├── LICENSE                              # MIT License (free public access)
├── ARCHITECTURE.md                      # Technical design, UI views & graph engine
├── DATA_SCHEMA.md                       # Schema guide for risks, controls & frameworks
├── DEPLOYMENT.md                        # Free GitHub & GitHub Pages deployment guide
├── CONTRIBUTING.md                      # Contribution guidelines & checklist
├── CODE_OF_CONDUCT.md                   # Community Code of Conduct
├── SECURITY.md                          # Security & vulnerability reporting policy
├── CHANGELOG.md                         # Release history
├── .gitignore                           # Ignored files for clean git history
└── .github/
    ├── workflows/
    │   └── pages.yml                    # Automated GitHub Pages deployment workflow
    ├── pull_request_template.md         # PR checklist template
    └── ISSUE_TEMPLATE/
        ├── bug_report.md                # Bug report template
        ├── feature_request.md           # Feature request template
        └── new_risk_or_framework.md     # Risk / control / framework proposal template
```

---

## Architecture & Data Schema

- See [ARCHITECTURE.md](ARCHITECTURE.md) for the single-file app architecture, styling tokens, state management, and Knowledge Graph physics engine.
- See [DATA_SCHEMA.md](DATA_SCHEMA.md) for the structure of `DOMAINS`, `CT`, `RISKS`, `FRAMEWORKS`, `RISK_FW`, and `FW_REFS`.

---

## Contributing

Contributions are welcome! Whether you want to add a new risk domain, refine control implementation/testing steps, map a new regulatory framework, or fix a bug, please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

---

## Security

RiskControl OS is a static, client-side application with no backend or user data collection. If you spot a vulnerability (e.g., XSS risk in dynamic HTML rendering or a broken external link), please follow [SECURITY.md](SECURITY.md).

---

## License

This project is licensed under the [MIT License](LICENSE) — free to use, copy, modify, merge, publish, distribute, and share.

---

## Author

Created by **Rohit Muchhal** — [rohitmuchhal.com](https://rohitmuchhal.com)
