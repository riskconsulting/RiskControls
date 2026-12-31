# Data Schema Guide

All data in **RiskControl OS** lives in the first `<script>` block of `index.html`. When adding or editing entries, follow the structures below so all dashboards, filters, tables, and the Knowledge Graph stay consistent.

---

## 1. `DOMAINS`

Maps each domain name to its accent color and background tint (used in dashboard bar charts and Knowledge Graph hubs).

```js
const DOMAINS = {
  'Financial': { color: '#c07800', bg: '#fff8e8' },
  'Cybersecurity': { color: '#cc1c1c', bg: '#fef0f0' },
  // ...
};
```

- **Key:** Exact domain display name (must match `risk.domain`).
- **color:** Hex color for bars and graph hub node.
- **bg:** Subtle tint hex color.

---

## 2. `CT` (Control Types)

Defines the four standard control categories:

| Code | Label | Purpose |
|---|---|---|
| `P` | Preventive | Stops an undesirable event before it occurs |
| `D` | Detective | Identifies errors, anomalies, or breaches after/as they occur |
| `C` | Corrective | Remediates issues and restores normal operations |
| `Dr` | Directive | Sets policy, governance, standards, or mandatory guidance |

---

## 3. `RISKS`

Array of risk objects (sparse slots, if any, are normalized out via `RISKS.filter(Boolean)`).

### Required Fields

```js
{
  id: 423,                      // Unique number (baseline) or string like "NEW-060" (proposed)
  domain: 'Cybersecurity',      // Must match a key in DOMAINS
  title: 'Example Risk Title',  // Concise risk name
  severity: 'High',             // 'Critical' | 'High' | 'Medium' | 'Low'
  tags: ['tag-one', 'tag-two'], // Lowercase/hyphenated filter tags (no leading '#')
  desc: 'Plain-language summary of the risk and its potential impact.',
  controls: [ /* array of control objects */ ]
}
```

### Optional Fields

- `status`: `'Baseline'` (default if omitted) or `'Proposed'`. Items marked `'Proposed'` display a subtle **Proposed** badge and can be filtered in the UI.

### Control Object Schema (`risk.controls[]`)

```js
{
  name: 'Control Name',
  type: 'P',                          // 'P' | 'D' | 'C' | 'Dr'
  effectiveness: 'High',              // 'High' | 'Medium' | 'Low' | 'To be assessed'
  effort: 'Medium',                   // 'Low' | 'Medium' | 'High' | 'To be assessed'
  owner: 'IT',                        // Owner team/role (e.g., 'Finance', 'IT', 'Legal', 'HR', 'EHS', 'Operations')
  timeline: 'Short-term',             // 'Immediate' | 'Short-term' | 'Long-term' | 'Continuous' | 'Monthly' | 'Quarterly' | 'Annual' | 'Event-driven' | 'As required'
  detail: 'Detailed description of how the control operates.',
  // Optional fields:
  id: 'NEW-CTL-001',
  controlTypeLabel: 'Preventive/Detective',
  nature: 'Manual',                   // 'Manual' | 'Automated' | 'Hybrid'
  status: 'Proposed',                 // 'Baseline' | 'Proposed'
  implementSteps: [
    'Step 1 to implement...',
    'Step 2 to implement...'
  ],
  testSteps: [
    'Step 1 to test/verify...',
    'Step 2 to test/verify...'
  ]
}
```

> If `implementSteps` or `testSteps` are omitted, the slide-over detail panel automatically synthesizes structured checklists from `detail`, `type`, `owner`, and `timeline`.

---

## 4. `FRAMEWORKS`

Dictionary keyed by framework ID (referenced by `RISK_FW` and `FW_REFS`).

```js
FRAMEWORKS['ISO27001'] = {
  abbr: 'ISO 27001',
  name: 'ISO/IEC 27001',
  full: 'Information Security Management Systems',
  group: 'Cybersecurity',
  color: '#2563EB',
  proposed: false // Optional boolean
};
```

---

## 5. `RISK_FW`

Maps each `risk.id` to an array of framework IDs defined in `FRAMEWORKS`:

```js
const RISK_FW = {
  17: ['ISO27001', 'NIST-CSF', 'NIST-800-53', 'DORA'],
  'NEW-001': ['COSO-IC-2013', 'ISO31000', 'ISO31050', 'ISO38500'],
};
```

- Always ensure every framework ID in `RISK_FW` has a matching entry in `FRAMEWORKS`.

---

## 6. `FW_REFS`

Optional clause/section-level references per framework and risk ID:

```js
const FW_REFS = {
  'ISO27001': {
    17: 'A.8.7 Malware protection · A.8.13 Information backup · A.8.15 Logging'
  }
};
```
