# Case Study 01 — Multichannel Acquisition Funnels

**Result: +68% qualified leads and improved cost-per-lead across channels.**

> Context: Marketing Operations & Growth Manager at **Granatum Bioworks** (Monterrey, Mexico).

## Context / Problem

Paid acquisition ran across Google Ads, Meta and email, but the channels operated in silos.
Leads arrived unscored and inconsistently routed, so sales chased low-intent contacts while
cost-per-lead crept up. There was no single view of which channel produced *qualified* pipeline —
only raw lead volume.

## Approach

1. Mapped the full funnel from ad click → landing page → form → CRM → sales hand-off.
2. Unified tracking and UTM conventions so every lead carried its source, campaign and content.
3. Built a lead-scoring model (fit + behavior) to separate marketing-qualified leads (MQLs) from raw leads.
4. Routed scored leads automatically into the right pipeline stage, and fed channel-level
   qualified-lead data back into budget decisions.
5. Ran iterative A/B tests on creatives and landing pages to push cost-per-lead down.

## Tools used

Google Ads · Meta Business Manager · Email · HubSpot (forms, lead scoring, workflows) · GA4 · UTM governance

## Workflow diagram

```mermaid
flowchart LR
    A[Google Ads] --> D[Landing page + UTM]
    B[Meta Ads] --> D
    C[Email] --> D
    D --> E[HubSpot form]
    E --> F{Lead scoring\nfit + behavior}
    F -->|MQL| G[Sales pipeline]
    F -->|Nurture| H[Lifecycle emails]
    G --> I[(Channel ROI\nfeedback loop)]
    H --> I
    I --> A
    I --> B
```

## Quantified result

- **+68%** qualified leads.
- Improved **cost-per-lead** efficiency across all channels.
- Clear channel-level attribution that informed budget reallocation.

## Learnings

- Volume is vanity; **qualified** volume is the metric that changes sales outcomes.
- A shared UTM + scoring layer turns three disconnected channels into one comparable system.
- The feedback loop (qualified-lead data → budget) compounds: small weekly reallocations beat
  big one-off "campaign relaunches."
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
