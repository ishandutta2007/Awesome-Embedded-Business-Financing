# Awesome-Embedded-Business-Financing

## Top Embedded Business Financing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Revenue-Based Financing, Merchant Cash Advances & Self-Hosted Lending Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Business Financing**. These tools help platforms offer capital to their business customers—covering everything from revenue-based financing and merchant cash advances embedded in payment processors to open-source loan management systems that handle origination, servicing, and collections on your own infrastructure.

**Examples** include Stripe Capital, Shopify Capital, Square Loans, PayPal Working Capital, Pipe, Clearco, Wayflyer, Fundbox, Parafin, and Liberis (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted lending infrastructure, open-source loan management, and community-driven financing platforms—ideal for fintechs and platforms seeking data sovereignty, avoiding per-origination or per-connection fees, and maintaining full control over underwriting logic and borrower data. The open-source landscape is genuinely functional: **Frappe Lending** provides a complete loan management system with origination, repayment, and accounting , **PaygOps Community Edition** offers a production-ready operations platform for PAYGO and asset-finance businesses , and **Apache Fineract LOS** delivers a standalone loan origination service with credit scoring and multi-stage approvals .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier / Fee) | Free Tier / Trial Limits |
| --- | --- | --- | --- |
| **[Stripe Capital](https://stripe.com/capital)** | **Embedded financing natively integrated into Stripe's payment platform.** Offers revenue-based advances and loans to eligible Stripe businesses, with automatic repayment through a percentage of daily sales. | Flat fee starting around **9%–15%+** of the borrowed amount (no origination, late, or early repayment fees); repaid via a fixed percentage of daily sales. | No free trial for Capital; 0-day trial (funding fee applies upon acceptance; eligibility requires ~3+ months of Stripe processing history). |
| **[Shopify Capital](https://www.shopify.com/capital)** | **Merchant cash advances for Shopify store owners.** Offers upfront capital repaid automatically through a percentage of daily Shopify sales. | Flat fixed fee (e.g., ~**13%** or custom factor rate) or monthly flat fee, repaid via a fixed percentage of daily sales. | No free trial for Capital; 0-day trial (invitation-only after ~90+ days of Shopify sales; Shopify store software itself has a 3-day free trial). |
| **[Square Loans](https://squareup.com/loans)** | **Revenue-based financing for Square sellers.** Offers loans repaid automatically through a percentage of daily card sales. | Flat fee typically ranging **10%–16%** of the borrowed principal (no interest or late fees); repaid via daily card sales over up to 18 months. | No free trial for Loans; 0-day trial (invitation-only for Square sellers; Square POS software has a free-forever basic tier and 30-day trial for Plus/Premium). |
| **[PayPal Working Capital](https://www.paypal.com/workingcapital)** | **Business loans for PayPal merchants.** Repaid automatically through a percentage of daily PayPal sales. | One-time fixed fee based on sales volume and chosen repayment percentage (10%–30% of daily PayPal sales; no interest or late fees). | No free trial for Working Capital; 0-day trial (no application fee; fee applies only when an advance is accepted). |
| **[Pipe](https://pipe.com/)** | **Revenue-based financing for SaaS and subscription businesses.** Offers upfront capital repaid through a fixed percentage of future monthly recurring revenue. | Dynamic trading/discount rate on future recurring revenue (no monthly SaaS subscription fee; rate determined by live metrics and market auction). | No free trial; 0-day trial (free to connect billing/accounting integrations and view funding offers; fee applies only upon trading contracts). |
| **[Clearco](https://clearco.com/)** | **Revenue-based financing for e-commerce and SaaS.** Offers capital repaid through a percentage of future revenue. | Flat fee starting from **3.5%–12.5%** of the funded amount over 4–12 month terms (no application fees, equity dilution, or personal guarantees). | No free trial; 0-day trial (free to connect sales/bank accounts and check funding capacity; fee applies only upon accepting an advance). |
| **[Wayflyer](https://wayflyer.com/)** | **Revenue-based financing for e-commerce brands.** Offers upfront capital for inventory and marketing, repaid through a percentage of future sales. | Flat fixed fee starting from **2%–15%** (typically **6%–12%**) of the funded amount (no application, origination, or prepayment fees). | No free trial for financing; 0-day trial (includes free-forever e-commerce & marketing analytics dashboard upon connecting store/ad accounts). |
| **[Fundbox](https://fundbox.com/)** | **Business loans and lines of credit for small businesses.** Offers fast capital with flexible repayment. | Flat fee starting at **4.66%** for 12-week plans (or **8.99%+** for 24-week plans); optional **Fundbox Plus** membership at **$99/month**. | No free trial; 0-day trial (free to apply with a soft credit pull; fees apply only when drawing funds). |
| **[Parafin](https://parafin.com/)** | **Embedded capital infrastructure for platforms.** Offers revenue-based financing as an API for marketplaces, payment processors, and SaaS platforms. | Flat capital fee typically around **10%–15%** of the advance amount (no application fees or compounding interest); repaid via daily sales percentage. | No free trial; 0-day trial (embedded natively in partner dashboards; merchants pay nothing to view offers). |
| **[Liberis](https://liberis.com/)** | **Embedded finance platform for merchants.** Offers revenue-based financing through partnerships with payment processors and platforms. | Factor rate starting from **1.1x–1.5x** (flat fixed fee agreed upfront, no compounding interest or early repayment penalties). | No free trial; 0-day trial (embedded via payment processor partners; fee applies only upon accepting funding). |

## Open-Source GitHub Projects

- **[Frappe Lending](https://github.com/frappe/lending)**  
  **The most complete open-source loan management system with full accounting integration.** **GPL-3.0**, built on Frappe Framework and ERPNext . **Full loan lifecycle**: loan products and origination, disbursement, repayment schedules, interest accrual, collections, write-offs, waivers, and loan servicing adjustments . **Accounting and ledgers**: automatic accounting entries, suspense accounting, and integrated ledgers through ERPNext . **Collateral/security management**: track collaterals, guarantees, and securities linked to loans . **Co-lending and loan transfers**: support shared loan models and partner accounting . **Portfolio and risk management**: monitor outstanding portfolio, classify loans, aging analysis, and DPD tracking . **API-first**: REST APIs for integration with credit bureaus, mobile front-ends, and fintech partners . **Deployment options**: Frappe Cloud (managed SaaS), self-hosted/on-premises, or hybrid . **Best for lenders, NBFCs, and fintechs** wanting a complete open-source loan management platform with accounting built in—not an embedded API, but a full system .

- **[PaygOps Community Edition](https://github.com/MasungaTech/PaygOps-Community)**  
  **The most production-ready open-source operations platform for PAYGO, asset-finance, and lending businesses.** **Released as free, open-source software in October 2026**, covering **80%+ of day-to-day PaygOps feature usage** . **Leads and clients**: lead capture, custom KYC forms, and client records . **Contracts and payments**: **cash sales, loans, asset-backed plans, subscription and usage-based contracts** with payment tracking, reconciliation, and adjustments . **PAYGO devices**: OpenPAYGO Token integration for compatible devices . **Inventory and assets**: stock management with movement tracking . **Offtaking**: managing produce purchases and accepting agricultural produce as loan repayment . **Account management**: user permissions, organizational hierarchies, client groups, and SMS campaigns . **API access and CSV exports** for integration and reporting . **Self-hosted with full data ownership**; ready-made cloud configurations available . **Best for last-mile distributors and asset-finance businesses** wanting a proven operations platform—particularly solar, clean cooking, and agriculture sectors .

- **[Apache Fineract Loan Origination System](https://github.com/apache/fineract)**  
  **The most complete open-source loan origination system with credit scoring and multi-stage approvals.** **Apache 2.0 licensed**, **proof-of-concept developed as part of GSoC 2026**—**not production-ready** without significant security hardening and testing . **Six-state application lifecycle**: DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED / REJECTED / REFERRED → DISBURSED . **Credit scoring engine** with configurable weights; **multi-stage approval routing** with role-based access control mapped to workflow stages . **JWT authentication** with separate customer and staff portals . **PostgreSQL** for LOS state; **Fineract remains the system of record** for loan accounts after disbursement . **Docker Compose** deployment with bundled PostgreSQL . **Best for developers** wanting a reference implementation for loan origination workflow with state machine validation and credit scoring—**validate stability before production use** .

- **[RPB Lending](https://github.com/info-rbp/rpb-lending)**  
  **Open-source loan management application built on Frappe and ERPNext.** **Core capabilities**: loan products, pricing, repayment schedules, loan leads and applications, disbursement, repayment, interest accrual, collateral/security management, delinquency processing, and accounting-linked operations through ERPNext . **Production-hardening focus**: stricter validation on whitelisted API methods, permission checks before sensitive writes, and regression coverage for origination edge cases . **Best for teams already on Frappe/ERPNext** wanting a lending module that integrates with their existing ERP .

- **[LoanCore (Microfinance)](https://github.com/imranbru99/microfinance-loan-management-system-micro-credit)**  
  **Production-ready open-source microfinance and digital lending platform.** **MIT licensed**, Laravel 11 . **Flexible repayment frequencies**: daily, weekly, or monthly installments . **Field credit officer mobility**: daily route collection sheets, printable daily manifests, and member onboarding from field terminals . **Interactive EMI calculator** with real-time sliders . **KYC form builder** with approval/rejection workflows . **Audit trails and session monitoring** . **Best for microfinance institutions and credit societies** wanting a field-ready lending platform with collection officer tools .

- **[CreditSetu](https://pypi.org/project/creditsetu/)**  
  **Open-source explainable credit intelligence engine for thin-file and alternative-data lending.** **MIT licensed**, Python . **Scores customers on behavioral transaction data**—including customers with **no bureau score at all** . **Three composable engines**: Intent, Capacity, Guardrail . **SHAP-backed explanations** and **regulator-style adverse action reason codes** . **Fit on your own historical data** with `true_repayment_capacity` and `is_stressed` columns . **Best for lenders wanting explainable credit scoring** for underbanked borrowers—not a full loan management system, but a scoring engine you embed in your underwriting workflow .

### Additional Strong Open-Source Options

- **recurr** (open source) — **Decentralized protocol for Verified Revenue-Based Financing (VRBF)** . **Revenue is the new collateral**: extracts bank statements to generate tamper-proof "Proof of Revenue," anchors MRR and Stability Score on Mantle blockchain, mints Revenue Bonds, and automates repayments through protocol-monitored cash flow . **KYC and compliance** built in . **Best for Web3-native lending platforms** wanting trustless revenue-based financing—not a traditional SaaS lending tool .
- **TPT Pay** (MIT) — **Open-source Stripe alternative with append-only double-entry ledger** . **Go-based**, PostgreSQL, NATS JetStream, HashiCorp Vault for card tokenization . **Stripe API v2024-06-20 compatible** . **Best as a payment infrastructure reference** for building embedded financing on top of an open payment stack .
- **Frappe Lending** and **RPB Lending** are both Frappe/ERPNext-based—**Frappe Lending is the upstream open-source project**, while **RPB Lending is a production-hardened fork** with stricter validation and permission checks .

**Frameworks for building custom systems**: Choose **Frappe Lending** for a complete loan management system with accounting , **PaygOps Community Edition** for asset-finance and PAYGO operations , or **Apache Fineract LOS** as a reference for loan origination workflow . For credit scoring, **CreditSetu** provides explainable underwriting for thin-file borrowers .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded business financing platforms handle sensitive borrower PII, bank statements, and credit data; enforce encryption at rest and in transit, least-privilege access, and compliance with applicable lending regulations (usury laws, fair lending, KYC/AML).
- **Embedded financing is a regulated activity.** **Commercial platforms (Stripe Capital, Shopify Capital, Square Loans) provide the lending rails and capital**—no open-source project can replicate their balance sheet, underwriting models, or regulatory licenses. **Open-source projects handle the software layer**: loan management (Frappe Lending, PaygOps), origination workflow (Apache Fineract LOS), and credit scoring (CreditSetu). **Apache Fineract LOS is explicitly a proof-of-concept**—not production-ready . **PaygOps Community Edition is production-ready** for PAYGO and asset-finance operations but is not a general-purpose embedded lending API . **Validate whether you need a managed capital provider (Stripe, Shopify, Parafin), a self-hosted loan management system (Frappe Lending, PaygOps), or a credit scoring engine (CreditSetu)** before committing.

---

**Made for fintech developers, platform engineers, and organizations building embedded lending infrastructure.**  
Let's make embedded business financing more open, auditable, and borrower-friendly.
