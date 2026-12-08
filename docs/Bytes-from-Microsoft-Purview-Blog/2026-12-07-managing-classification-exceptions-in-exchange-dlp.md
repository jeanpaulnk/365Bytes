---
title: "Managing Classification Exceptions in Exchange DLP"
description: "Microsoft has published guidance on managing Exchange Data Loss Prevention (DLP) classification exceptions, which occur when content cannot be fully read or scanned due to encryption, corruption, size limits, or service timeouts. The article covers how to enable enhanced classification-failure detec"
date: 2026-12-07
category: "Action required"
source: "https://techcommunity.microsoft.com/t5/microsoft-purview-blog/managing-classification-exceptions-in-exchange-dlp/ba-p/4571550"
---

# Managing Classification Exceptions in Exchange DLP

*Published 7 December 2026*

## Summary

Microsoft has published guidance on managing Exchange Data Loss Prevention \(DLP\) classification exceptions, which occur when content cannot be fully read or scanned due to encryption, corruption, size limits, or service timeouts. The article covers how to enable enhanced classification-failure detection in the Purview portal and provides scenario-based recommendations for handling unreadable files securely without disrupting mail flow.

## Key points

- Classification exceptions happen when Exchange DLP cannot fully inspect content due to encryption, password protection, corruption, or size limits.
- Administrators can enable enhanced classification-failure detection in the Microsoft Purview portal to catch timeouts, throttling, and service errors.
- The guide recommends using specific conditions like DocumentIsPasswordProtected and ProcessingLimitExceeded to build targeted DLP rules.
- A proper rule architecture requires placing content-detection rules with higher priority than scan-failure rules to ensure sensitive data is properly evaluated.
- Best practices include blocking un scannable content sent to external recipients while allowing narrow, monitored exceptions for internal workflows.


!!! warning "Action required"
    Exchange and Microsoft Purview administrators should review their DLP policies, enable enhanced classification-failure detection, and update their rule architectures to handle un scannable content.

[Read the full article on the Microsoft Purview Blog](https://techcommunity.microsoft.com/t5/microsoft-purview-blog/managing-classification-exceptions-in-exchange-dlp/ba-p/4571550)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
