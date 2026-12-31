# Free Public GitHub & GitHub Pages Deployment Guide

Follow these steps to publish **RiskControl OS** as a **free, public GitHub repository** accessible to anyone with a browser.

---

## Step 1: Place the HTML File as `index.html`

GitHub Pages serves `index.html` automatically at the root URL.

1. Copy your source file:
   ```text
   C:\Users\Rohit Muchhal\Desktop\AG Projects\New folder\Risk and Controls\risk-controls-v4 (4).html
   ```
2. Paste it into this repository folder (`c:\Users\Rohit Muchhal\Desktop\Github Readiness\RiskControls\`).
3. Rename the copy to **`index.html`**.

---

## Step 2: Create a Public Repository on GitHub

1. Sign in to [github.com](https://github.com) and click **New repository** (`+` menu → **New repository**).
2. Set:
   - **Repository name:** e.g. `RiskControls` (or `risk-control-os`).
   - **Visibility:** **Public** (free for anyone to view, fork, and use).
   - **Do NOT** initialize with a README, `.gitignore`, or License (they are already created in this folder).
3. Click **Create repository**.

---

## Step 3: Push Your Files to GitHub

Open PowerShell in `c:\Users\Rohit Muchhal\Desktop\Github Readiness\RiskControls` and run:

```powershell
git init
git branch -M main
git add .
git commit -m "feat: initial public release of RiskControl OS"
git remote add origin https://github.com/riskconsulting/RiskControls.git
git push -u origin main
```

*(Replace `<your-username>` and `<your-repo-name>` with your actual GitHub username and repository name.)*

---

## Step 4: Enable Free Live Hosting (GitHub Pages)

This repository includes a ready-to-use GitHub Actions workflow at `.github/workflows/pages.yml`.

1. Open your repository on GitHub.
2. Go to **Settings** → **Pages** (in the left sidebar).
3. Under **Build and deployment** → **Source**, select **GitHub Actions**.
4. Go to the **Actions** tab (or push a small commit) to trigger **Deploy RiskControl OS to GitHub Pages**.
5. Once the workflow succeeds (usually under 30 seconds), your free live app will be available to anyone at:
   ```text
   https://riskconsulting.github.io/RiskControls/
   ```

*(Alternatively, you can select **Deploy from a branch** → `main` → `/ (root)` in Pages settings if you prefer not to use Actions.)*

---

## Step 5: Polish Your Repository Metadata

On your GitHub repo's main page, click the gear icon next to **About** and add:

- **Description:** `Enterprise Risk, Controls & Knowledge Graph — free, zero-backend GRC intelligence workspace.`
- **Website:** Your GitHub Pages URL (`https://riskconsulting.github.io/RiskControls/`).
- **Topics:** `grc`, `risk-management`, `internal-audit`, `compliance`, `controls`, `iso27001`, `nist`, `knowledge-graph`, `cybersecurity`, `ai-governance`

All URLs in `README.md` and `CONTRIBUTING.md` are already configured for `riskconsulting/RiskControls`.
