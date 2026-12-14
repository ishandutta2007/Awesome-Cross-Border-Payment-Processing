![Awesome Cross-Border Payment Processing](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cross-Border-Payment-Processing/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cross-Border-Payment-Processing/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Cross-Border-Payment-Processing?style=flat-square" alt="Last Commit" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌍 Awesome Cross-Border Payment Processing

## 🚀 Top Cross-Border Payment Processing Ecosystem (SaaS & Open-Source)

**Curated List of Global Payment Gateways, SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Multi-Currency Acquiring, Local Payment Methods (LPMs), Payment Orchestration Switches, FX Settlement & Interoperable Clearing Rails*  
**Last updated: December 2026**

This repository is a comprehensive, SEO-friendly directory tracking the leading **cross-border payment processing SaaS platforms** and **open-source fintech infrastructure** on GitHub. These tools enable merchants, marketplaces, and FinTechs to accept 150+ local currencies and regional payment methods (cards, UPI, PIX, SEPA, iDEAL, Boleto, mobile wallets), optimize smart payment routing across global acquirers, manage multi-currency FX treasuries, and execute instant international payouts.

**Examples** include Stripe Global Payments, Adyen, Airwallex, Wise Platform, dLocal, Payoneer, Rapyd, Checkout.com, Flywire, and Nuvei.

**Open-source emphasis**: Dedicated open-source global card-acquiring networks are uncommon due to PCI-DSS Level 1, Visa/Mastercard principal memberships, and central bank money-transmitter licensing; therefore, this section is heavily expanded with open-source payment orchestration switches (`Hyperswitch`, `Kill Bill`), interoperable real-time clearing protocols (`Mojaloop`, `Interledger / Rafiki`, `ISO 20022`), high-throughput financial ledgers (`TigerBeetle`, `Formance Ledger`, `Blnk`, `Apache Fineract`), and self-hosted crypto/fiat checkout gateways (`BTCPay Server`, `Medusa`, `Saleor`) needed to build sovereign cross-border payment infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💳 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global cross-border payment processing market is valued at roughly **$222B–$397B** in commercial revenue (2025–2026) within a ~$625B broader global cross-border revenue pool. The sector exhibits **macro-level concentration** at the core clearing layer (dominated by G-SIB correspondent banks, SWIFT, and Visa/Mastercard) paired with **high fragmentation** at the merchant-acquiring and fintech orchestration layer, where specialized providers compete on local payment methods, FX spreads, and vertical-specific workflows.

## 💳 SaaS/Hosted Platforms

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



## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Workflow automation platform for orchestrating multi-PSP webhook normalization, failed-payment fallback routing, and automated FX rate alerts.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Modern enterprise BI and data visualization platform for analyzing cross-border authorization rates, interchange/FX fees, and chargeback ratios by country.

- **[Odoo](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source business suite integrating Stripe, Adyen, Razorpay, Mollie, and SEPA/ISO 20022 batch payment files with automated multi-currency reconciliation.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Open-source analytics and SQL dashboarding tool for monitoring global payment approval rates, settlement latencies, and FX margin performance.

- **[Hyperswitch (by Juspay)](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  Fast, modular, open-source payment switch written in Rust offering a unified API to route cross-border transactions across 50+ global PSPs, smart retry cascading, and PCI vaulting.

- **[ERPNext (Frappe)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Full-featured open-source ERP supporting multi-currency invoicing, automated live exchange-rate fetching, FX gain/loss reconciliation, and international payment gateways.

- **[Medusa](https://github.com/medusajs/medusa)** [![GitHub_Stars](https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white)](https://github.com/medusajs/medusa/stargazers)  
  Open-source headless commerce engine featuring multi-region, multi-currency pricing, localized tax calculation, and extensible cross-border payment provider plugins.

- **[Saleor](https://github.com/saleor/saleor)** [![GitHub_Stars](https://img.shields.io/github/stars/saleor/saleor?style=social&color=white)](https://github.com/saleor/saleor/stargazers)  
  GraphQL-first open-source headless e-commerce platform with multi-channel, multi-currency checkout and localized payment gateway integrations.

- **[TigerBeetle](https://github.com/tigerbeetle/tigerbeetle)** [![GitHub_Stars](https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white)](https://github.com/tigerbeetle/tigerbeetle/stargazers)  
  Mission-critical distributed financial accounting database engineered for ultra-high-throughput double-entry clearing and multi-currency settlement.

- **[Lago](https://github.com/getlago/lago)** [![GitHub_Stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers)  
  Open-source metering and usage-based billing API supporting multi-currency customer wallets, localized tax rules, and pluggable global payment processor connectors.

- **[BTCPay Server](https://github.com/btcpayserver/btcpayserver)** [![GitHub_Stars](https://img.shields.io/github/stars/btcpayserver/btcpayserver?style=social&color=white)](https://github.com/btcpayserver/btcpayserver/stargazers)  
  Self-hosted, zero-fee open-source payment processor enabling borderless Bitcoin and Lightning Network checkout with automated fiat-rate conversion and POS invoicing.

- **[Beancount](https://github.com/beancount/beancount)** [![GitHub_Stars](https://img.shields.io/github/stars/beancount/beancount?style=social&color=white)](https://github.com/beancount/beancount/stargazers)  
  Plain-text, Git-versioned double-entry multi-currency accounting system with exact FX lot and cost-basis tracking.

- **[Kill Bill](https://github.com/killbill/killbill)** [![GitHub_Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  Enterprise-grade open-source recurring billing and payments orchestration platform supporting multi-currency catalogs, plugin connectors for global PSPs, and payment retries.

- **[XRPL (XRP Ledger — rippled)](https://github.com/XRPLF/rippled)** [![GitHub_Stars](https://img.shields.io/github/stars/XRPLF/rippled?style=social&color=white)](https://github.com/XRPLF/rippled/stargazers)  
  Open-source decentralized ledger featuring built-in on-ledger decentralized exchange (DEX) pathfinding for automated cross-currency liquidity and settlement.

- **[hledger](https://github.com/simonmichael/hledger)** [![GitHub_Stars](https://img.shields.io/github/stars/simonmichael/hledger?style=social&color=white)](https://github.com/simonmichael/hledger/stargazers)  
  Fast, portable plain-text accounting tool for tracking multi-currency balances, FX conversions, and cross-border cash flows.

- **[Stellar Core](https://github.com/stellar/stellar-core)** [![GitHub_Stars](https://img.shields.io/github/stars/stellar/stellar-core?style=social&color=white)](https://github.com/stellar/stellar-core/stargazers)  
  Open-source decentralized cross-border payment network and fiat-anchor reference architecture designed for low-cost international remittances and stablecoin settlement.

- **[Apache Fineract](https://github.com/apache/fineract)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/fineract?style=social&color=white)](https://github.com/apache/fineract/stargazers)  
  Mature open-source core banking and financial ledger platform supporting multi-currency accounts, foreign exchange rates, international remittance workflows, and API banking.

- **[Formance Ledger](https://github.com/formancehq/ledger)** [![GitHub_Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers)  
  Open-source programmable financial ledger built for modeling multi-currency clearing accounts, FX conversion spreads, escrow holds, and complex marketplace split payouts.

- **[Blnk](https://github.com/blnkfinance/blnk)** [![GitHub_Stars](https://img.shields.io/github/stars/blnkfinance/blnk?style=social&color=white)](https://github.com/blnkfinance/blnk/stargazers)  
  Open-source financial ledger for fintechs enabling double-entry bookkeeping, multi-currency wallets, escrow, and cross-border reconciliation.

- **[Moov ACH & Clearing Libraries](https://github.com/moov-io/ach)** [![GitHub_Stars](https://img.shields.io/github/stars/moov-io/ach?style=social&color=white)](https://github.com/moov-io/ach/stargazers)  
  Open-source financial infrastructure libraries (`moov-io/ach`, `moov-io/wire`, `moov-io/iso8583`) for parsing, validating, and generating interbank clearing messages.

- **[Interledger / Rafiki](https://github.com/interledger/rafiki)** [![GitHub_Stars](https://img.shields.io/github/stars/interledger/rafiki?style=social&color=white)](https://github.com/interledger/rafiki/stargazers)  
  Open-source implementation of the Interledger Protocol (ILP) enabling seamless, packetized cross-currency value transfer across heterogeneous payment networks and wallets.

- **[Mojaloop](https://github.com/mojaloop/mojaloop)** [![GitHub_Stars](https://img.shields.io/github/stars/mojaloop/mojaloop?style=social&color=white)](https://github.com/mojaloop/mojaloop/stargazers)  
  Open-source real-time interoperable payment switch engineered for instant, low-cost cross-border and domestic clearing across banks, mobile money operators, and PSPs.

- **[OpenSanctions / yente](https://github.com/opensanctions/yente)** [![GitHub_Stars](https://img.shields.io/github/stars/opensanctions/yente?style=social&color=white)](https://github.com/opensanctions/yente/stargazers)  
  Self-hosted real-time AML, PEP, and international sanctions screening API for cross-border payees and senders.

**Frameworks for building custom systems**: Combine **Hyperswitch** (smart multi-PSP routing & PCI vault), **Formance Ledger / TigerBeetle / Blnk** (multi-currency clearing & FX sub-ledgers), **OpenSanctions yente** (AML/KYC screening), **Rafiki / ISO 20022** (interoperable settlement rails), and **Metabase / Superset** (global approval-rate analytics) for a sovereign Cross-Border Payment Processing stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cross-Border-Payment-Processing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cross-Border-Payment-Processing&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Cross-Border Payment Processing**! If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute your favorite tools or updates
- 📢 **Share** it with your fintech, engineering, and payments network
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Cross-Border-Payment-Processing&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Cross-Border-Payment-Processing_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Cross-Border-Payment-Processing_growth.svg">
  </picture>
</a>
