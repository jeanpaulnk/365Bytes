---
title: "Released: Exchange Subscription Edition (SE) Cumulative Update 1"
description: "Microsoft has released Cumulative Update 1 (CU1) for Exchange Server Subscription Edition, which includes bug fixes, security updates, and new administrative capabilities. This release introduces important changes, including a new product requirement for Exchange SE keys, updated server prerequisite"
date: 2026-12-10
category: "Release"
source: "https://techcommunity.microsoft.com/t5/exchange-team-blog/released-exchange-subscription-edition-se-cumulative-update-1/ba-p/4581076"
---

# Released: Exchange Subscription Edition \(SE\) Cumulative Update 1

*Published 10 December 2026*

## Summary

Microsoft has released Cumulative Update 1 \(CU1\) for Exchange Server Subscription Edition, which includes bug fixes, security updates, and new administrative capabilities. This release introduces important changes, including a new product requirement for Exchange SE keys, updated server prerequisites, and enabled-by-default support for TLS 1.3 on SMTP and ECC certificates.

## Key points

- A new Exchange SE product key is required for CU1 and later versions if previously using Exchange 2019 keys.
- Prerequisites have been updated to require the Visual C++ v14 redistributable while removing the UCMA 4.0 requirement.
- TLS 1.3 is now supported for the SMTP protocol on Windows Server 2022 and later.
- Elliptic Curve Cryptography \(ECC\) certificates are now enabled by default without needing registry keys.
- Self-signed certificate lifetimes can now be customized using new cmdlet parameters.


!!! warning "Action required"
    Exchange administrators managing on-premises Exchange SE environments must obtain and apply the new product key and install CU1 along with subsequent security updates.

[Read the full article on the Exchange Team Blog](https://techcommunity.microsoft.com/t5/exchange-team-blog/released-exchange-subscription-edition-se-cumulative-update-1/ba-p/4581076)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
