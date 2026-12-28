<div align="center">

# KODEX Advanced Billing & Creator

**One Billing System. Every Business. Endless Possibilities.**

[![Buy on Tebex](https://img.shields.io/badge/BUY_NOW-TEBEX-2857C8?style=for-the-badge)](https://kodex-scripts.tebex.store/package/7878973)
[![View product gallery](https://img.shields.io/badge/VIEW-GALLERY-191A1B?style=for-the-badge)](#product-gallery)
[![Discord Support](https://img.shields.io/badge/DISCORD-SUPPORT-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/kGCtQWa5EM)

![Frameworks](https://img.shields.io/badge/FRAMEWORK-ESX%20%E2%80%A2%20QBCore%20%E2%80%A2%20Qbox%20%E2%80%A2%20Standalone-191A1B?style=flat-square)
![FiveM](https://img.shields.io/badge/FiveM-READY-2857C8?style=flat-square)
![Release](https://img.shields.io/badge/RELEASE-PREMIUM-2857C8?style=flat-square)

[![KODEX Advanced Billing & Creator official product preview](https://dunb17ur4ymx4.cloudfront.net/packages/images/29f2814d115a1317eadc60183b9a937048bc7399.jpg)](https://kodex-scripts.tebex.store/package/7878973)

[Features](#key-features) • [Gallery](#product-gallery) • [Requirements](#requirements) • [Installation](#installation) • [Support](#purchase--support)

</div>

---

## Overview

A complete invoicing and business finance platform for FiveM roleplay servers. Manage citizen bills, businesses, shared funds, POS terminals, government tax policies and in-game billing configuration in the KODEX premium interface.

| **Personal billing** | **Business finance** | **Interactive POS** | **In-game creator** |
| :---: | :---: | :---: | :---: |
| Invoices & receipts | Society vaults & employee access | In-game payments & signatures | Configure business rules live |

## Key features

| Module | Included capabilities |
| :--- | :--- |
| **Personal & business invoices** | Player-to-player, player-to-business and business-to-business invoices; outstanding bills, reference-code payment, receipts and history. |
| **Invoice templates & catalogs** | Reusable templates, itemized products and services, fixed and custom prices. |
| **Interactive POS** | Customer review, handwritten digital signatures, bank and cash payments, nearby customer selection, placeable 3D terminals and counters. |
| **Quick billing** | F6 and `/quickbill` popup, job-based presets, multiple fine and service selections. |
| **Business management** | Society deposits and withdrawals, employee permissions, billing limits and commissions, debt history, invoice approvals, disputes and refunds. |
| **Tax & financial engine** | VAT, service charges, discounts, late fees, daily interest, split payments, installments, recurring subscriptions and auto-debit. |
| **No-code creator** | Framework job importing, billing profiles, templates, catalogs, taxes, live 3D terminal placement, JSON backup, revisions and rollback. |
| **Administration** | Government collections, city treasury, transaction audits, diagnostics, interrupted transaction recovery and reconciliation tools. |
| **Security architecture** | Server-authoritative operations, validation, integer-based calculations, transaction concurrency protection and role-based permissions. |

### Developer integrations

Editable bridges for external banking providers, notifications, phone scripts, police MDTs, mechanic shops, dealerships and custom business resources.

| Export | Purpose |
| :--- | :--- |
| `RegisterBankingProvider` | Register a banking provider. |
| `CreateInvoice` | Create invoices through an external resource. |
| `PayInvoice` | Trigger invoice payment through the integration. |

Consult the purchased version's developer documentation for exact signatures, events and permission checks.

### Commands

| Command | Action |
| :--- | :--- |
| `/billing` | Open billing dashboard |
| `/quickbill` / F6 | Quick billing |
| `/posterminal` | POS terminal |
| `/billingcreator` | In-game creator |
| `/billingadmin` | Administration and treasury |

## Product gallery

<p align="center">
  <img width="100%" src="https://dunb17ur4ymx4.cloudfront.net/packages/images/e36870c24931d2cc21bea2615eebbdb05269974d.jpg" alt="KODEX Billing official preview 1" />
  <img width="49%" src="https://dunb17ur4ymx4.cloudfront.net/packages/images/756b2a40ba6a2984d8a2a5fd8975593ab00c9aa2.jpg" alt="KODEX Billing official preview 2" />
  <img width="49%" src="https://dunb17ur4ymx4.cloudfront.net/packages/images/c89c9c26cb56267fe42b7daaf396416317ff476a.jpg" alt="KODEX Billing official preview 3" />
  <img width="49%" src="https://dunb17ur4ymx4.cloudfront.net/packages/images/95925a20e4d364361132f1197ea1123ae56d59a4.jpg" alt="KODEX Billing official preview 4" />
  <img width="49%" src="https://dunb17ur4ymx4.cloudfront.net/packages/images/01e5e4e5f0effeb4d07091625ddc38991832ab6a.jpg" alt="KODEX Billing official preview 5" />
</p>

[View full product gallery on Tebex](https://kodex-scripts.tebex.store/package/7878973)


## Requirements

- **FXServer artifact 7290+**, OneSync enabled.
- `oxmysql` and `ox_lib`.
- ESX Legacy, QBCore, Qbox or Standalone. Custom framework support via an editable adapter.

## Installation

1. Claim the resource through Tebex.
2. Extract the delivered **`kodex_billing`** resource to your FiveM resources folder.
3. Follow the supplied database and framework setup guide.
4. Start the dependencies and framework before the billing resource.

```cfg
ensure oxmysql
ensure ox_lib
ensure es_extended
ensure kodex_billing
```

Replace `es_extended` with your installed framework resource, or omit it for Standalone. Apply the configuration and SQL instructions supplied with your release.

### Editable customer files

`config/*.lua`, `locales/*.json`, `bridge/**/*.lua`, `sql/**/*.sql` and `docs/*.md` as described in the Tebex listing.

## Connected economy

Want live shared society vaults and synchronized financial records using KODEX Banking?

- [KODEX Banking repository](https://github.com/kodexscripts/Kodex-Banking) · [Banking on Tebex](https://kodex-scripts.tebex.store/package/7390956)
- [KODEX Banking + Billing bundle repository](https://github.com/kodexscripts/kodex-banking-billing) · [Buy the complete bundle](https://kodex-scripts.tebex.store/package/7884443)

## Purchase & support

| Official links | |
| :--- | :--- |
| **Purchase resource** | [Buy on Tebex](https://kodex-scripts.tebex.store/package/7878973) |
| **Official store** | [KODEX Scripts](https://kodex-scripts.tebex.store/) |
| **Documentation** | [KODEX Docs](https://kodexscripts.gitbook.io/) |
| **Customer support** | [Join Discord](https://discord.gg/kGCtQWa5EM) |

This repository is a public product showcase. The paid resource is delivered separately through the official Tebex store. Use the documentation included with your purchased version and open a private support ticket for installation or purchase issues.

---

<div align="center">

**KODEX SCRIPTS** · Refining the Roleplay Experience

</div>
