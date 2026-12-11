---
sidebar_position: 1
description: Syskit Monitor 9.2.0 is a security release for the web console. Learn what changed and how to protect the web console from CVE-2026-142748.
---

# Syskit Monitor 9.2.0 - Release Note

Syskit Monitor 9.2.0 is a security release. It tightens access control in the Syskit Monitor web console and blocks requests that don't come from the web console itself.

If you use the web console, upgrade to 9.2.0 and install the December 2026 .NET Framework security update as soon as possible. The .NET update fixes CVE-2026-142748, a vulnerability in Microsoft .NET Framework that affects every server hosting the web console. Upgrading Syskit Monitor alone doesn't fix it. For details, see [Action Required](#action-required-cve-2026-142748-net-framework) below.

[Click here to download the new release.](https://www.syskit.com/products/monitor/download)

Product version: 9.2.0  
Build number: 2202  
Database version: 9.0.0

Release date: Dec 10, 2026

## Security Improvements

* **Stricter access control in the web console.** Administrative actions and endpoints in the web console now require the Administrator role.
* **Protection against cross-site requests.** The web console now rejects requests that don't come from the web console itself.

These issues affect the web console in Syskit Monitor 9.1.0 and earlier. They are fixed in 9.2.0.

These changes don't affect how you use the web console. Administrators can use it as before.

## Action Required: CVE-2026-142748 (.NET Framework)

CVE-2026-142748 is a critical vulnerability in ASP.NET on Microsoft .NET Framework 3.5 and 4.6.2 to 4.8.1. The Syskit Monitor web console is an ASP.NET application, so servers hosting it are affected.

The vulnerability is in .NET Framework, not in Syskit Monitor, and **it is fixed only by the Microsoft .NET Framework security update**. Upgrading Syskit Monitor alone doesn't fix it.

### Who needs to act

You need to act if the Syskit Monitor web console is installed (installation type **Web** or **Desktop + Web**). The desktop-only installation doesn't host a website.

To check, run the following in PowerShell as an administrator on the Syskit Monitor server. If the command returns a site, the web console is installed.

```powershell
Import-Module WebAdministration
Get-Website | Where-Object PhysicalPath -like '*SysKit\Monitor\Server*' | Select-Object Name, State
```

### Install the .NET Framework update

1. Run Windows Update, or approve the update in WSUS, Intune, or your patch management tool, on the server that hosts the web console.
2. Make sure the December 2026 **Security Update for .NET Framework** for your Windows Server version is installed (see the table below).
3. Restart the server.

| Windows Server | .NET Framework | Update | Fixed build |
| --- | --- | --- | --- |
| 2016 | 4.6.2 – 4.7.2 | [KB5134786](https://support.microsoft.com/help/5134786) | 4.7.4152.0 |
| 2016 | 4.8 | [KB5137295](https://support.microsoft.com/help/5137295) | 4.8.4813.0 |
| 2019 | 4.6.2 – 4.7.2 | [KB5137290](https://support.microsoft.com/help/5137290) | 4.7.4152.0 |
| 2019 | 4.8 | [KB5137289](https://support.microsoft.com/help/5137289) | 4.8.4813.0 |
| 2022 | 4.8 | [KB5137287](https://support.microsoft.com/help/5137287) | 4.8.4813.0 |
| 2022 | 4.8.1 | [KB5137284](https://support.microsoft.com/help/5137284) | 4.8.9366.0 |
| 2025 | 4.8.1 | [KB5137282](https://support.microsoft.com/help/5137282) | 4.8.9366.0 |

For other Windows versions, or if you are unsure which update applies, see the [Microsoft Security Update Guide for CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748).

### Check that the fix is in place

Run the following in PowerShell. The version must be the same as or higher than the **Fixed build** in the table above.

```powershell
(Get-Item "$env:windir\Microsoft.NET\Framework64\v4.0.30319\System.Web.dll").VersionInfo.FileVersion
```

:::note
Windows Update history doesn't show the KB number from the table. It shows the monthly **Cumulative Update for .NET Framework** that contains it, for example *2026-12 Cumulative Update for .NET Framework 3.5, 4.7.2 and 4.8 (KB5139772)* on Windows Server 2019. The file version check above is the most reliable one.
:::

After patching, open the web console, load a report, and make sure the **SysKitMonitorService** and **SysKitMonitorServiceMaintenance** services are running.

### If you can't patch right away

* Allow access to the web console only from your admin network, using a Windows Firewall or network firewall rule for the web console port.
* Or stop the Syskit Monitor website in IIS until the update is installed. The desktop application and data collection keep working.

### Check for signs of compromise

Microsoft reports that CVE-2026-142748 is being actively exploited. If the web console was reachable before you installed the update, check process creation or EDR logs for `cmd.exe` or `powershell.exe` started by `w3wp.exe`, and the IIS logs of the Syskit Monitor site for unusual requests. If you find anything, involve your security team and contact Syskit support.

If you have questions or need help, contact Syskit support.

### References

* Microsoft Security Update Guide: [CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)
* NIST National Vulnerability Database: [CVE-2026-142748](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)
