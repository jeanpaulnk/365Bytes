---
title: "MDASH helps teams strengthen cryptography in source code"
description: "Microsoft has enhanced its MDASH code scanner to help engineering teams identify cryptographic usages in source code that do not align with the NSA&#39;s CNSA 2.0 suite and CNSA 1.0 interim baseline. The tool flags weak algorithms, insufficient key lengths, and non-compliant key establishments, digi"
date: 2026-12-18
category: "New feature"
source: "https://www.microsoft.com/en-us/security/blog/2026/12/18/mdash-helps-teams-strengthen-cryptography-in-source-code/"
---

# MDASH helps teams strengthen cryptography in source code

*Published 18 December 2026*

## Summary

Microsoft has enhanced its MDASH code scanner to help engineering teams identify cryptographic usages in source code that do not align with the NSA's CNSA 2.0 suite and CNSA 1.0 interim baseline. The tool flags weak algorithms, insufficient key lengths, and non-compliant key establishments, digital signatures, symmetric encryption, and hashing to aid in post-quantum migration planning. This new detection runs by default for MDASH users, helping organizations inventory and prioritize cryptographic updates.

## Key points

- MDASH now automatically scans source code for cryptographic usages outside CNSA 2.0 and CNSA 1.0 guidelines.
- The tool covers key establishment, digital signatures, symmetric encryption, and cryptographic hashing.
- Findings provide code-level context, separating standalone classical algorithms from compliant hybrid setups.
- Results are available as machine-readable SARIF files and human-readable results with remediation guidance.


!!! warning "Action required"
    Security and development teams utilizing MDASH should review the new cryptographic inventory findings to plan post-quantum migration strategies.

[Read the full article on the Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/18/mdash-helps-teams-strengthen-cryptography-in-source-code/)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
