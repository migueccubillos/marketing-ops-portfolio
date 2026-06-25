# Case Study 03 — Lifecycle & Retention Program

**Result: +40% customer retention, built with product and engineering.**

> Context: Marketing Operations & Growth Manager at **Granatum Bioworks** (Monterrey, Mexico).

## Context / Problem

Acquisition was working, but customers churned because post-signup communication was generic and
one-size-fits-all. There was no behavioral segmentation: an active power user and an at-risk,
disengaged user received the same emails. Retention was left to chance.

## Approach

1. Partnered with product and engineering to define meaningful behavioral events (activation,
   usage frequency, key feature adoption, inactivity).
2. Translated those events into **lifecycle stages** and an at-risk / churn-signal model.
3. Built segmented lifecycle programs: onboarding, activation nudges, re-engagement for at-risk
   users, and value reinforcement for healthy ones.
4. Measured cohort retention and iterated on the triggers and messaging.

## Tools used

HubSpot (lifecycle stages, lists, workflows) · Behavioral event data · Email · Cohort analysis

## Workflow diagram

```mermaid
flowchart TD
    A[New customer] --> B[Onboarding sequence]
    B --> C{Activated?\nkey action done}
    C -->|Yes| D[Healthy: value + upsell nudges]
    C -->|No| E[Activation help sequence]
    D --> F{Recent activity?}
    E --> F
    F -->|Inactive 30d| G[At-risk: re-engagement]
    F -->|Active| D
    G --> H{Re-engaged?}
    H -->|No| I[Churn-risk alert to CS]
    H -->|Yes| D
```

## Illustrative snippets

> ⚠️ **Illustrative only** — reconstructed for this portfolio to show my approach, not production code.

**Behavioral segmentation logic (JavaScript) — assign a lifecycle/health bucket:**

```javascript
// ILLUSTRATIVE — health/lifecycle classifier from behavioral signals
function classifyUser(user) {
  const { daysSinceSignup, daysSinceLastActive, keyActionsCount } = user;

  if (daysSinceSignup <= 14 && keyActionsCount === 0) return "onboarding_at_risk";
  if (keyActionsCount === 0)                          return "not_activated";
  if (daysSinceLastActive >= 30)                      return "at_risk";        // trigger re-engagement
  if (keyActionsCount >= 10 && daysSinceLastActive <= 7) return "power_user";  // upsell candidate
  return "healthy";
}

// The returned bucket maps to a HubSpot list → triggers the right lifecycle workflow.
```

**Illustrative lifecycle/event schema:**

```json
{
  "events": ["signup", "activation_key_action", "feature_used", "login"],
  "derived_properties": {
    "lifecycle_bucket": ["onboarding_at_risk","not_activated","at_risk","healthy","power_user"],
    "days_since_last_active": "number",
    "key_actions_count": "number"
  }
}
```

## Quantified result

- **+40%** customer retention.
- Communication matched to user behavior instead of generic blasts.
- A shared retention language across marketing, product and engineering.

## Learnings

- Retention is a **cross-functional** problem — the wins came from product + engineering defining
  the right events, not from email copy alone.
- "At-risk" must be defined by behavior, then acted on *before* churn, not after.
- Start simple (a handful of buckets) and let cohort data tell you where to add nuance.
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
