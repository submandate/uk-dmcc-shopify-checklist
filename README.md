# UK DMCC Act 2024 — Shopify Subscription Engineering Checklist (1 Jan 2027)

An open-source technical reference maintained by **[SubMandate](https://submandate.com)** (London) for UK Shopify merchants, retention teams, and agencies preparing for the **UK Digital Markets, Competition and Consumers (DMCC) Act 2024 (Part 4, Ch. 2, ss.254–268)** and the **Consumer Subscription Contracts (Cancellation and Information) Regulations 2026**.

Applies to **new UK consumer subscription contracts entered into on or after 1 January 2027**, backed by direct CMA enforcement powers (up to £300,000 or 10% of global turnover).

> **Disclaimer:** Technical compliance workflow documentation only — not formal UK legal advice.

---

## 1. Checkout-Stage Key Pre-Contract Disclosure (By Shopify Tier)

| Shopify Tier | Native Mechanism | Engineering Notes |
| :--- | :--- | :--- |
| **Basic / Grow / Advanced** | `Settings -> Policies -> Purchase options cancellation policy` (`SUBSCRIPTION_POLICY`) | Custom Checkout UI Extensions are Plus-only. Populate `SUBSCRIPTION_POLICY` with plain-English auto-renewal, recurring price, trial step-up, cooling-off, and exit wording — Shopify surfaces this link beside the Pay button and in Shop Pay. |
| **Shopify Plus** | Native `SUBSCRIPTION_POLICY` **+** `purchase.checkout.block.render` Checkout UI Extension | Render on recurring cart lines only; geo-target to `GB` for international stores; avoid hard-blocking `buyerJourney.intercept` hooks that conflict with Shop Pay / Apple Pay accelerated checkouts. |

Detailed walkthrough: [Shopify Plus vs Basic UK DMCC Checkout Guide](https://submandate.com/guides/shopify-plus-vs-basic-uk-dmcc-checkout-2027)

---

## 2. PDP, Cart Drawer & Guest Easy-Exit (`s.260`)
- [ ] Display Key Pre-Contract summary directly beside the Subscribe & Save widget on PDPs (supporting dynamic selling-plan changes across Recharge, Skio, Appstle, Loop, Seal, and Shopify Subscriptions).
- [ ] Mirror recurring cadence and intro-offer step-up pricing inside the Cart Drawer.
- [ ] Surface a clear footer exit link to a straightforward online cancellation hub that does **not** trap subscribers behind lost magic links, password resets, or multi-step retention walls (`s.260`).

---

## 3. Klaviyo / Shopify Flow 5-Notice Transactional Matrix (`ss.258–261` & `s.266`)

| # | Statutory Notice | Legal Hook | Required Setting |
| :---: | :--- | :---: | :--- |
| 1 | Pre-trial / intro offer step-up reminder | `ss.258(1)–(4)` | **Transactional** (bypasses marketing opt-outs) |
| 2 | 6-month rolling renewal reminder | `ss.258(1)–(5)` | **Transactional** |
| 3 | Earlier additional advance reminder (12-month+ renewals) | `s.259(6)–(8)` | **Transactional** |
| 4 | **Standalone** post-renewal 14-day cooling-off notice (after trial step-up or 12m+ renewal) | `s.266` | **Transactional**, standalone email (no promo clutter) |
| 5 | Durable-medium cancellation confirmation | `s.261` | **Transactional**, immediate dispatch |

Full flow setup playbook: [Klaviyo UK DMCC 5-Notice Reminder Guide](https://submandate.com/guides/klaviyo-uk-dmcc-reminder-flows-2027)

---

## 4. 14-Day Cooling-Off Refund Rules (`ss.264–268`)
- **Physical Goods:** Outbound shipping reimbursement caps at your cheapest *standard* UK delivery rate. Pre-contract wording must explicitly state if the subscriber bears direct return postage — otherwise the trader can become liable for return shipping.
- **Digital Content:** Initial cooling-off can only be waived with all 4 statutory preconditions before access starts; **renewal cooling-off after a trial step-up or 12-month+ renewal is non-waivable** (proportionate refund required).
- **Ongoing Services:** Pro-rata daily deduction applies only if the consumer expressly requested performance to begin within the 14-day window.

Test exact GBP scenarios: [Free 14-Day Cooling-Off Refund Calculator](https://submandate.com/calculator)

---

## 5. Free Zero-Login Browser Tools
- **0–100 UK DMCC Readiness Self-Audit:** https://submandate.com/audit
- **14-Day Cooling-Off Refund Calculator:** https://submandate.com/calculator
- **Agency Partner Info (Level 0 Zero-PII):** https://submandate.com/partners
