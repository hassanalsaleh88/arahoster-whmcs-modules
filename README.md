# AraHoster WHMCS modules, theme and HTML templates

We run a hosting company on WHMCS and use our own modules on it. The same modules, plus a WHMCS 9 theme and two HTML template products, are sold to other hosting companies.

This repository is the public index. It holds no product code, only what each product does, what it needs and where to read more.

**Quick answer:** AraHoster sells four WHMCS modules (Ultimate Suite, eKYC Guard, Reseller Suite, VPS Reseller Pro for Contabo), one WHMCS 9 theme (AraTheme) and two HTML template products (AraHost and AraSites). Licences and support come from one client area at [me.arahoster.com](https://me.arahoster.com). The full comparison is at [arahoster.com/marketplace](https://arahoster.com/marketplace).

Prices change, so you won't find them here. Each product page shows the current price.

## Which product do I need?

| You want to | Product | WHMCS module type |
| --- | --- | --- |
| Answer tickets faster and drop several addons | [Ultimate Suite for WHMCS](#ultimate-suite-for-whmcs) | Addon module |
| Stop fraud orders before anything is provisioned | [eKYC Guard for WHMCS](#ekyc-guard-for-whmcs) | Addon module |
| Sell through resellers who pay up front | [Reseller Suite for WHMCS](#reseller-suite-for-whmcs) | Addon module |
| Sell VPS under your own brand | [VPS Reseller Pro for Contabo](#vps-reseller-pro-for-contabo) | Server module + admin addon |
| A modern client area and order form on WHMCS 9 | [AraTheme for WHMCS](#aratheme-for-whmcs) | Theme + order form + addon |
| A public website for your hosting brand | [AraHost](#arahost-hosting-company-website-template) | HTML template |
| A static website for any other business | [AraSites](#arasites-html-website-templates) | HTML templates |

## WHMCS modules

### Ultimate Suite for WHMCS

One addon in place of a stack of small ones. And it has a free plan, so you can run it on a live install before paying anything.

At its centre is the ticket queue: Ultimate Suite answers support tickets with AI, in your own tone. Around that:

- **Billing.** Invoices get paid faster. You can send one invoice per month and add payment gateway fees.
- **Profit view.** See what each client and each service really earns you.
- **Ask your business.** Type a question about your WHMCS data in plain language and get the answer.
- **Security.** Fraud protection, two-factor login and CAPTCHA.
- **Credit and abuse.** Smart Credit Manager for client credit, Smart Abuse Center for abuse reports.
- **Database care.** Clean old logs and tables left behind by removed addons, bulk delete clients, and undo a settings change you regret.
- **Notifications.** WhatsApp notifications, plus alerts when a service gets close to its disk or bandwidth limit.

**Licence:** free forever, or Pro or Enterprise, monthly or yearly, per WHMCS installation.
**Needs:** WHMCS 8.9+, PHP 8.1+, ionCube Loader v14+.
**Read more:** [product page](https://arahoster.com/marketplace/ultimate-suite-for-whmcs) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/8717-ultimate-suite-for-whmcs) · [installation guide](https://me.arahoster.com/knowledgebase/5046/Arahoster-Ultimate-Suite-for-WHMCS--Installation-Setup-and-How-It-Works.html) · [feature guide](https://me.arahoster.com/knowledgebase/5049/Arahoster-Ultimate-Suite-for-WHMCS--Feature-Guide-How-Every-Tool-Works.html) · [changelog](https://me.arahoster.com/knowledgebase/5050)

### eKYC Guard for WHMCS

A stolen card buys a VPS, the server sends spam, and weeks later the chargeback lands. eKYC Guard stops that order at the door: the customer proves who they are before WHMCS creates the service or registers the domain.

How an order moves through it:

1. The order comes in and waits.
2. The customer verifies with the identity provider you picked.
3. eKYC Guard reads the result.
4. The order is released, or it goes to your team for a manual look.

Supported providers: Didit, Stripe Identity, Sumsub, Onfido, Persona, Shufti Pro, DigiLocker (India) and ProofAge. It can ask a customer to verify again when their identity details change, and you can export the records when you need them for compliance.

One design choice worth knowing: if your licence expires, enforcement switches off and orders provision as normal. Sales don't stop because of us.

**Licence:** monthly or yearly per WHMCS installation. The identity provider bills its own fees.
**Needs:** WHMCS 8.9 to 9.0.x, PHP 8.1+.
**Read more:** [product page](https://arahoster.com/marketplace/ekyc-guard) · [KYC guide for hosting companies](https://arahoster.com/blog/kyc-identity-verification-for-hosting-companies) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/8774-ekyc-guard-identity-verification-fraud-prevention-for-whmcs) · [installation guide](https://me.arahoster.com/knowledgebase/5047/eKYC-Guard-for-WHMCS--Installation-Setup-and-How-It-Works.html)

### Reseller Suite for WHMCS

A reseller program inside your own WHMCS. Your resellers sell your domains, hosting and services, either through a signed API from their own systems or through a white-label store on their own domain. We use it for our own resellers.

The rule we built everything around: nothing is activated or renewed before it's paid. Every reseller order comes out of a prepaid balance first. No credit, no "pay later", no negative balance.

What you get:

- **Prepaid balance and payouts,** with a statement of every change.
- **Groups and levels,** each with its own prices.
- **Domain reselling and product reselling.**
- **Signed API and webhooks.** Requests are HMAC-signed.
- **White-label stores** on the reseller's own domain.
- **Applications and a partner network,** so new resellers apply instead of being added by hand.
- **Four languages** in the reseller area.

**Licence:** monthly or yearly, in three editions. Updates and support are included.
**Needs:** WHMCS 8.13+, PHP 8.2 to 8.3, ionCube Loader 14+.
**Read more:** [product page](https://arahoster.com/marketplace/reseller-suite) · [editions](https://me.arahoster.com/reseller-suite#editions)

WHMCS is a trademark of WHMCS Limited. Reseller Suite for WHMCS is an independent product by AraHoster and is not affiliated with or endorsed by WHMCS Limited.

### VPS Reseller Pro for Contabo

Sell VPS from WHMCS under your own brand, using your own Contabo account.

Pricing is calculated automatically. Your client gets a control panel with live usage, power controls, password and SSH keys, reinstall, snapshots (automatic ones too), rDNS, hostname and rescue mode. You get an admin addon for products, pricing, import and updates.

Then there's Renewal Guard, which we care about more than any other feature in this module. A paying client's server is never cancelled or stopped. When an invoice goes unpaid, the server is stopped first with its data kept, and it starts again as soon as the invoice is paid.

The VPS are unmanaged.

**Licence:** monthly or yearly, for one WHMCS installation on one domain.
**Needs:** WHMCS 8.0 or newer, PHP 8.1, ionCube.
**Read more:** [product page](https://arahoster.com/marketplace/cloud-vps-for-contabo) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/9162-vps-reseller-pro-for-contabo) · [installation guide](https://me.arahoster.com/knowledgebase/5051/VPS-Reseller-Pro-for-Contabo--Installation-Setup-and-How-It-Works.html) · [changelog](https://me.arahoster.com/knowledgebase/5052/VPS-Reseller-Pro-for-Contabo--Changelog-Release-Notes.html)

## WHMCS theme

### AraTheme for WHMCS

A client area theme for WHMCS 9, with a matching order form and an admin addon. It works in every WHMCS language. Right-to-left languages like Arabic get fully mirrored layouts, menus and order form included.

What's in the box:

- The client area theme and the order form.
- A page builder, so you design pages without touching code.
- An SEO suite for canonical links, hreflang, robots and the sitemap.
- Cookie consent (GDPR, Google Consent Mode v2) and cookieless statistics.
- Branded emails and PDF invoice.
- A secure details vault, a help assistant and an installable app (PWA).

**Licence:** monthly or yearly per WHMCS installation, every feature included.
**Needs:** WHMCS 9.0+, PHP 8.1+, ionCube.
**Read more:** [product page](https://arahoster.com/marketplace/aratheme) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/9178-aratheme-for-whmcs) · [overview](https://me.arahoster.com/knowledgebase/4982/AraTheme-for-WHMCS) · [installation guide](https://me.arahoster.com/knowledgebase/5062/AraTheme--Installation-Guide-Step-by-Step.html)

## HTML website templates

### AraHost: hosting company website template

The public sales site for a hosting brand that sells through WHMCS. 72 pages in English and the same 72 in Arabic.

It talks to your WHMCS: domain search checks availability live and prices sync from WHMCS, so the site shows the prices your WHMCS charges. Around that you get 46 ready-made blocks, mega menus, a language and country menu, a live speed test, free domain tools and GDPR cookie consent. Setup needs no code.

**Licence:** one payment for one website. Free updates, no renewal.
**Needs:** any HTML hosting. The live domain check and price sync also need PHP and the WHMCS API.
**Read more:** [product page](https://arahoster.com/marketplace/arahost) · [WHMCS Marketplace](https://marketplace.whmcs.com/product/9284-arahost-hosting-company-website-template)

### AraSites: HTML website templates

Finished static websites for businesses, freelancers and agencies that don't want WordPress.

57 complete demos, 55 inner pages, 8 headers and 6 footers. Dark mode and Arabic right-to-left layouts come with every demo, and so do 5 email templates. SEO is built in, the templates are private by default, and the SCSS source and documentation are included for anyone who wants to change the design.

**Licence:** one payment for one website. Free updates, no renewal.
**Needs:** any hosting that serves static files.
**Read more:** [product page](https://arahoster.com/marketplace/arasites)

## Buying, licences and support

Everything is bought and licensed from one client area: [me.arahoster.com](https://me.arahoster.com). Support is by [ticket](https://me.arahoster.com/submitticket.php), in Arabic and English. Guides and changelogs live in the [knowledgebase](https://me.arahoster.com/knowledgebase/4980/Arahoster-Marketplace), and our developer profile is on the [WHMCS Marketplace](https://marketplace.whmcs.com/group/Arahoster).

Choosing between modules for the first time? We wrote three longer guides:

- [Best WHMCS modules for hosting companies](https://arahoster.com/blog/best-whmcs-modules-for-hosting-companies)
- [How to choose a WHMCS theme](https://arahoster.com/blog/how-to-choose-a-whmcs-theme)
- [KYC for hosting companies: verify customers before you provision](https://arahoster.com/blog/kyc-identity-verification-for-hosting-companies)

WHMCS is a trademark of WHMCS Limited. AraHoster's products are independent and are not affiliated with or endorsed by WHMCS Limited.
