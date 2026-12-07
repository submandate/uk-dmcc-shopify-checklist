# UK DMCC Act 2024 — Shopify Subscription Compliance Checklist (2027)

[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-10B981.svg)](LICENSE)
[![Last Reviewed](https://img.shields.io/badge/Last%20Reviewed-7%20Dec%202026-0B1F3A.svg)](CHANGELOG.md)
[![UK DMCC Part 4 Ch. 2](https://img.shields.io/badge/UK%20DMCC-Part%204%20Ch.%202%20(ss.254--281)-blue.svg)](https://www.legislation.gov.uk/ukpga/2024/13/part/4/chapter/2/enacted)

An open-source, engineering-first operational checklist and platform gap reference for **UK Shopify & Shopify Plus merchants, retention teams, and agencies** preparing for the **UK Digital Markets, Competition and Consumers (DMCC) Act 2024 (Part 4, Chapter 2)** and the **Draft Consumer Subscription Contracts (Cancellation and Information) Regulations 2026**.

> **Legislation Status (Checked 7 December 2026):** Primary legislation ([DMCC Act 2024, Part 4, Chapter 2, ss.254–281](https://www.legislation.gov.uk/ukpga/2024/13/part/4/chapter/2/enacted)) is enacted. The secondary rules (*Draft Consumer Subscription Contracts (Cancellation and Information) Regulations 2026*, laid 19 October 2026; House of Commons Committee debate 23 November 2026) remain draft regulations scheduled to apply to **new UK consumer subscription contracts entered into on or after 1 January 2027**, subject to final Parliamentary approval. Direct CMA enforcement carries statutory maximum civil penalties up to **£300,000 or 10% of global turnover, whichever is higher**.
>
> **Non-Legal-Advice Notice:** This repository provides operational engineering documentation and public-signal reference benchmarks maintained by [SubMandate](https://submandate.com) (Julian Tryszczyla, Independent Software Developer, London, UK). It is not formal UK legal advice.

---

## 2026 UK Empirical Benchmark Snapshot (499 Live UK Ltd Stores Audited)

On **7 December 2026** (25 days before the scheduled 1 January 2027 commencement), we ran an anonymised, zero-personal-data public-storefront audit across **500 verified UK Ltd/LLP Shopify subscription merchants** running **Recharge (412), Appstle (68), Loop (12), or Skio (7) alongside Klaviyo** (**499 live-scanned**; 1 password-protected excluded). Full methodology, limitations, and 9-vertical tables are published in the [2026 UK Shopify Subscription DMCC Benchmark Report](https://submandate.com/guides/uk-shopify-dmcc-benchmark-2026):

| Public Storefront / Policy Signal Checked | Prevalence Across 499 UK Ltd Stores | Statutory Hook |
| :--- | :---: | :--- |
| Native `/policies/subscription-policy` returned HTTP 404 or empty | **50.3%** (251 / 499) | DMCC s.256 |
| Standard public policies omitted explicit UK renewal / post-trial 14-day cooling-off text | **100.0%** (499 / 499) | DMCC ss.264–268 |
| No public renewal reminder timing language (despite 100% running Klaviyo) | **98.4%** (491 / 499) | DMCC ss.258–259 |
| No upfront clause stating who bears return postage on physical cooling-off cancellations | **79.6%** (397 / 499) | Pre-Contract Trap |
| No visible homepage/footer `"Manage Subscription"` or online exit link | **73.1%** (365 / 499) | DMCC s.260 |
| Overall public-signal score Grade D or F (`< 55 / 100`; mean `18.9 / 100`) | **99.2%** (495 / 499) | Combined Public Signals |

*(Scope note: Measures publicly visible Shopify homepage HTML and native `/policies/*` routes only; private backend Klaviyo flows or off-path FAQ pages are not observable in a public scan.)*

---

## Free Zero-Login Browser Tools (No Signup, Zero Customer Personal Data)

- **[Live 3-Second Storefront Scanner & 0–100 Audit](https://submandate.com/audit)** — Paste any public UK Shopify URL to check these exact 6 public signals in real time + score all 10 pillars locally.
- **[Free UK DMCC Checkout Policy Starter Template](https://submandate.com/guides/uk-dmcc-checkout-policy-template-2027)** — Interactive copy-paste starter for *Shopify Settings → Policies → Purchase options cancellation policy* (works beside the Pay button and Shop Pay on Basic, Advanced & Plus).
- **[14-Day Cooling-Off Refund Calculator](https://submandate.com/calculator)** — Exact GBP math across Physical Goods (standard UK delivery cap & return clock), Digital Content (non-waivable renewal cooling-off), and Ongoing Services.
- **[Client-Side WebCrypto SHA-256 Verifier](https://submandate.com/verify)** — 100% browser-local RFC-8785 canonical JSON hash-chain and compliance evidence PDF verifier (`0` uploads).

---

## Part A — 8 Core UK Statutory Duties (`ss.254–268` DMCC Act 2024)

- [ ] **1. Key Pre-Contract Information on PDP & Cart (`s.256`, Sch. 23):** Display clear, prominent auto-renewal terms, exact recurring price, billing frequency, minimum term (if any), cooling-off right, reminder timing, and exit route before checkout — dynamically updating when a shopper switches selling plans (`allocation.price_adjustments.last.price`) and optionally UK-scoped (`localization.country.iso_code == 'GB'`).
- [ ] **2. Free Trial & Introductory Step-Up Disclosure (`s.256`):** Clearly highlight the exact full price charged after any trial or introductory discount and when the first full charge occurs.
- [ ] **3. Pre-Contract Disclosure Immediately Before Payment (`s.256`):**
  - *Basic / Grow / Advanced:* Populate **Shopify Settings → Policies → Purchase options cancellation policy** (`/policies/subscription-policy`) so terms appear beside the Pay button and Shop Pay.
  - *Shopify Plus:* Combine the native policy with a recurring-only Checkout UI Extension block above the Pay button.
- [ ] **4. Straightforward Online Cancellation (`s.260`):** Consumers who sign up online must be able to exit online in a straightforward way without dark-pattern friction or broken password/magic-link dead ends. Surface a clear footer link + logged-out guest cancellation notice fallback.
- [ ] **5. Durable-Medium End-of-Contract Confirmation (`s.261`):** Send a clear transactional confirmation email promptly upon cancellation confirming the contract has ended, the effective end date, and any applicable refund.
- [ ] **6. Statutory Renewal Reminders (`ss.258–259`):** Automate non-promotional transactional notices for:
  - Pre-trial / intro conversion (`ss.258(1)–(4)`);
  - Every 6 months on rolling contracts (`ss.258(1)–(5)`);
  - Additional earlier advance reminder on 12-month+ renewals (`s.259(6)–(8)`).
- [ ] **7. Standalone Post-Renewal 14-Day Cooling-Off Notice (`s.266`):** Send a standalone durable-medium cooling-off notice immediately after trial-to-paid conversion or a 12-month+ renewal.
- [ ] **8. Distinct Cooling-Off Refund Rules & Return-Postage Disclosure (`ss.264–268`):**
  - **Physical Goods:** Refund cheapest standard UK delivery only; 14-day refund clock from return receipt/proof of postage; **explicitly state upfront that the consumer bears return postage** or the merchant becomes liable.
  - **Digital Content:** Initial immediate-supply waiver requires strict 4-limb consent; **renewal cooling-off rights cannot be waived**.
  - **Ongoing Services:** Proportionate daily deduction applies only where the consumer expressly requested supply during the cooling-off period.

## Part B — 2 Recommended Operational Safeguards (Not Statutory Duties)

- [ ] **9. Tamper-Evident Disclosure Change History (SHA-256 Snapshots):** Maintain dated, versioned records of what selling-plan disclosures and policy wording were live on any given date so your team can respond cleanly to CMA enquiries or card-network disputes.
- [ ] **10. Exportable Compliance Evidence PDF Pack:** Generate a clean, dated internal audit pack ahead of 1 January 2027 and quarterly agency QBRs.

---

## Klaviyo 5-Notice Transactional Mapping (Alongside Recharge / Skio / Appstle / Loop)

| # | Statutory Notice | DMCC Ref | Klaviyo Flow Type | Trigger Event |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Pre-Trial / Intro Conversion Reminder | `ss.258(1)–(4)` | Transactional | Subscription Started (trial/intro SKU) + time delay before Cycle 2 |
| 2 | 6-Month Rolling Renewal Reminder | `ss.258(1)–(5)` | Transactional | 6-month active cohort milestone via Shopify Flow / billing webhook |
| 3 | 12-Month+ Additional Earlier Reminder | `s.259(6)–(8)` | Transactional | Annual+ plan cohort (two-stage advance + final reminder) |
| 4 | Standalone Post-Renewal Cooling-Off Notice | `s.266(1)–(3)` | Transactional | Successful trial-conversion charge or 12m+ renewal payment |
| 5 | End-of-Contract Cancellation Confirmation | `s.261` | Transactional | Subscription Cancelled event (immediate durable-medium receipt) |

Full implementation blueprint: [Klaviyo UK DMCC Reminder Flows Guide (2027)](https://submandate.com/guides/klaviyo-uk-dmcc-reminder-flows-2027).

---

## Primary UK Legislation & Official Sources

- **Primary Statute:** [Digital Markets, Competition and Consumers Act 2024 — Part 4, Chapter 2 (`ss.254–281`)](https://www.legislation.gov.uk/ukpga/2024/13/part/4/chapter/2/enacted) (`legislation.gov.uk`)
- **Explanatory Notes:** [DMCC Act 2024 Explanatory Notes — Subscription Contracts](https://www.legislation.gov.uk/ukpga/2024/13/notes/division/5/index.htm) (`legislation.gov.uk`)
- **Platform Comparison:** [Recharge, Skio, Appstle & Loop UK DMCC Gap Matrix](https://submandate.com/guides/recharge-skio-appstle-dmcc-compliance)
- **Checkout Comparison:** [Shopify Plus vs Basic & Advanced UK DMCC Checkout Guide](https://submandate.com/guides/shopify-plus-vs-basic-uk-dmcc-checkout-2027)

---

## Contributing

Spotted a Parliamentary commencement update, new CMA guidance, or a native feature update in Recharge, Skio, Appstle, Loop, or Seal? Open an issue using our templates or submit a pull request. See [CHANGELOG.md](CHANGELOG.md) for revision history.

## Licence

Released under the [MIT Licence](LICENSE).
