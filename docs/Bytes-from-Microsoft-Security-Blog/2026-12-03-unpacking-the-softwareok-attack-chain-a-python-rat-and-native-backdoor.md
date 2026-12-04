---
title: "Unpacking the SoftwareOK attack chain: A Python RAT and native backdoor"
description: "Threat actors tampered with official installers and updaters for SoftwareOK utilities like Q-Dir and DesktopOK to distribute a Python-based remote access trojan (RAT) and a native backdoor. The malicious installers deploy persistence mechanisms that survive the removal of the original utilities, req"
date: 2026-12-03
category: "Action required"
source: "https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/"
---

# Unpacking the SoftwareOK attack chain: A Python RAT and native backdoor

*Published 3 December 2026*

## Summary

Threat actors tampered with official installers and updaters for SoftwareOK utilities like Q-Dir and DesktopOK to distribute a Python-based remote access trojan \(RAT\) and a native backdoor. The malicious installers deploy persistence mechanisms that survive the removal of the original utilities, requiring thorough cleanup of affected endpoints and replacement of compromised deployment packages.

## Key points

- SoftwareOK download channels for Q-Dir and DesktopOK were compromised to deliver malicious installers.
- The installers deploy a Python RAT named DeviceSync along with persistence via Run values and scheduled tasks.
- A secondary native backdoor was deployed on some devices to execute plugins and maintain separate C2 connections.
- Attackers utilized the access for system discovery, reconnaissance, and searching for AI and machine-learning tools.
- Organizations must isolate affected devices, remove persistence mechanisms, and replace tampered packages in software distribution systems.


!!! warning "Action required"
    Administrators managing software deployment or using SoftwareOK utilities must remove affected packages, isolate compromised devices, and eliminate persistence mechanisms.

[Read the full article on the Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
