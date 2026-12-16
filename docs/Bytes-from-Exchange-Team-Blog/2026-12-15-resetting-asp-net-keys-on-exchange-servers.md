---
title: "Resetting ASP.NET keys on Exchange servers"
description: "Microsoft has released the Reset-ExchangeAspNetKeys.ps1 script to help administrators securely rotate ASP.NET keys on Exchange Server Subscription Edition. The script automates key rotation, temporary service stops, and validation checks to aid recovery following a security exposure. Administrators "
date: 2026-12-15
category: "Action required"
source: "https://techcommunity.microsoft.com/t5/exchange-team-blog/resetting-asp-net-keys-on-exchange-servers/ba-p/4581608"
---

# Resetting ASP.NET keys on Exchange servers

*Published 15 December 2026*

## Summary

Microsoft has released the Reset-ExchangeAspNetKeys.ps1 script to help administrators securely rotate ASP.NET keys on Exchange Server Subscription Edition. The script automates key rotation, temporary service stops, and validation checks to aid recovery following a security exposure. Administrators should review the tool and plan for maintenance windows to apply it across Exchange Mailbox servers.

## Key points

- Introduces the Reset-ExchangeAspNetKeys.ps1 script for Exchange Server Subscription Edition.
- Automates rotating machine-wide ASP.NET and Data Protection keys while managing IIS and Exchange services.
- Requires a maintenance window as IIS is temporarily stopped during execution.
- Supported officially on Exchange Server Subscription Edition RTM and CU1.
- Administrators must ensure underlying security vulnerabilities are patched prior to rotating keys.


!!! warning "Action required"
    Exchange administrators running Exchange Server Subscription Edition should evaluate and utilize the script when recovering from potential security exposures.

[Read the full article on the Exchange Team Blog](https://techcommunity.microsoft.com/t5/exchange-team-blog/resetting-asp-net-keys-on-exchange-servers/ba-p/4581608)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
