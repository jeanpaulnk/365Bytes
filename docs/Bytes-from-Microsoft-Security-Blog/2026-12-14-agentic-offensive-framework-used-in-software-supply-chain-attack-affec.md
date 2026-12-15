---
title: "Agentic offensive framework used in software supply chain attack affecting hundreds"
description: "Microsoft Threat Intelligence investigated a software supply chain attack where a compromised update channel for industrial engine software delivered credential-stealing malware. Threat actors leveraged an agentic offensive framework to rapidly iterate and push malicious scripts, impacting over a th"
date: 2026-12-14
category: "Action required"
source: "https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/"
---

# Agentic offensive framework used in software supply chain attack affecting hundreds

*Published 14 December 2026*

## Summary

Microsoft Threat Intelligence investigated a software supply chain attack where a compromised update channel for industrial engine software delivered credential-stealing malware. Threat actors leveraged an agentic offensive framework to rapidly iterate and push malicious scripts, impacting over a thousand devices across hundreds of enterprises. Organizations must identify affected endpoints, block the malicious updater, and rotate potentially exposed credentials.

## Key points

- Attackers compromised the update channel for DEUTZ SerDia engine-diagnostic software to distribute malware.
- An agentic offensive framework \(potentially ARTEX-derived\) was used to rapidly generate and re-deliver revised collection scripts.
- The malware harvested browser credentials, cloud tokens, SSH keys, VPN configurations, and other sensitive application data.
- Persistence was established via the Startup folder and scheduled scripts to execute malicious payloads upon user sign-in.


!!! warning "Action required"
    Administrators managing endpoints running the DEUTZ SerDia software must isolate affected devices, block the updater, remove persistence mechanisms, and rotate all exposed credentials.

[Read the full article on the Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
