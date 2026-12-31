# Contributing to RiskControl OS

Thank you for helping improve **RiskControl OS**! This project is open and free for everyone to use, learn from, and contribute to.

---

## Ways to Contribute

- **Add or refine Risks & Controls** — Suggest new enterprise risks, improve descriptions, or add practical `implementSteps` and `testSteps`.
- **Expand Framework Mappings** — Map existing risks to additional regulatory standards in `RISK_FW` or add clause-level guidance in `FW_REFS`.
- **Fix Bugs or Data Typos** — Fix spelling issues, inconsistent IDs, or broken UI interactions.
- **Enhance UI / Knowledge Graph** — Improve accessibility, responsiveness, filtering, export features, or graph rendering performance.
- **Improve Documentation** — Clarify guides, add examples, or fix formatting.

---

## Getting Started

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/riskconsulting/RiskControls.git
   cd RiskControls
   ```
3. **Create a branch** for your change:
   ```bash
   git checkout -b feat/your-short-description
   ```
4. **Make your edits** carefully (follow [DATA_SCHEMA.md](DATA_SCHEMA.md) when editing risk, control, or framework data).
5. **Test locally** by opening `index.html` in a browser and checking:
   - No errors in the browser Developer Console (`F12` → Console).
   - Dashboards, Risk Registry, Controls Register, Tags & Frameworks, and Knowledge Graph all render properly.
   - Filters and slide-over detail panels work for your new or modified entries.
6. **Commit & Push**:
   ```bash
   git add .
   git commit -m "feat: concise description of your change"
   git push origin feat/your-short-description
   ```
7. **Open a Pull Request** using the repository's PR template.

---

## Data Contribution Rules

- Keep risk `id` values **unique** (numeric for baseline risks, `NEW-XXX` or agreed prefix for proposed additions).
- Use one of the valid control types: `P` (Preventive), `D` (Detective), `C` (Corrective), or `Dr` (Directive).
- Use standard severities: `Critical`, `High`, `Medium`, or `Low`.
- Ensure any framework ID added to `RISK_FW` exists in `FRAMEWORKS`.
- Ensure any domain used on a risk exists in `DOMAINS`.
- Write clear, jargon-free descriptions and actionable control steps.
- Never commit proprietary, confidential, or client-identifiable data.

---

## Commit Message Style

We recommend [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` new risk domain, framework, control set, or UI feature
- `fix:` bug fix, typo correction, or broken mapping
- `docs:` documentation updates
- `refactor:` code structure improvements without changing behavior
- `style:` CSS/visual adjustments

---

## Code of Conduct

All contributors are expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
