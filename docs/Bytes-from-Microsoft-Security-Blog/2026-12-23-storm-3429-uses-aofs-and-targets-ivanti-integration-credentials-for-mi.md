---
title: "Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access"
description: "Microsoft is tracking an active campaign by threat actor Storm-3429 targeting compromised credentials shared with Ivanti IT Service Management (ITSM) cloud environments. Attackers are using these credentials to authenticate to Microsoft Entra ID without user interaction, perform reconnaissance via M"
date: 2026-12-23
category: "Action required"
source: "https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/"
---

# Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access

*Published 23 December 2026*

## Summary

Microsoft is tracking an active campaign by threat actor Storm-3429 targeting compromised credentials shared with Ivanti IT Service Management \(ITSM\) cloud environments. Attackers are using these credentials to authenticate to Microsoft Entra ID without user interaction, perform reconnaissance via Microsoft Graph, search mailboxes for sensitive data, and add unauthorized client secrets or certificates for persistence. Organizations must investigate their tenants, review Ivanti application permissions, rotate compromised secrets, and remove unauthorized access.

## Key points

- Threat actor Storm-3429 is leveraging leaked credentials from Ivanti ITSM integrations to access Microsoft Entra ID tenants.
- Attackers use automated scripts and app-only tokens to execute Microsoft Graph reconnaissance and map users, devices, and roles.
- The actor searches corporate mailboxes for sensitive terms like passwords, API keys, and VPN secrets.
- Unauthorized application credentials \(secrets and certificates\) are being added to maintain persistence within compromised tenants.
- Administrators must audit Ivanti-linked application registrations, rotate credentials, and inspect audit logs for suspicious activity.


!!! warning "Action required"
    Microsoft 365 and Exchange administrators must audit all Ivanti-linked application registrations in their Microsoft Entra ID tenants, check for unauthorized credentials or application permissions, rotate exposed client secrets, and investigate potential mailbox and resource access.

[Read the full article on the Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
