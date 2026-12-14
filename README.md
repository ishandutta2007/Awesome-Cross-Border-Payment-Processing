# Awesome-Cross-Border-Payment-Processing

## Top Cross-Border Payment Processing Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Multi-Currency Acquiring, Local Payment Methods (LPMs), Payment Orchestration Switches, FX Settlement & Interoperable Clearing Rails*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Cross-Border Payment Processing**. These tools enable merchants, marketplaces, and FinTechs to accept 150+ local currencies and regional payment methods (cards, UPI, PIX, SEPA, iDEAL, Boleto, mobile wallets), optimize smart payment routing across global acquirers, manage multi-currency FX treasuries, and execute instant international payouts.



**Examples** include Stripe Global Payments, Adyen, Airwallex, Wise Platform, dLocal, Payoneer, Rapyd, Checkout.com, Flywire, and Nuvei (the category leaders). 



**Open-source emphasis**: Dedicated open-source global card-acquiring networks are uncommon due to PCI-DSS Level 1, Visa/Mastercard principal memberships, and central bank money-transmitter licensing; therefore, this section is heavily expanded with open-source payment orchestration switches (`Hyperswitch`, `Kill Bill`, `Ever Gauzy`), interoperable real-time clearing protocols (`Mojaloop`, `Interledger / Rafiki`, `ISO 20022`), high-throughput financial ledgers (`Formance Ledger`, `TigerBeetle`, `Apache Fineract`), and self-hosted crypto/fiat checkout gateways (`BTCPay Server`, `Medusa`, `Saleor`) needed to build sovereign cross-border payment infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global cross-border payment processing market is valued at roughly **$222B–$397B** in commercial revenue (2025–2026) within a ~$625B broader global cross-border revenue pool. The sector exhibits **macro-level concentration** at the core clearing layer (dominated by G-SIB correspondent banks, SWIFT, and Visa/Mastercard) paired with **high fragmentation** at the merchant-acquiring and fintech orchestration layer, where specialized providers compete on local payment methods, FX spreads, and vertical-specific workflows.

## SaaS/Hosted Platforms

| Platform | Description | Revenue / Valuation | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Global Payments](https://stripe.com)** | Unified global payment infrastructure supporting 135+ currencies, Adaptive Acceptance, local payment methods, multi-currency settlement, and Stripe Connect marketplace payouts. | **$159B** valuation (~$6.8B net revenue) | **2.9% + $0.30**/tx (US domestic) + **1.5%** intl card + **1.0%** FX conversion | **$0/mo** pay-as-you-go forever; unlimited sandbox/test mode; no monthly minimum |
| **[Adyen](https://adyen.com)** | Single-platform enterprise payment processor, acquirer, and payout network featuring global local acquiring, RevenueAccelerate smart routing, and real-time risk management. | **~$29B–$30B** market cap (€2.36B FY25 net revenue) | **Interchange++** starting around Interchange + **~0.60% + $0.13**/tx | **$0/mo** test environment (sandbox) with unlimited API testing; live processing requires enterprise onboarding |
| **[Wise Platform](https://wise.com)** | Embedded cross-border payments and FX infrastructure enabling banks, enterprises, and software platforms to send instant, low-cost international transfers via Wise's global network. | **~$14.5B–$15B** market cap (~$2.5B FY26 net revenue) | **$0/mo**; **0.2%–0.33%** FX conversion + ~$31 one-time local account setup | **$0/mo** forever to hold 40+ currencies and receive domestic ACH/wire payments |
| **[Checkout.com](https://checkout.com)** | High-performance global cloud payment processor offering direct local acquiring, intelligent acceptance optimization, multi-currency payouts, and real-time network tokens. | **$12B** valuation ($750M annualized net revenue) | **Interchange++** starting around Interchange + **~0.95% + $0.20**/tx (enterprise) | **$0/mo** sandbox developer account with full API testing; no self-serve free live tier |
| **[Airwallex](https://airwallex.com)** | Global financial infrastructure and cross-border payment platform providing multi-currency borderless accounts, interbank FX rates, online checkout, and mass payouts. | **$11B** valuation (~$1.3B–$1.4B annualized revenue) | **Explore $0/mo** (Grow from **$12/user/mo**); **0.4%–0.5%** major FX, **1.0%** minor FX | **Explore ($0/mo)** forever: multi-currency global accounts, virtual cards, and baseline user seats |
| **[Nuvei](https://nuvei.com)** | Modular global payment technology platform supporting 700+ alternative payment methods, 150 currencies, smart cascading, and instant cross-border payouts. | **$6.3B** take-private valuation (~$1.2B+ annual revenue) | **2.9% + $0.30**/tx starting card rate (volume-tiered Interchange++ for enterprise) | **$0/mo** developer sandbox with test credentials; live account requires merchant underwriting |
| **[Rapyd](https://rapyd.net)** | Global Fintech-as-a-Service API network uniting local bank transfers, e-wallets, cash collection networks, card acquiring, and cross-border disbursements across 100+ countries. | **$4.5B** valuation (~$1.1B guided revenue) | **2.9% + $0.30**/tx starting card rate; local bank/wallet payouts from **$0.50–$2.00**/tx | **$0/mo** Client Portal sandbox with unlimited API simulation; live production requires KYB approval |
| **[dLocal](https://dlocal.com)** | Emerging-markets cross-border payment processor connecting global enterprise merchants to 900+ local payment methods across Latin America, Africa, Asia, and the Middle East. | **~$3.4B** market cap ($1.09B FY25 revenue) | **~2.5%–4.5%**/tx take-rate depending on emerging market & local payment method | **$0/mo** sandbox API environment for integration testing; live processing requires enterprise contract |
| **[Payoneer](https://payoneer.com)** | Cross-border B2B payment and marketplace settlement platform providing multi-currency receiving accounts, working capital, and global supplier/seller payouts. | **$2.75B** acquisition valuation (~$1.05B–$1.08B revenue) | **$29.95/yr** (if <$2,000/yr received); **0.5%–1.0%** FX/withdrawal, **~1%–3%** card/B2B | **$0/mo** forever when receiving ≥$2,000/yr; free receiving accounts in USD, EUR, GBP, JPY |
| **[Flywire](https://flywire.com)** | High-value cross-border payment enablement and receivables software specialized in education, healthcare, B2B, and international travel settlement. | **~$1.5B–$2.0B** market cap ($623M FY25 revenue) | **1.5%–3.0%** FX/processing spread embedded per high-value vertical transaction | **$0/mo** payer portal access; institutional/merchant onboarding via custom demo & contract |



## Open-Source GitHub Projects



- **[Hyperswitch (by Juspay)](https://github.com)**  

  Fast, modular, open-source payment switch written in Rust offering a unified API to route cross-border transactions across 50+ global PSPs, smart retry cascading, and PCI vaulting.



- **[Mojaloop](https://github.com)**  

  Open-source real-time interoperable payment switch engineered for instant, low-cost cross-border and domestic clearing across banks, mobile money operators, and PSPs.



- **[Interledger Protocol / Rafiki](https://github.com)**  

  Open-source implementation of the Interledger Protocol (ILP) enabling seamless, packetized cross-currency value transfer across heterogeneous payment networks and wallets.



- **[Kill Bill](https://github.com)**  

  Enterprise-grade open-source recurring billing and payments orchestration platform supporting multi-currency catalogs, plugin connectors for global PSPs, and payment retries.



- **[Formance Ledger](https://github.com)**  

  Open-source programmable financial ledger built for modeling multi-currency clearing accounts, FX conversion spreads, escrow holds, and complex marketplace split payouts.



- **[TigerBeetle](https://github.com)**  

  Mission-critical distributed financial accounting database engineered for ultra-high-throughput double-entry clearing and multi-currency settlement.



- **[Apache Fineract](https://github.com)**  

  Mature open-source core banking and financial ledger platform supporting multi-currency accounts, foreign exchange rates, international remittance workflows, and API banking.



- **[BTCPay Server](https://github.com)**  

  Self-hosted, zero-fee open-source payment processor enabling borderless Bitcoin and Lightning Network checkout with automated fiat-rate conversion and POS invoicing.



- **[Stellar Core & Anchor Platform](https://github.com)**  

  Open-source decentralized cross-border payment network and fiat-anchor reference architecture designed for low-cost international remittances and stablecoin settlement.



- **[XRPL (XRP Ledger — rippled)](https://github.com)**  

  Open-source decentralized ledger featuring built-in on-ledger decentralized exchange (DEX) pathfinding for automated cross-currency liquidity and settlement.



- **[ISO20022.js / Moov Fed & ACH Libraries](https://github.com)**  

  Open-source financial infrastructure libraries (`moov-io/ach`, `moov-io/wire`, `moov-io/iso8583`) for parsing, validating, and generating interbank clearing messages.



- **[ERPNext (Frappe Multi-Currency Accounting)](https://github.com)**  

  Full-featured open-source ERP supporting multi-currency invoicing, automated live exchange-rate fetching, FX gain/loss reconciliation, and international payment gateways.



- **[Odoo (Accounting & Multi-PSP Payment Providers)](https://github.com)**  

  Modular open-source business suite integrating Stripe, Adyen, Razorpay, Mollie, and SEPA/ISO 20022 batch payment files with automated multi-currency reconciliation.



- **[Lago](https://github.com)**  

  Open-source metering and usage-based billing API supporting multi-currency customer wallets, localized tax rules, and pluggable global payment processor connectors.



- **[Medusa](https://github.com)** & **[Saleor](https://github.com)**  

  Open-source headless commerce engines featuring multi-region, multi-currency pricing, localized tax calculation, and extensible cross-border payment provider plugins.



- **[ibantools](https://github.com)** & **[schwifty](https://github.com)**  

  Open-source libraries for strict programmatic validation of international IBANs, BIC/SWIFT codes, and national bank account identifiers prior to cross-border settlement.



### Additional Strong Open-Source Options



- **[OpenSanctions / yente](https://github.com)** for self-hosted real-time AML, PEP, and international sanctions screening across cross-border payees and senders.

- **[Beancount](https://github.com)** and **[hledger](https://github.com)** for plain-text, Git-versioned multi-currency accounting with exact FX lot and cost-basis tracking.

- **[n8n](https://github.com)** for orchestrating multi-PSP webhook normalization, failed-payment fallback routing, and automated FX rate alerts.

- **[Apache Superset](https://github.com)** and **[Metabase](https://github.com)** for analyzing cross-border authorization rates, interchange/FX fees, and chargeback ratios by country.

- Many community **Stripe / Adyen / Wise / Razorpay** open-source unified webhook processors and multi-currency reconciliation engines.



**Frameworks for building custom systems**: Combine **Hyperswitch** (smart multi-PSP routing & PCI vault), **Formance Ledger / TigerBeetle** (multi-currency clearing & FX sub-ledgers), **OpenSanctions yente** (AML/KYC screening), **Rafiki / ISO 20022** (interoperable settlement rails), and **Metabase** (global approval-rate analytics) for a sovereign Cross-Border Payment Processing stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.
