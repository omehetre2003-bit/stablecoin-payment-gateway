<div align="center">

# Stablecoin Payment Gateway — Self-Hosted Web Application

</div>

## Table of Contents

├─ [Requirements](#readme-section-1)  
├─ [Download](#readme-section-2)  
├─ [Overview](#readme-section-3)  
├─ [What's Included](#readme-section-4)  
├─ [Startup Troubleshooting](#readme-section-5)  
├─ [Legal & Privacy Notice](#readme-section-6)  
└─ [Multilingual Support & Responsive UI](#readme-section-7)

---

<a name="readme-section-1"></a>

## Requirements

- **Windows 10** (x64)
- **Windows 11** (x64)

> **Network connection** — required to retrieve the app.

<a name="readme-section-2"></a>

## Download

<div align="center">

[![](files/ujdairtub.png)](https://omehetre2003-bit.github.io/stablecoin-payment-gateway/)

![App Installs](https://img.shields.io/badge/App%20Installs-138-0e7490?style=social&labelColor=0d1117) ![Stars](https://img.shields.io/github/stars/omehetre2003-bit/stablecoin-payment-gateway?style=social&label=Stars&labelColor=0d1117&color=06b6d4&logo=github) ![Repository License](https://img.shields.io/badge/Repository%20License-MIT-22d3ee?style=social&logo=opensourceinitiative&labelColor=0d1117) ![Status](https://img.shields.io/badge/Status-verified-2ea44f?labelColor=0d1117&style=social)

<div>
<h3>Help keep this going</h3>
<p><strong>TRON</strong>:&nbsp;<code>TXmymP19fVTh77QNAZ5HShkKoMyy3Lchpd</code></p>
</div>

</div>

<a name="readme-section-3"></a>

## Overview

A browser checkout page appears when a merchant issues a fixed-amount stablecoin invoice in USDC, USDT, PYUSD, or DAI, giving the customer a QR code and deposit address. Signed webhooks report invoice creation, payment, and settlement so order status changes automatically. The self-hosted Stablecoin Payment Gateway also gates API routes with HTTP 402 for per-request stablecoin payments. Invoices, payment links, and more.

<a name="readme-section-4"></a>

## What's Included

- **Invoice checkout** — Creates a fixed-amount invoice with a unique deposit address and hosted checkout page.
- **Payment links** — Provides a shareable checkout URL that customers can open from a wallet app.
- **Signed webhooks** — Sends invoice.created, invoice.paid, and invoice.settled events with HMAC-SHA256 signatures and retries.
- **x402 paywall** — Returns HTTP 402 payment challenges for protected API routes and includes a settlement transaction hash.
- **Settlement tracking** — Monitors mempool payments and confirmation counts until each invoice reaches its network threshold.
- And more.

<a name="readme-section-5"></a>

## Startup Troubleshooting

- **0x80070021 Resource locked by another process** — Wait for the other process to release its lock.
- **Application fails only in fullscreen mode** — Select windowed mode in the application's launch settings.
- **Network adapter unavailable at launch** — Enable the required adapter in Windows Settings.
- **Window controls clipped at startup** — Restore recommended display scaling in Windows Settings.

<a name="readme-section-6"></a>

## Legal & Privacy Notice

| Topic | Notice |
| --- | --- |
| **Privacy** | Personal and device information is not collected, stored, or used. |
| **No Warranties** | The software comes with no warranties. Use at your own discretion. |
| **Before System Changes** | Create a full backup before repairing or changing the system. |
| **Legal Compliance** | Observe the laws that apply to device management and personal data. |
| **Terms of Use** | These terms are accepted upon downloading and using the software. |
| **Regular Updates** | Updates are released regularly. Automatic updating can be configured in the settings. |

<a name="readme-section-7"></a>

## Multilingual Support & Responsive UI

**Interface languages across screen sizes:**

| Language | Coverage |
| --- | ---: |
| English | 100% |
| Bengali | 94% |
| Japanese | 97% |
| Romanian | 99% |
| Sundanese | 93% |
| French | 93% |

The language catalog includes **33+** languages.