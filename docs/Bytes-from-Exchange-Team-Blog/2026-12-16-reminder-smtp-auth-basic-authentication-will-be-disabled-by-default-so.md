---
title: "Reminder: SMTP AUTH Basic Authentication Will Be Disabled by Default Soon"
description: "Microsoft is reminding administrators that Basic authentication for SMTP AUTH in Exchange Online will be disabled by default starting in late January 2027. Organizations should use the EAC reporting tools to identify legacy connections and transition to Modern Authentication. A self-service diagnost"
date: 2026-12-16
category: "Retirement"
source: "https://techcommunity.microsoft.com/t5/exchange-team-blog/reminder-smtp-auth-basic-authentication-will-be-disabled-by/ba-p/4583078"
---

# Reminder: SMTP AUTH Basic Authentication Will Be Disabled by Default Soon

*Published 16 December 2026*

## Summary

Microsoft is reminding administrators that Basic authentication for SMTP AUTH in Exchange Online will be disabled by default starting in late January 2027. Organizations should use the EAC reporting tools to identify legacy connections and transition to Modern Authentication. A self-service diagnostic is available to request temporary exemptions for up to 50 mailboxes until March 31, 2027.

## Key points

- SMTP AUTH Basic Authentication disabling begins rolling out in late January 2027.
- Administrators can identify affected accounts using the SMTP AUTH Clients Submission report in the EAC.
- Applications and devices should be migrated to OAuth / Modern Authentication.
- A self-service diagnostic is available to request exemptions for up to 50 mailboxes until March 31, 2027.
- Standard settings like SmtpClientAuthenticationDisabled will not grant exemptions for this specific rollout.


!!! warning "Action required"
    Exchange and Global Administrators must audit SMTP AUTH usage, migrate apps to Modern Auth, or request temporary self-service exemptions before January 2027.

[Read the full article on the Exchange Team Blog](https://techcommunity.microsoft.com/t5/exchange-team-blog/reminder-smtp-auth-basic-authentication-will-be-disabled-by/ba-p/4583078)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
