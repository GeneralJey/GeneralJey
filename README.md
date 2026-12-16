# Jermaine Faltine

### Systems Engineer III

I’m a systems engineer who builds hands-on labs to see how infrastructure is administered, hardened, and monitored. Azure and cloud infrastructure come first here. The Azure lab already written up is a decommissioned Microsoft Sentinel exercise. Vulnerability management, Windows identity, and a GitHub workflow exercise are the supporting work.

**Portfolio:** [GitHub profile](https://github.com/GeneralJey) · [LinkedIn](https://www.linkedin.com/in/jermaine-faltine/)

---

## Azure and cloud infrastructure

### Microsoft Sentinel RDP monitoring lab

**Status:** Completed; Azure lab decommissioned.

**[Microsoft Sentinel RDP monitoring lab →](https://github.com/GeneralJey/Azure_Sentinel-)**  
A temporary Azure lab that transformed Windows authentication events into searchable and visualized security data.

- Used PowerShell to process events and enrich source IP data with approximate geolocation.
- Configured custom log ingestion and field extraction in Azure Log Analytics.
- Queried the resulting data and created a Microsoft Sentinel workbook to visualize observed activity.
- **Evidence note:** The lab has been decommissioned. Its walkthrough screenshots document the historical setup; geolocation does not identify an attacker or prove compromise.

### Planned: Iron Blue Defender Azure labs

[Iron Blue Defender](https://ironbluedefender.com) is a fictional enterprise I use as the setting for labs. Azure infrastructure labs in that setting are planned. They have not been published, and there are no repositories for them yet.

## Portfolio at a glance

| Skill area | Repository | What you’ll find |
|---|---|---|
| **Azure monitoring** | [Azure_Sentinel-](https://github.com/GeneralJey/Azure_Sentinel-) | Windows authentication event processing, Azure log ingestion, and Sentinel visualization |
| **Vulnerability management** | [Vulnerability-Management-Nessus](https://github.com/GeneralJey/Vulnerability-Management-Nessus) | Credentialed and noncredentialed scans, selected Windows remediations, and follow-up verification |
| **Identity and Windows infrastructure** | [Active-Directory-Adding-New-Users](https://github.com/GeneralJey/Active-Directory-Adding-New-Users) | Active Directory user administration and a Windows Server 2022 infrastructure lab |
| **GitHub workflow and documentation** | [introduction-to-github](https://github.com/GeneralJey/introduction-to-github) | GitHub Skills course materials covering branches, commits, pull requests, and a profile README |
| **Portfolio hub** | [GeneralJey](https://github.com/GeneralJey/GeneralJey) | This overview of projects and supporting evidence |

## Supporting security and infrastructure labs

### Vulnerability management

**Status:** Completed lab exercise.

**[Nessus vulnerability assessment and remediation lab →](https://github.com/GeneralJey/Vulnerability-Management-Nessus)**  
A Windows 10 virtual machine in VMware Workstation was assessed with Nessus Essentials.

- Ran both credentialed and noncredentialed scans to compare assessment visibility.
- Documented selected findings and actions, including Windows updates, removal of unsupported Internet Explorer, WinVerifyTrust registry configuration for CVE-2013-3900, and SMBv1 hardening.
- Performed a follow-up scan; the README reports that the findings addressed in the exercise were resolved.
- **Evidence note:** Screenshots of the follow-up scan were not retained, and the report does not claim every original finding was resolved. Disabling SMBv1 does not establish that SMB signing was enforced.

### Identity and Windows infrastructure

**Status:** Completed; lab decommissioned.

**[Active Directory and Windows Server 2022 lab →](https://github.com/GeneralJey/Active-Directory-Adding-New-Users)**  
A completed, decommissioned domain lab focused on identity administration and supporting services.

- The six retained original screenshots document the Active Directory Users and Computers user-creation workflow.
- The project also documents PowerShell account exercises and lab work with DNS, DHCP, file services, NTFS permissions, storage quotas, and NAT/PAT.
- **Evidence note:** Additional interface illustrations are labeled as recreations; they are not original screenshots or independent proof of historical configuration.

### GitHub workflow and technical documentation

**[Introduction to GitHub →](https://github.com/GeneralJey/introduction-to-github)**  
A GitHub Skills course repository covering the basics of creating a branch, committing a file, and opening a pull request, with a profile README as the course artifact.

## Technical areas

- **Cloud and monitoring:** Microsoft Azure, Log Analytics, Microsoft Sentinel, IP data enrichment
- **Security:** Vulnerability assessment, remediation verification, SIEM workflows, Windows event analysis
- **Identity and systems:** Windows Server, Active Directory, DNS, DHCP, PowerShell, file permissions
- **Platforms and tooling:** Nessus Essentials, VMware Workstation, Windows 10 and Windows Server 2022, GitHub

## About

I hold a bachelor’s degree in Cybersecurity and Information Assurance from Western Governors University. These repositories document learning labs and their evidence, including limits where environments have been decommissioned or screenshots were not retained.

`SECURITY_PROJECT_README_TEMPLATE.md` is a blank outline for later lab write-ups.

---

*Thanks for taking a look. Each project README contains its own walkthrough and supporting material.*
