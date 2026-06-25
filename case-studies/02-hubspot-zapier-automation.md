# Case Study 02 — HubSpot + Zapier CRM Automation

**Result: −50% operational cost by removing manual CRM work.**

> Context: Marketing Operations & Growth Manager at **Granatum Bioworks** (Monterrey, Mexico).

## Context / Problem

The CRM depended on manual data entry: copying leads between tools, updating properties by hand,
and stitching together apps that didn't talk to each other. This was slow, error-prone, and ate
hours that should have gone to strategy. Every new channel added more manual maintenance.

## Approach

1. Audited every recurring manual task and mapped where data entered, moved and got stale.
2. Designed HubSpot as the single source of truth, with a clear property schema and lifecycle stages.
3. Built Zapier automations to connect external tools → HubSpot (create/update contacts, log
   activities, sync deal stages), with `Code by Zapier` steps for the logic Zapier's UI couldn't handle.
4. Added guardrails: deduplication, validation, and error notifications so automation failures were visible.
5. Documented everything as SOPs so the system was maintainable, not a black box.

## Tools used

HubSpot (properties, workflows, lifecycle stages) · Zapier (multi-step Zaps, Code by Zapier) · Webhooks · Notion (SOPs)

## Workflow diagram

```mermaid
flowchart LR
    A[External tool / form / ad lead] -->|Webhook / trigger| B[Zapier Zap]
    B --> C[Code by Zapier\nnormalize + validate]
    C --> D{Contact exists?}
    D -->|Yes| E[Update HubSpot contact]
    D -->|No| F[Create HubSpot contact]
    E --> G[Set lifecycle stage + log activity]
    F --> G
    G --> H[HubSpot workflow\nrouting + notifications]
    C -->|Error| I[Alert: Slack/email]
```

## Illustrative snippets

> ⚠️ **Illustrative only** — reconstructed for this portfolio to show my approach, not production code.

**`Code by Zapier` step (JavaScript) — normalize and de-duplicate an inbound lead:**

```javascript
// ILLUSTRATIVE — Code by Zapier (Run JavaScript) step
// inputData = { email, firstName, lastName, source, utm_campaign }

const email = (inputData.email || "").trim().toLowerCase();
if (!email.includes("@")) {
  throw new Error("Invalid email — stop Zap and alert");
}

// Normalize names and build a clean payload for HubSpot
const clean = {
  email,
  firstname: (inputData.firstName || "").trim(),
  lastname: (inputData.lastName || "").trim(),
  lead_source: inputData.source || "unknown",
  utm_campaign: inputData.utm_campaign || "none",
  lifecyclestage: "lead",
};

// dedupe_key lets later steps decide create vs. update
output = { ...clean, dedupe_key: email };
```

**Illustrative HubSpot contact property schema (the data model behind the automation):**

```json
{
  "contact_properties": {
    "email":          { "type": "string", "unique": true },
    "lead_source":    { "type": "enumeration", "options": ["google_ads","meta","email","referral","organic"] },
    "utm_campaign":   { "type": "string" },
    "lead_score":     { "type": "number" },
    "lifecyclestage": { "type": "enumeration", "options": ["subscriber","lead","mql","sql","customer"] }
  }
}
```

## Quantified result

- **−50%** operational cost by eliminating manual data handling.
- Fewer human errors and a CRM that stayed clean automatically.
- Time reallocated from data entry to strategy and experimentation.

## Learnings

- Automate the **data model first**, the Zaps second — clean properties make every workflow simpler.
- Always build the *error path*: silent automation failures are worse than manual work.
- SOPs turn automation into a team asset instead of a single-person dependency.
<!-- Mermaid loader for GitHub Pages (ignored by GitHub repo view, which renders Mermaid natively) -->
<script type="module">
  import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.esm.min.mjs";
  document.querySelectorAll('code.language-mermaid').forEach((el) => {
    const host = el.closest('pre') || el;
    const div = document.createElement('div');
    div.className = 'mermaid';
    div.textContent = el.textContent;
    host.replaceWith(div);
  });
  mermaid.initialize({ startOnLoad: false });
  mermaid.run();
</script>
