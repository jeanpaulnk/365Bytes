---
title: ECP returns HTTP 401 after the Exchange SE CU1 upgrade
---

# ECP returns HTTP 401 after the Exchange SE CU1 upgrade

!!! note "TL;DR"
    After upgrading to Exchange Server Subscription Edition (SE) CU1, the Exchange Control Panel (ECP) returned **HTTP 401 Unauthorized** while OWA kept working. OAuth authentication was already enabled on both virtual directories. Disabling and re-enabling OAuth on the OWA and ECP virtual directories, with an IIS application pool restart between the changes, restored ECP. The root cause was not established.

## Symptoms

- Browsing to ECP returns **HTTP 401 Unauthorized** after the Exchange SE CU1 upgrade.
- OWA works normally.
- OAuth authentication is **enabled** on both the OWA and ECP virtual directories, so the configuration looks correct.

## Resolution

Toggle OAuth authentication off and on again for both virtual directories, and recycle the matching IIS application pools between the changes. Run the commands in the Exchange Management Shell on the affected server.

```powershell
$server = $env:COMPUTERNAME

# 1. Check the current state
Get-OwaVirtualDirectory -Server $server | Format-List Identity, OAuthAuthentication
Get-EcpVirtualDirectory -Server $server | Format-List Identity, OAuthAuthentication

# 2. Disable OAuth authentication
Get-OwaVirtualDirectory -Server $server | Set-OwaVirtualDirectory -OAuthAuthentication $false
Get-EcpVirtualDirectory -Server $server | Set-EcpVirtualDirectory -OAuthAuthentication $false

# 3. Restart the application pools
Restart-WebAppPool -Name MSExchangeOWAAppPool
Restart-WebAppPool -Name MSExchangeECPAppPool

# 4. Enable OAuth authentication again
Get-OwaVirtualDirectory -Server $server | Set-OwaVirtualDirectory -OAuthAuthentication $true
Get-EcpVirtualDirectory -Server $server | Set-EcpVirtualDirectory -OAuthAuthentication $true

# 5. Restart the application pools again
Restart-WebAppPool -Name MSExchangeOWAAppPool
Restart-WebAppPool -Name MSExchangeECPAppPool
```

`Restart-WebAppPool` needs the `WebAdministration` module, which is available on the Exchange server. Alternatively, run `iisreset` during a maintenance window.

!!! warning "Impact"
    Recycling application pools interrupts OWA and ECP sessions on that server for a short time. In a DAG or load-balanced environment, work one server at a time.

## Result

ECP was accessible again, without any change to the Exchange build or a reinstall.

## Root cause

The root cause was **not definitively established**. The behavior suggests that the OAuth authentication settings were not correctly applied to the virtual directories after the upgrade, even though they were reported as enabled. Re-applying them forced the configuration to be written again.

## Takeaways

- A reported setting is not proof that IIS applied it. After a CU, test ECP as well as OWA.
- If only ECP fails with 401, compare the OWA and ECP virtual directory authentication settings before looking elsewhere.
- Re-applying the setting is a low-risk first step. If the problem returns, collect IIS and Exchange logs before and after the toggle to find the cause.

## References

- [Get-OwaVirtualDirectory](https://learn.microsoft.com/powershell/module/exchange/get-owavirtualdirectory) and [Set-OwaVirtualDirectory](https://learn.microsoft.com/powershell/module/exchange/set-owavirtualdirectory)
- [Get-EcpVirtualDirectory](https://learn.microsoft.com/powershell/module/exchange/get-ecpvirtualdirectory) and [Set-EcpVirtualDirectory](https://learn.microsoft.com/powershell/module/exchange/set-ecpvirtualdirectory)
- [Restart-WebAppPool (WebAdministration)](https://learn.microsoft.com/powershell/module/webadministration/restart-webapppool)
- [Exchange Server build numbers and release dates](https://learn.microsoft.com/exchange/new-features/build-numbers-and-release-dates)
- [Install Exchange Server cumulative updates](https://learn.microsoft.com/exchange/plan-and-deploy/install-cumulative-updates)
