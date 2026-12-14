![Van Lian — Systems and cloud engineering portfolio](assets/header.svg)

# Hi, I'm Van

I'm an IT Analyst working with Azure, Microsoft 365 and Windows endpoints. I started in help desk support, where I learned to ask what changed for the person at the keyboard. Today I also work on the systems behind those tickets, from file access and identity to software deployment and patching.

One question connects the projects here. **What evidence would convince me the fix worked?** For a file share, I want to see a user save in the right folder. For a deployment, I check the version on disk. For an automated report, I distinguish an accepted API request from a message that reached its destination.

## Featured work

| Project | Engineering question | What to inspect |
|---|---|---|
| [Azure Files migration and access](https://github.com/hitslikeavan/azure-files-migration-and-access) | Why can someone browse the share but fail to save? | Permission checks and a file comparison that catches same-size edits |
| [Python build automation](https://github.com/hitslikeavan/python-windows-build-automation) | How do I build a patch within an application's supported Python line? | [Successful Windows build](https://github.com/hitslikeavan/cpython-31318-windows-build/actions/runs/44767116361), checksums and pilot selection |
| [Defender vulnerability remediation](https://github.com/hitslikeavan/defender-vulnerability-remediation) | Did a device get fixed or stop reporting? | KQL and a comparison that keeps stale devices open |
| [Azure Automation and Graph reporting](https://github.com/hitslikeavan/azure-automation-graph-reporting) | Why did a report log success after a mail failure? | Paginated results, retry behavior and delivery checks |

## More by discipline

**Endpoint management and security**

- [Intune application management](https://github.com/hitslikeavan/intune-application-management) covers packaging, detection, reinstall behavior and safe removal.
- [.NET runtime remediation](https://github.com/hitslikeavan/dotnet-runtime-remediation) separates software families, architectures and side-by-side versions.
- [Windows Autopatch and security baselines](https://github.com/hitslikeavan/windows-autopatch-and-security-baselines) compares policy sources against device evidence.

**Identity and cloud integration**

- [Windows Server identity lab](https://github.com/hitslikeavan/windows-server-identity-lab) documents my VMware domain, DNS checks and Group Policy testing.
- [Azure Logic Apps and Power Automate](https://github.com/hitslikeavan/azure-logic-apps-alert-automation) explores how to route application failures and avoid duplicate notifications.

## Tools I work with

| Area | Technologies |
|---|---|
| Cloud and identity | Azure Files, Entra ID, Azure RBAC, Active Directory, Microsoft 365 |
| Endpoint operations | Microsoft Intune, Defender Vulnerability Management, Windows Autopatch, WinGet |
| Automation | PowerShell, Microsoft Graph, Azure Automation, GitHub Actions, Logic Apps, Power Automate |
| Infrastructure and diagnostics | Windows Server, Group Policy, DNS, SMB, Kerberos, KQL |

## Education and current learning

I hold a B.S. in Information Technology with a concentration in Software Development. I'm **studying for AZ-104**, the Microsoft Azure Administrator exam. My goal is to move into systems and cloud engineering with a focus on Azure identity, reliable infrastructure and automation.

## How to read these projects

I describe my enterprise contributions, personal lab work and portfolio reconstructions separately. The demonstrations use fictional inputs. Each project includes a local PowerShell example and tests, so you can inspect the decision without connecting to a company environment.
