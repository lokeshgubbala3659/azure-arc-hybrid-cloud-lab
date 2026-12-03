# azure-arc-hybrid-cloud-lab
Hybrid Cloud Infrastructure with Azure Arc and Hyper-V

A hybrid lab: an on-premises environment built with Hyper-V (Windows Server + Linux) and connected to Microsoft Azure using Azure Arc for governance, monitoring and updates.

Architecture

Architecture

Tech Stack
On-prem (laptop): Hyper-V, Windows Server 2022 (AD DS, DNS, DHCP, GPO), Ubuntu Server
Cloud: Microsoft Azure, Azure Arc, Azure Policy, Azure Monitor, Log Analytics, Azure Update Manager
Scripting: PowerShell, Bash
Repo Structure
├── README.md
├── docs/
│   ├── architecture.png
│   └── decision-log.md
├── scripts/
│   ├── 01-enable-hyperv.ps1
│   ├── 02-setup-ad-dns-dhcp.ps1
│   ├── 03-linux-disk-report.sh
│   └── 04-arc-onboarding-notes.md
└── screenshots/
Lab Setup
VM	OS	Role
DC01	Windows Server 2022	Domain Controller (AD DS, DNS, DHCP)
WS01	Windows Server 2022	Domain-joined member server
LNX01	Ubuntu Server LTS	Linux web server (SSH, Nginx)
Implementation Steps
Hyper-V setup - enabled Hyper-V, created an external virtual switch. screenshots/01-hyperv.png
Windows Server - promoted DC01 to a domain controller (lab.local), configured DNS, DHCP and a GPO, joined WS01 to the domain. screenshots/02-ad.png
Linux server - installed Ubuntu, configured SSH and Nginx, wrote a disk usage Bash script. screenshots/03-linux.png
Azure preparation - created resource group rg-hybrid-lab, registered resource providers, set a budget alert. screenshots/04-azure.png
Azure Arc onboarding - connected all 3 servers to Azure Arc. screenshots/05-arc-connected.png
Governance - assigned Azure Policy and tagged resources. screenshots/06-policy.png
Monitoring - enabled Azure Monitor Agent, Log Analytics workspace, CPU alert rule. screenshots/07-monitor.png
Updates / backup - checked patch status with Azure Update Manager. screenshots/08-updates.png
Results
3 servers (2 Windows, 1 Linux) managed centrally from the Azure portal
Policy compliance visible in one dashboard
Alert configured for high CPU usage
Design Decisions

See docs/decision-log.md.

What I Learned
(Write 3-4 lines in your own words: hybrid cloud concepts, Arc agent, AD/DNS/DHCP, Linux admin)
Cleanup

Deleted rg-hybrid-lab after documenting results to avoid charges.
