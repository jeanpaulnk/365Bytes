---
title: "ClickFix campaign targets crypto users with AI coding agent"
description: "Microsoft has identified a ClickFix threat campaign using fake CAPTCHAs to trick cryptocurrency users into executing PowerShell commands. The attack installs a malicious browser extension for data theft alongside an AI task runner that abuses legitimate coding agents to execute unauthorized local op"
date: 2026-12-08
category: "Action required"
source: "https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/"
---

# ClickFix campaign targets crypto users with AI coding agent

*Published 8 December 2026*

## Summary

Microsoft has identified a ClickFix threat campaign using fake CAPTCHAs to trick cryptocurrency users into executing PowerShell commands. The attack installs a malicious browser extension for data theft alongside an AI task runner that abuses legitimate coding agents to execute unauthorized local operations.

## Key points

- Fake CAPTCHA lures prompt users to execute malicious PowerShell commands via the Windows Run dialog.
- Deploys a browser extension disguised as a PDF Viewer to steal cookies, history, and inject JavaScript.
- Configures an AI coding agent \(OpenCode\) with automated tasks to gather and exfiltrate system data.
- Establishes persistence using an hourly scheduled task that refreshes components and maintains C2 connectivity.


!!! warning "Action required"
    Administrators should review endpoint security, monitor for unauthorized AI agent tools, enforce browser extension policies, and train users to recognize fake CAPTCHA execution vectors.

[Read the full article on the Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
