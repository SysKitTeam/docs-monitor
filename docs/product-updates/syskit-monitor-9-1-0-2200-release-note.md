---
sidebar_position: 1
description: This article describes the security fix delivered in Syskit Monitor 9.1.0 (build 2200) and the .NET Framework update that web console customers need to install for CVE-2026-142748.
---

# Syskit Monitor 9.1.0 (Build 2200) - Security Release Note

We have shipped a security update for Syskit Monitor 9.1.0. It hardens the Syskit Monitor web console and comes with guidance on CVE-2026-142748, a Microsoft .NET Framework vulnerability that affects servers hosting the web console.

We recommend that all customers who use the **Syskit Monitor web console** install this update and the December 2026 .NET Framework security update as soon as possible.

[Click here to download the new release.](https://www.syskit.com/products/monitor/download)

Product version: 9.1.0  
Build number: 2200  
Database version: 9.0.0

:::info
Programs and Features continues to show version **9.1.0** after the upgrade. To check that you have the fixed build, open **Help** in the Syskit Monitor desktop application and make sure that **Assembly version** shows **9.1.0.2200** or later.
:::

## Security Fixes

* **Role checks added to web console endpoints.** Some web console endpoints didn't check whether the signed-in user had a Syskit Monitor role. A Windows user without any Syskit Monitor role could send a direct request to run PowerShell commands on the Syskit Monitor server under the Syskit Monitor service account. The same request could also be triggered from another website through the browser of a signed-in user (cross-site request forgery). The following endpoints now require the Administrator role, and users without a role receive an Access Denied (403) response:
  * Remote PowerShell execution on monitored servers
  * VMware public key retrieval
  * Configuration and Web API endpoints
* **Cross-site request protection.** The remote PowerShell endpoint now accepts only requests made by the web console itself. Requests submitted from other websites are rejected, even for administrators.

This fix doesn't change anything you see in the web console. Administrators can use the web console as before.

## Action Required: CVE-2026-142748 (.NET Framework)

CVE-2026-142748 is a critical vulnerability in ASP.NET on Microsoft .NET Framework 3.5 and 4.6.2 to 4.8.1. It can be exploited without authentication and is being actively exploited. The Syskit Monitor web console is an ASP.NET application, so servers hosting it are affected.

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

If the web console was reachable before you patched, check the following:

* `C:\Windows\Temp` for unexpected files, such as `o_*.txt`.
* Process creation or EDR logs for `cmd.exe` or `powershell.exe` started by `w3wp.exe`.
* IIS logs of the Syskit Monitor site for unusual request paths.

If you find anything, treat the server as compromised: involve your security team, rotate the Syskit Monitor service account password and the ASP.NET machine keys, and contact Syskit support.

### References

* Microsoft Security Update Guide: [CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)
* NIST National Vulnerability Database: [CVE-2026-142748](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)
* UK National Cyber Security Centre: [Active exploitation of vulnerability affecting Microsoft .NET Framework ASP.NET](https://www.ncsc.gov.uk/news/active-exploitation-of-vulnerability-affecting-microsoft-net-framework-aspnet)
* CISA: [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
