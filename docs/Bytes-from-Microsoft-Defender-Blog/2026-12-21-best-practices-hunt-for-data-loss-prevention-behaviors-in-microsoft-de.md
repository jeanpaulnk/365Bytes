---
title: "Best practices: Hunt for data loss prevention behaviors in Microsoft Defender"
description: "Microsoft Defender has introduced a new default behavior where Purview Data Loss Prevention (DLP) signals are treated as behaviors rather than direct security alerts. This change helps reduce alert fatigue by keeping the main incident queue focused on active threats while maintaining full data visib"
date: 2026-12-21
category: "Action required"
source: "https://techcommunity.microsoft.com/t5/microsoft-defender-blog/best-practices-hunt-for-data-loss-prevention-behaviors-in/ba-p/4573838"
---

# Best practices: Hunt for data loss prevention behaviors in Microsoft Defender

*Published 21 December 2026*

## Summary

Microsoft Defender has introduced a new default behavior where Purview Data Loss Prevention \(DLP\) signals are treated as behaviors rather than direct security alerts. This change helps reduce alert fatigue by keeping the main incident queue focused on active threats while maintaining full data visibility in Advanced Hunting. Administrators who rely on DLP alerts in their automated workflows or reporting can disable this built-in alert tuning rule in the Defender portal.

## Key points

- Purview DLP signals now default to behaviors instead of creating automatic alerts in Microsoft Defender.
- DLP data remains fully accessible for investigations via Advanced Hunting tables \(BehaviorInfo and BehaviorEntities\).
- Administrators can write custom detection rules or query DLP behaviors using the Microsoft Graph API.
- The default behavior can be reverted by disabling the built-in rule in the Microsoft Defender Alert tuning settings.


!!! warning "Action required"
    Security administrators should review downstream workflows, automation, and reporting that depend on DLP alerts, and disable the built-in alert tuning rule in the Microsoft Defender portal if traditional incident queue alerts are still required.

[Read the full article on the Microsoft Defender Blog](https://techcommunity.microsoft.com/t5/microsoft-defender-blog/best-practices-hunt-for-data-loss-prevention-behaviors-in/ba-p/4573838)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
