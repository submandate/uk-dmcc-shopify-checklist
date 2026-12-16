# UK DMCC Act 2024 — Shopify Subscription Compliance Checklist (2027)

[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-10B981.svg)](LICENSE)
[![Shopify App Store](https://img.shields.io/badge/Shopify%20App%20Store-Live%20(14--Day%20Free%20Trial)-95BF47.svg)](https://apps.shopify.com/submandate-uk-dmcc-compliance)
[![Last Reviewed](https://img.shields.io/badge/Last%20Reviewed-16%20Dec%202026-0B1F3A.svg)](CHANGELOG.md)
[![UK DMCC Part 4 Ch. 2](https://img.shields.io/badge/UK%20DMCC-SI%202026%2F1275%20%C2%B7%201%20Jan%202027-blue.svg)](https://www.legislation.gov.uk/ukpga/2024/13/part/4/chapter/2/enacted)

An open-source, engineering-first operational checklist and platform gap reference for **UK Shopify & Shopify Plus merchants, retention teams, and agencies** preparing for the **UK Digital Markets, Competition and Consumers (DMCC) Act 2024 (Part 4, Chapter 2)** and the **Consumer Subscription Contracts (Cancellation and Information) Regulations 2026 (`SI 2026 No. 1275`)**.

> **Legislation Status (Verified 16 December 2026):** Primary legislation ([DMCC Act 2024, Part 4, Chapter 2, ss.254–281](https://www.legislation.gov.uk/ukpga/2024/13/part/4/chapter/2/enacted)) is enacted, and the secondary **Consumer Subscription Contracts (Cancellation and Information) Regulations 2026 (`SI 2026 No. 1275`)** were formally **made on 3 December 2026** and come into force on **1 January 2027**. Applies to **new qualifying UK consumer (B2C) subscription contracts entered into on or after 1 January 2027** (including auto-converting free trials and introductory discount plans; pre-2027 legacy contracts are not retrospectively converted and ordinary B2B contracts sit outside consumer scope). Direct CMA enforcement carries statutory maximum civil penalties up to **£300,000 or 10% of global turnover, whichever is higher**.
>
> **Shopify App Now Live:** Want automated PDP/Cart/Plus Checkout pre-contract boxes, a zero-login Guest Easy-Exit Hub, 35 reminder templates, and SHA-256 CMA inspection PDF dossiers (strict Level 0 Zero-PII, 5 non-PII scopes)? **[Install SubMandate on the Shopify App Store](https://apps.shopify.com/submandate-uk-dmcc-compliance)** *(Free Audit tier + 14-day free trial on Standard/Plus; $0 forever on Partner dev stores)*.
>
> **Non-Legal-Advice Notice:** This repository provides operational engineering documentation and public-signal reference benchmarks maintained by [SubMandate](https://submandate.com) (Julian Tryszczyla, Independent Software Developer, London, UK). It is not formal UK legal advice.

## 30-Second Quick Start (UK Merchants & Agencies)

| Goal | Action (Zero Customer PII) | Time |
| :--- | :--- | :---: |
| **1. Check a live UK store now** | Run our zero-login public storefront scan at [`submandate.com/audit`](https://submandate.com/audit) (`?url=yourstore.co.uk&autorun=1`) | **3 sec** |
| **2. Fix native Checkout Policy manually** | Copy store-tailored Schedule 23 wording from [`uk-dmcc-checkout-policy-template-2027`](https://submandate.com/guides/uk-dmcc-checkout-policy-template-2027) | **2 min** |
| **3. Automate PDP, Easy-Exit Hub & SHA-256 Proof** | Install **[SubMandate on the Shopify App Store](https://apps.shopify.com/submandate-uk-dmcc-compliance)** *(Free Audit tier + 14-day free trial; $0 forever on Partner dev stores)* | **10 min** |

---

## 2026 UK Empirical Benchmark Snapshot (998 Live UK Ltd Stores Audited)

On **7 December 2026** (25 days before the scheduled 1 January 2027 commencement), we ran an anonymised, zero-personal-data public-storefront audit across **1,000 verified UK Ltd/LLP Shopify subscription merchants** running **12 subscription stacks** (led by **Recharge 412, Appstle 245, Seal 125, Loop 63, Skio 35, Native 31, Bold 29, Recurpay 18, Subi 16**) alongside **Klaviyo** (**998 live-scanned**; 2 password-protected excluded, 0 WAF blocks). Full methodology, limitations, 12-stack matrix, and 14-vertical tables are published in the [2026 UK Shopify Subscription DMCC Benchmark Report](https://submandate.com/guides/uk-shopify-dmcc-benchmark-2026):

| Public Storefront / Policy Signal Checked | Prevalence Across 998 UK Ltd Stores | Statutory Hook |
| :--- | :---: | :--- |
| Native `/policies/subscription-policy` returned HTTP 404 or empty | **51.8%** (517 / 998) | DMCC s.256 |
| Standard public policies omitted explicit UK renewal / post-trial 14-day cooling-off text | **100.0%** (998 / 998) | DMCC ss.264–268 |
| No public renewal reminder timing language (despite 100% running Klaviyo) | **98.0%** (978 / 998) | DMCC ss.258–259 |
| No upfront clause stating who bears return postage on physical cooling-off cancellations | **80.9%** (807 / 998) | Pre-Contract Trap |
| No visible homepage/footer `"Manage Subscription"` or online exit link | **78.6%** (784 / 998) | DMCC s.260 |
| Overall public-signal score Grade D or F (`< 55 / 100`; mean `18.0 / 100`) | **99.1%** (989 / 998) | Combined Public Signals |

*(Scope note: Measures publicly visible Shopify homepage HTML and native `/policies/*` routes only; private backend Klaviyo flows or off-path FAQ pages are not observable in a public scan.)*

### Per-Stack Readiness & Setup Guides (From the `n = 998` UK Study)

| Billing Stack | Audited (`n`) | Mean Score | Missing Native Policy | Dedicated UK DMCC Guide |
| :--- | :---: | :---: | :---: | :--- |
| **Recharge** | 412 | `18.9 / 100` | `50.2%` | [Recharge UK DMCC Guide](https://submandate.com/guides/recharge-uk-dmcc) |
| **Appstle** | 245 | `18.9 / 100` | `49.4%` | [Appstle UK DMCC Guide](https://submandate.com/guides/appstle-uk-dmcc) |
| **Seal Subscriptions** | 125 | `15.0 / 100` | `60.0%` | [Seal Subscriptions UK DMCC Guide](https://submandate.com/guides/seal-uk-dmcc) |
| **Loop Subscriptions** | 63 | `22.6 / 100` | `39.7%` | [Loop Subscriptions UK DMCC Guide](https://submandate.com/guides/loop-uk-dmcc) |
| **Skio** | 35 | `16.1 / 100` | `40.0%` | [Skio UK DMCC Guide](https://submandate.com/guides/skio-uk-dmcc) |
| **Shopify Subscriptions (Native)** | 31 | `9.5 / 100` | `74.2%` | [Shopify Native Subscriptions UK DMCC Guide](https://submandate.com/guides/shopify-subscriptions-app-uk-dmcc) |
| **Bold Subscriptions** | 29 | `14.9 / 100` | `62.1%` | [Bold Subscriptions UK DMCC Guide](https://submandate.com/guides/bold-uk-dmcc) |

> **Upcoming Open Dataset (`2 January 2027`):** Star or watch this repository for our **Day-1 Enforcement Re-Scan** of the exact same `n = 998` UK Ltd cohort measuring real 25-day remediation rates across Recharge, Appstle, Seal, Loop, Skio, Bold, and Shopify Native.

---

## Free Zero-Login Browser Tools (No Signup, Zero Customer Personal Data)

- **[Live 3-Second Storefront Scanner & 0–100 Audit](https://submandate.com/audit)** — Paste any public UK Shopify URL to check these exact 6 public signals in real time, share `?url=<domain>&autorun=1` audit links, print clean A4 PDF reports, and score all 10 pillars locally.
- **[Free 5-Notice UK DMCC Template Generator (35 Templates)](https://submandate.com/templates)** — Generate store-personalised copy-paste templates across **Klaviyo, Shopify Flow, Shopify Email, Recharge, Appstle, Loop & Skio** (`ss.258`, `259`, `261`, `266`) with `.txt`/`.json` local downloads.
- **[Free UK DMCC Checkout Policy Starter Template](https://submandate.com/guides/uk-dmcc-checkout-policy-template-2027)** — Interactive copy-paste starter for *Shopify Settings → Policies → Purchase options cancellation policy* (works beside the Pay button and Shop Pay on Basic, Advanced & Plus).
- **[14-Day Cooling-Off Refund Calculator](https://submandate.com/calculator)** — Exact GBP math across Physical Goods (standard UK delivery cap & return clock), Digital Content (non-waivable renewal cooling-off), and Ongoing Services.
- **[Client-Side WebCrypto SHA-256 Verifier](https://submandate.com/verify)** — 100% browser-local RFC-8785 canonical JSON hash-chain and compliance evidence PDF verifier (`0` uploads).
- **[1-Page Agency CTO & DPO InfoSec Architecture Brief (PDF)](https://submandate.com/submandate-agency-infosec-brief.pdf)** — Documents all 5 granted Level-0 scopes, excluded customer PII scopes, WEUR D1 encryption, and GDPR webhook erasure.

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

## SubMandate Security Posture (For Agency CTOs & UK DPOs)

| Category | Exact Scopes / Architecture |
| :--- | :--- |
| **Granted Shopify Scopes (5 Non-PII Only)** | `read_products`, `read_themes`, `read_legal_policies`, `read_shipping`, `write_app_proxy` |
| **Explicitly Excluded PII Scopes** | Zero `read_customers`, zero `write_customers`, zero `read_orders`, zero payment/card tokens |
| **Runtime Data & Edge Hosting** | Shop-level metafield (`$app:submandate.compliance_config`) + Cloudflare Workers/D1 (`WEUR`) |
| **Continuous Anti-Drift & Proof** | Weekly automated compliance drift watch + monthly SHA-256 hash-chained proof snapshots |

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
