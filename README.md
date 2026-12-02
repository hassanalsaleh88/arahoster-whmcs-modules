# AraHoster WHMCS modules, theme and HTML templates

AraHoster is a hosting company that runs its own business on WHMCS. The modules, theme and templates listed here were built for that business first and are now sold to other hosting companies. This repository holds public documentation links. It contains no product code.

- Compare everything on one page, with the WHMCS module type of each product: https://arahoster.com/marketplace
- Developer profile on the WHMCS Marketplace: https://marketplace.whmcs.com/group/Arahoster
- Licences, downloads and support: https://me.arahoster.com

Prices change, so this README does not list them. The current price of each product is on its product page and in the store.

## Contents

- [WHMCS modules](#whmcs-modules)
  - [Ultimate Suite for WHMCS](#ultimate-suite-for-whmcs)
  - [eKYC Guard for WHMCS](#ekyc-guard-for-whmcs)
  - [Reseller Suite for WHMCS](#reseller-suite-for-whmcs)
  - [VPS Reseller Pro for Contabo](#vps-reseller-pro-for-contabo)
- [WHMCS theme](#whmcs-theme)
  - [AraTheme for WHMCS](#aratheme-for-whmcs)
- [HTML website templates](#html-website-templates)
  - [AraHost: hosting company website template](#arahost-hosting-company-website-template)
  - [AraSites: HTML website templates](#arasites-html-website-templates)
- [Which product do I need?](#which-product-do-i-need)
- [Buying, licences and support](#buying-licences-and-support)
- [Guides](#guides)

## WHMCS modules

### Ultimate Suite for WHMCS

An all-in-one WHMCS addon module. It replaces several separate addons with one, and it has a free plan.

**What it does**

- **AI ticket replies.** Answers support tickets with AI, in your own tone.
- **Billing automation.** Helps invoices get paid faster, with options such as one invoice per month and payment gateway fees.
- **Profit view.** Shows what each client and service actually earns you.
- **Ask your business.** Ask questions about your WHMCS data in plain language.
- **Fraud protection, 2FA and CAPTCHA.** Extra checks on orders and logins.
- **Smart Credit Manager and Smart Abuse Center.** Manage client credit and handle abuse reports in one place.
- **Database tools.** Clean old logs and leftovers from removed addons, bulk delete clients, and keep WHMCS fast. Settings changes can be reverted.
- **Notifications.** For example WhatsApp notifications and disk and bandwidth usage alerts.

**Who it is for:** hosting companies that want fewer tickets, faster payments and one addon instead of many.

**Licence:** free forever, or a monthly or yearly subscription per WHMCS installation (Pro and Enterprise plans).

**Requirements:** WHMCS 8.9+, PHP 8.1+, ionCube Loader v14+.

**Links:** [Product page](https://arahoster.com/marketplace/ultimate-suite-for-whmcs) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/8717-ultimate-suite-for-whmcs) · [Installation guide](https://me.arahoster.com/knowledgebase/5046/Arahoster-Ultimate-Suite-for-WHMCS--Installation-Setup-and-How-It-Works.html) · [Feature guide](https://me.arahoster.com/knowledgebase/5049/Arahoster-Ultimate-Suite-for-WHMCS--Feature-Guide-How-Every-Tool-Works.html) · [Changelog](https://me.arahoster.com/knowledgebase/5050)

### eKYC Guard for WHMCS

Identity verification (KYC) for WHMCS. It checks who the customer is before services and domains are provisioned.

**How it works**

1. An order comes in.
2. The customer verifies their identity with the verification provider you chose.
3. eKYC Guard checks the result.
4. The order is released, or sent to your team for review. Nothing is provisioned before that (provisioning gate).

**More features**

- Verify again when identity details change.
- Compliance export of verification records.
- Supported providers: Didit, Stripe Identity, Sumsub, Onfido, Persona, Shufti Pro, DigiLocker (India) and ProofAge.
- If the licence expires, enforcement switches off and new orders provision as normal, so sales never stop.

**Who it is for:** hosts, VPS sellers and domain resellers hit by stolen cards, chargebacks or abuse orders.

**Licence:** monthly or yearly per WHMCS installation. Fees of the verification provider are billed by that provider.

**Requirements:** WHMCS 8.9 to 9.0.x, PHP 8.1+.

**Links:** [Product page](https://arahoster.com/marketplace/ekyc-guard) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/8774-ekyc-guard-identity-verification-fraud-prevention-for-whmcs) · [Installation guide](https://me.arahoster.com/knowledgebase/5047/eKYC-Guard-for-WHMCS--Installation-Setup-and-How-It-Works.html)

### Reseller Suite for WHMCS

A reseller program for your own WHMCS. Your resellers sell your domains, hosting and services through a signed API or through white-label stores on their own domain.

**What it does**

- **Prepaid balance.** Every reseller order is paid from a prepaid balance before anything is activated or renewed. No credit and no negative balance.
- **Groups, levels and prices.** Set different prices for different reseller groups.
- **Domain reselling and product reselling.** Resellers sell your domains, hosting and other products.
- **Signed API and webhooks.** Resellers connect their own systems with HMAC-signed requests.
- **White-label stores.** Each reseller can run a store with their own brand and domain.
- **Reseller statement and payouts.** Clear records of every balance change.
- **Applications and partner network.** Accept new resellers through an application process.
- **Four languages** in the reseller area.

**Who it is for:** hosting companies that want to sell through resellers, with everything paid from a prepaid balance first.

**Licence:** monthly or yearly, in three editions, with updates and support included.

**Requirements:** WHMCS 8.13+, PHP 8.2 to 8.3, ionCube Loader 14+.

**Links:** [Product page](https://arahoster.com/marketplace/reseller-suite) · [Editions](https://me.arahoster.com/reseller-suite#editions)

WHMCS is a trademark of WHMCS Limited. Reseller Suite for WHMCS is an independent product by AraHoster and is not affiliated with or endorsed by WHMCS Limited.

### VPS Reseller Pro for Contabo

A WHMCS server module for selling VPS under your own brand, through your own Contabo account.

**What it does**

- **Automatic pricing** of VPS plans in WHMCS.
- **Client control panel** with live usage: power, password, SSH keys, reinstall, snapshots, rDNS, hostname and rescue mode. Automatic snapshots are available.
- **Renewal Guard.** Paying clients are never cancelled or stopped. An unpaid server is first stopped with its data kept, and starts again when the invoice is paid.
- **Admin addon** for products, pricing, import and updates.

**Who it is for:** resellers who want to sell VPS from WHMCS through their own Contabo account. The VPS are unmanaged.

**Licence:** monthly or yearly for one WHMCS installation on one domain.

**Requirements:** WHMCS 8.0 or newer, PHP 8.1, ionCube.

**Links:** [Product page](https://arahoster.com/marketplace/cloud-vps-for-contabo) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/9162-vps-reseller-pro-for-contabo) · [Installation guide](https://me.arahoster.com/knowledgebase/5051/VPS-Reseller-Pro-for-Contabo--Installation-Setup-and-How-It-Works.html) · [Changelog](https://me.arahoster.com/knowledgebase/5052/VPS-Reseller-Pro-for-Contabo--Changelog-Release-Notes.html)

## WHMCS theme

### AraTheme for WHMCS

A client area theme for WHMCS 9, with a matching order form and an admin addon. It works in every WHMCS language, right-to-left (Arabic and others) and left-to-right.

**What is included**

- Client area theme and order form.
- Page builder, so you can design pages without code.
- SEO suite: canonical links, hreflang, robots and sitemap.
- Cookie consent (GDPR, Google Consent Mode v2) and cookieless statistics.
- Branded emails and PDF invoice.
- Secure details vault, help assistant and an installable app (PWA).

**Who it is for:** hosts on WHMCS 9 who want a modern client area and store in any language, including Arabic.

**Licence:** monthly or yearly per WHMCS installation, with every feature included.

**Requirements:** WHMCS 9.0+, PHP 8.1+, ionCube.

**Links:** [Product page](https://arahoster.com/marketplace/aratheme) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/9178-aratheme-for-whmcs) · [Overview](https://me.arahoster.com/knowledgebase/4982/AraTheme-for-WHMCS) · [Installation guide](https://me.arahoster.com/knowledgebase/5062/AraTheme--Installation-Guide-Step-by-Step.html)

## HTML website templates

### AraHost: hosting company website template

A public sales website for a hosting company that sells through WHMCS.

**What is included**

- 72 pages in English and 72 in Arabic, with right-to-left layouts done properly.
- Connected to WHMCS: live domain search and price sync from your WHMCS.
- 46 ready-made blocks, mega menus and a language and country menu.
- Live speed test, free domain tools and GDPR cookie consent.
- No-code setup.

**Who it is for:** new and growing hosting brands that sell through WHMCS and need a public sales website.

**Licence:** one payment for one website, free updates, no renewal.

**Requirements:** any HTML hosting. PHP and the WHMCS API are needed for the live domain check and price sync.

**Links:** [Product page](https://arahoster.com/marketplace/arahost) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/9284-arahost-hosting-company-website-template)

### AraSites: HTML website templates

A collection of finished static websites for businesses, freelancers and agencies that do not want WordPress.

**What is included**

- 57 complete demos for different kinds of businesses, and 55 inner pages.
- 8 headers and 6 footers.
- Dark mode and Arabic right-to-left layouts.
- 5 email templates.
- SEO built in and private by default.
- SCSS source files and documentation.

**Licence:** one payment for one website, free updates, no renewal.

**Requirements:** any hosting that serves static files.

**Links:** [Product page](https://arahoster.com/marketplace/arasites)

## Which product do I need?

| You want to | Product | Type |
| --- | --- | --- |
| Answer tickets faster and replace several addons | Ultimate Suite for WHMCS | WHMCS addon module |
| Stop fraud orders before provisioning | eKYC Guard for WHMCS | WHMCS addon module |
| Sell through resellers with prepaid balances | Reseller Suite for WHMCS | WHMCS addon module |
| Sell VPS under your brand | VPS Reseller Pro for Contabo | WHMCS server module + admin addon |
| A modern client area and order form on WHMCS 9 | AraTheme for WHMCS | WHMCS theme + order form + addon |
| A public website for your hosting brand | AraHost | HTML template |
| A static website for any other business | AraSites | HTML templates |

## Buying, licences and support

- All products are bought and licensed from one client area: https://me.arahoster.com
- Support is by ticket, in Arabic and English: https://me.arahoster.com/submitticket.php
- Product guides and changelogs are in the knowledgebase: https://me.arahoster.com/knowledgebase/4980/Arahoster-Marketplace

## Guides

- [Best WHMCS modules for hosting companies](https://arahoster.com/blog/best-whmcs-modules-for-hosting-companies)
- [How to choose a WHMCS theme](https://arahoster.com/blog/how-to-choose-a-whmcs-theme)

WHMCS is a trademark of WHMCS Limited. AraHoster's products are independent and are not affiliated with or endorsed by WHMCS Limited.
