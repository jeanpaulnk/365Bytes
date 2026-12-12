---
title: "ShadowWraith & FrostyMorph: Reverse engineering Secret Blizzard\u2019s .NET arsenal"
description: "Microsoft Threat Intelligence has published an in-depth analysis of .NET malware tooling used by the Russian state-sponsored actor Secret Blizzard. The report covers the ShadowWraith backdoor, the multi-component FrostyStash framework, and the FrostyMorph obfuscator, detailing their C2 protocols, mo"
date: 2026-12-11
category: "Security update"
source: "https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/"
---

# ShadowWraith &amp; FrostyMorph: Reverse engineering Secret Blizzard’s .NET arsenal

*Published 11 December 2026*

## Summary

Microsoft Threat Intelligence has published an in-depth analysis of .NET malware tooling used by the Russian state-sponsored actor Secret Blizzard. The report covers the ShadowWraith backdoor, the multi-component FrostyStash framework, and the FrostyMorph obfuscator, detailing their C2 protocols, modular architectures, and detection guidance.

## Key points

- Analyzes ShadowWraith, a 64-bit .NET multi-stage backdoor utilizing dynamic in-memory compilation and layered C2 communication.
- Examines FrostyStash, a multi-component framework separating functions across bridge, network, and system processes using local SQLite databases.
- Highlights the use of the custom FrostyMorph obfuscator to complicate analysis and evade detection.
- Provides specific indicators of compromise, Microsoft Defender detections, and mitigation guidance for defenders.


!!! warning "Action required"
    Security administrators and defenders should review the provided indicators of compromise, ensure Microsoft Defender is updated, and hunt for the described .NET malware families.

[Read the full article on the Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
