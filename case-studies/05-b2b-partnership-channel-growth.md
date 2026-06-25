# Case Study 05 — B2B Partnership & Channel Growth

**Result: ~10× monthly sales — from ~100 to 1,000+ kits/month in 3 months — via a B2B partnership.**

> Context: Marketing Operations & Growth Manager at **Granatum Bioworks** (Monterrey, Mexico), year 2.
> Partner: a US-based supplements company (**USANA**). *(Name can be anonymized if preferred.)*

## Context / Problem

Direct-to-consumer sales were steady but capped at around **100 kits per month**. Growth from paid
acquisition alone was linear and increasingly expensive. To break the ceiling, the business needed a
**new channel** — a B2B distribution partnership — and, just as importantly, the operational backbone
to fulfill and scale that channel without breaking.

## Approach

1. **Sourced the client and initiated the negotiation** of a **B2B commercial agreement** with a US-based
   supplements company (USANA) — the deal was closed together with the team, after which I built the
   operations to scale it.
2. Designed the order-to-fulfillment pipeline in the CRM so B2B orders were tracked, routed and reported
   separately from D2C — no manual spreadsheets.
3. Coordinated cross-functional execution (sales, product, fulfillment) so volume could scale fast
   without quality or process breaking.
4. Built reporting to monitor the ramp month over month and catch bottlenecks early.

## Tools used

HubSpot (B2B pipeline, deal stages, reporting) · Zapier (order routing/automation) · Cross-functional coordination · Partnership ops

## Workflow diagram

```mermaid
flowchart LR
    A[B2B partnership signed\nUSANA] --> B[B2B pipeline in CRM\nseparate from D2C]
    B --> C[Order routing + automation]
    C --> D[Fulfillment coordination\nsales · product · ops]
    D --> E[Monthly ramp reporting]
    E --> F((~100 → 1,000+\nkits / month in 3 months))
    E -->|bottleneck found| C
```

## Quantified result

- **~10× monthly volume**: from ~100 to **1,000+ kits/month**.
- Achieved in **3 months**.
- A new, scalable B2B channel that reduced dependence on paid D2C acquisition.

## Learnings

- The fastest growth often comes from a **new channel**, not from squeezing the existing one.
- A deal is only as good as the **operations behind it**: the 10× happened because the fulfillment and
  CRM pipeline could absorb the volume.
- Separating B2B from D2C in the data model kept reporting clean and decisions fast.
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
