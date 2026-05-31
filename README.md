# AI Spend & ROI Governance — Prototype

A single-page dashboard that shows how a company could track its spending on AI (large language model usage) and weigh that spending against the value it produces.

**This is a prototype built to demonstrate a framework — not a live system.** Every number you see is simulated. The point is to make the approach concrete and clickable, so the thinking can be reviewed and reused, not to report any real organisation's usage.

---

## What problem it addresses

When a company moves from traditional software (fixed per-seat licences) to AI tools, cost stops being predictable. You now pay per use — per "token" — and that cost rises and falls with how people work. The questions a finance or operations leader starts asking are:

- How much are we spending, and which teams are driving it?
- Are we using expensive tools for tasks that cheap tools could handle?
- Is the spending actually producing value, or just activity?

This dashboard is one answer to "what would a system that surfaces all of that look like?"

---

## How to view it

No installation, no setup, no account needed.

1. Download `ai-spend-governance-prototype.html`.
2. Double-click it (or right-click → open with your web browser).

It runs entirely in the browser as a single self-contained file. There is nothing to build or compile.

---

## What it shows

The dashboard is organised around four views, plus a headline strip of key metrics. Hover over any metric or section title (look for the ⓘ icon) for a plain-language explanation.

- **Overview** — total spend broken down by department, and how that spend splits across model price tiers (premium "frontier" models vs. cheaper "utility" models).
- **Efficiency** — average tokens used per task type, with a review threshold that flags tasks burning more than expected.
- **Recommendations** — specific, costed suggestions ("this team could move this task to a cheaper model and save $X/month"), each requiring human approval.
- **Value** — countable output per team (tickets resolved, documents drafted, etc.) shown beside spend, with a clear explanation of how far those numbers can and cannot be trusted as proof of return.

---

## The framework behind it

The design separates the work into three layers, distinguished by how exact each one can be:

| Layer | Job | Key property |
|---|---|---|
| **Data** | Count and cost every request | Deterministic arithmetic — exact, auditable, no AI involved |
| **Analysis** | Spot inefficiency and redundancy | Probabilistic signals, computed after the fact |
| **Decision** | Recommend changes | Human-approved; detection logic is simple rules, not AI |

The most important idea running through it: **cost can be measured exactly and continuously; value can only be estimated and confirmed periodically.** Keeping those two apart is what makes the numbers credible to a finance audience.

---

## A note on the data

All figures are illustrative and were chosen to show the framework clearly — including some deliberate examples of waste so the recommendation logic has something to find. They do not represent real usage, real prices, or any specific company.

---

## How it's built

A single HTML file using plain HTML, CSS, and a small amount of JavaScript (only for switching between tabs). No frameworks, no dependencies, no build step. This keeps it easy to open, easy to read, and easy to hand to anyone.

A React version of the same dashboard also exists, intended as a starting point if the prototype were ever extended into a live, data-driven application.

---

## Status

Prototype / demonstration. Not connected to any live data source.
