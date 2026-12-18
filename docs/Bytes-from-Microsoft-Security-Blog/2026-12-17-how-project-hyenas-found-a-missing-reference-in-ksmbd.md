---
title: "How Project Hyenas found a missing reference in ksmbd"
description: "Microsoft researchers used the Project Hyenas code scanner to identify a use-after-free vulnerability (CVE-2026-89788) in the Linux kernel&#39;s SMB server, ksmbd, caused by a missing reference when a tree connection is created. A patch has been released for the mainline kernel and stable backports "
date: 2026-12-17
category: "Security update"
source: "https://www.microsoft.com/en-us/security/blog/2026/12/17/hyenas-found-missing-reference-ksmbd/"
---

# How Project Hyenas found a missing reference in ksmbd

*Published 17 December 2026*

## Summary

Microsoft researchers used the Project Hyenas code scanner to identify a use-after-free vulnerability \(CVE-2026-89788\) in the Linux kernel's SMB server, ksmbd, caused by a missing reference when a tree connection is created. A patch has been released for the mainline kernel and stable backports to ensure the creator properly holds a reference until the operation completes.

## Key points

- A use-after-free vulnerability \(CVE-2026-89788\) was discovered in ksmbd, the Linux kernel SMB server.
- The race condition occurred when a tree connection was inserted into a session table and unlocked, allowing a concurrent logoff to free the entry before the creator finished reading it.
- Researchers used Project Hyenas and dynamic testing with KASAN to verify the vulnerability under controlled conditions.
- A mainline patch and stable backports are available, which assign a second reference to the creator as soon as insertion succeeds.


!!! warning "Action required"
    Administrators and developers maintaining Linux systems using ksmbd should apply the official kernel patch or stable backport for CVE-2026-89788.

[Read the full article on the Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/12/17/hyenas-found-missing-reference-ksmbd/)

<small>This summary was written automatically with AI from the original article. Check the original for exact details before you act.</small>
