---
title: "Turning threat intelligence into action: Strengthening defenses against emerging AI-powered attacks"
description: "Microsoft highlights active threats from Storm-3429 using compromised Ivanti ITSM credentials and provides response guidance for a critical Node.js vulnerability (CVE-2026-143945). The post details how to use Microsoft Perception and Microsoft Defender playbooks to hunt for, investigate, and remedia"
date: 2026-12-30
category: "Action required"
source: "https://www.microsoft.com/en-us/security/blog/2026/12/30/turning-threat-intelligence-into-action-strengthening-defenses-against-emerging-ai-powered-attacks/"
---

# Turning threat intelligence into action: Strengthening defenses against emerging AI-powered attacks

*Published 30 December 2026*

## Summary

Microsoft highlights active threats from Storm-3429 using compromised Ivanti ITSM credentials and provides response guidance for a critical Node.js vulnerability \(CVE-2026-143945\). The post details how to use Microsoft Perception and Microsoft Defender playbooks to hunt for, investigate, and remediate these emerging AI-powered attacks.

## Key points

- Storm-3429 is using compromised Ivanti ITSM credentials to access Microsoft Entra ID tenants and perform reconnaissance.
- Node.js disclosed CVE-2026-143945 affecting JSON parsing in version 26, requiring an immediate upgrade to 26.15.1 or later.
- Microsoft Perception and Defender offer automated playbooks to detect, triage, and remediate service principal compromises.
- Security teams must check for unauthorized client secrets, certificates, and persistence mechanisms added by attackers.


!!! warning "Action required"
    Security administrators must upgrade Node.js to 26.15.1+, audit Entra ID tenants for Storm-3429 indicators of compromise, and review application credentials.

[Read the full article on the Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/30/turning-threat-intelligence-into-action-strengthening-defenses-against-emerging-ai-powered-attacks/)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
