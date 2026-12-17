![Awesome Device Lifecycle Management Banner](./assets/banner.svg)

# 💻 Awesome Device Lifecycle Management (DLM) [![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Device-Lifecycle-Management?style=flat-square" alt="Last Commit" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🚀 Top Device Lifecycle Management Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Hardware Asset Tracking (ITAM), Mobile Device Management (MDM), Zero-Touch Provisioning, Endpoint Security & Remote Offboarding*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Device Lifecycle Management (DLM)**, **IT Asset Management (ITAM)**, and **Unified Endpoint Management (UEM)**. These tools orchestrate the complete lifecycle of corporate laptops, mobile phones, and edge hardware—covering procurement, zero-touch OS enrollment, inventory tracking, configuration and patch compliance, remote lock/wipe offboarding, and end-of-life IT Asset Disposition (ITAD) across distributed teams.

**Examples** include Deel IT, Rippling Device Management, JumpCloud, Jamf Pro, Kandji, Oomnitza, Firstbase, Allwhere, GroWrk, and Quipt.

**Open-source emphasis**: Heavily expanded with major active projects for self-hosting, ITAM (Snipe-IT, GLPI, Homebox), UEM & MDM (Fleet, MicroMDM, NanoMDM), OS imaging (FOG Project, netboot.xyz, Clonezilla), and endpoint telemetry/security (Osquery, Wazuh, Santa) — ideal for IT administrators, SecOps engineers, DevOps teams, and workplace operations architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💼 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)



## 📊 Sector Overview & Market Dynamics

The global **Device Lifecycle Management (DLM)** and **Managed Device Lifecycle Services (MDLS)** market is estimated at **$2.5B–$12.5B** (2025–2026), while the adjacent **IT Asset Management (ITAM)** market accounts for **$1.8B–$5.0B**, driven by hybrid work, zero-touch provisioning, and automated offboarding. The sector is **moderately fragmented**, featuring a mix of billion-dollar HR/IT platforms (Deel, Rippling), established MDM leaders (Jamf, JumpCloud), and specialized regional ITAD and hardware logistics providers.

## 💼 SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Deel IT (formerly Hofy & Deel DLM)](https://deel.com)** | Global Device Lifecycle Management platform handling procurement, pre-configuration, international shipping, repairs, and offboarding retrieval for remote teams across 130+ countries. | **$49/user/month** (Starter Plan; hardware/rental billed separately) | **Free forever (Essentials Plan, $0/mo)** for basic global device procurement, asset visibility, and custom IT policies (hardware/store fees apply); no self-serve free trial for paid tiers. | **$17.3B valuation** (~$1.4B–$1.5B ARR) |
| **[Rippling Device Management](https://rippling.com)** | Unified workforce and IT platform that automatically orders, ships, configures via MDM, and remotely wipes employee laptops based on HR onboarding and offboarding triggers. | **$8/user/month** (billed annually; modular add-ons billed separately) | **14-day free trial** for IT and Device Management features (no permanent free tier). | **$16.8B valuation** ($1B+ ARR) |
| **[JumpCloud Device Management](https://jumpcloud.com)** | Cross-platform cloud directory and MDM solution unifying Windows, macOS, Linux, iOS, and Android device policies, patch management, and zero-trust user authentication. | **$9/user/month** (billed annually) or **$11/user/month** (billed monthly) | **30-day full platform free trial** for new accounts (legacy free tier of up to 10 users & 10 devices is grandfathered for pre-Feb 2024 accounts only). | **$2.56B–$2.63B valuation** (~$100M–$200M+ est. ARR) |
| **[Jamf Pro](https://jamf.com)** | Industry-standard enterprise Apple Mobile Device Management solution offering zero-touch Automated Device Enrollment (ADE), inventory management, self-service app catalogs, and security enforcement. | **$5.75/device/month** (Mobile) or **$12.50/device/month** (Jamf for Mac; 25-device minimum; Jamf Now from **$4/device/month**) | **14-day free trial** for Jamf Pro/Business tiers; **Jamf Now** offers a **free forever tier for up to 3 devices**. | **$2.2B buyout valuation** (~$710M–$730M ARR) |
| **[Kandji](https://kandji.io)** | Modern Apple Device Management (MDM) and endpoint security platform featuring zero-touch deployment, automated app patching, and CIS compliance templates for macOS, iOS, and iPadOS. | **~$2.50–$7.00/device/month** ($30–$80+/device/year est., billed annually) | **14-day free trial** covering Endpoint Management, EDR, Vulnerability Management, and Workforce Identity (no permanent free tier). | **$850M valuation** (~$60M–$66M est. ARR) |
| **[Oomnitza](https://oomnitza.com)** | Enterprise Technology Management (ETM) platform providing unified asset lifecycle tracking, SaaS/hardware reconciliation, audit reporting, and automated offboarding workflows. | **~$10,000+/year** (est. enterprise annual contract, quote-based by asset volume) | **No self-serve free tier**; offers a **14–21 day (2–3 week) guided Proof of Concept (POC)** against sample environment data after sales qualification. | **~$130M–$190M est. valuation** (~$25M–$30M est. ARR) |
| **[Firstbase](https://firstbase.com)** | End-to-end physical IT operations platform automating laptop provisioning, MDM enrollment, asset tracking, employee upgrades, and secure remote retrievals. | **$35–$60/employee/month** (Full Lifecycle, est. market rate) or **$50–$150/device** (Procurement only) | **No free tier or self-serve free trial**; evaluation is available via a scheduled sales demo and custom consultation. | **$65M last valuation** (acquired by AppDirect Dec 2024; ~$10M–$20M est. ARR) |
| **[Allwhere](https://allwhere.co)** | Workplace hardware logistics and asset lifecycle platform streamlining laptop procurement, global warehousing, Kitting, repairs, and offboarding retrievals. | **$0/month** base software fee + **~4% service fee** on hardware procurement (retrieval kits from ~$120) | **Free forever software access ($0/mo)** with pay-as-you-go logistics; includes a **Free IT Assessment** and pilot/trial account option upon consultation. | **$9.5M Seed funding** (private) |
| **[GroWrk](https://growrk.com)** | Global IT asset management and logistics SaaS enabling distributed companies to procure, deploy, store, maintain, and recover employee hardware worldwide. | **$449/month** base platform fee + **$10/seat/month** (Flex Plan for 50–100 workstations) | **Free forever (A La Carte Plan, $0/mo)** for platform dashboard and asset tracking (best for <50 employees; pay-as-you-go for orders, logistics, and retrievals). | **Private** (early-stage venture-backed) |
| **[Quipt](https://getquipt.com)** | IT Asset Disposition (ITAD) and device lifecycle logistics platform focused on automated laptop retrievals, certified data erasure, refurbishment, and redeployment. | **Custom enterprise quote** (varies by inventory volume and channel integrations) | **No public free tier or self-serve free trial**; evaluation is available via a scheduled consultation and live demo. | **Private** (undisclosed valuation/revenue) |



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Ansible](https://github.com/ansible/ansible)** [![GitHub_Stars](https://img.shields.io/github/stars/ansible/ansible?style=social&color=white)](https://github.com/ansible/ansible/stargazers)  
  Agentless open-source IT automation tool widely used for declarative workstation provisioning, OS hardening, and repeatable software configuration across Linux, macOS, and Windows.

- **[Osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  Open-source operating system instrumentation framework exposing hardware specs, installed packages, disk encryption status, and security posture across macOS, Windows, and Linux as SQL tables.

- **[NetBox](https://github.com/netbox-community/netbox)** [![GitHub_Stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers)  
  Leading open-source Infrastructure Resource Modeling (IRM) and Data Center Infrastructure Management (DCIM) platform for tracking servers, network hardware, racks, and IP assets.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Open-source unified XDR and SIEM platform providing endpoint security monitoring, vulnerability detection, configuration assessment, and compliance reporting across corporate device fleets.

- **[SaltStack (Salt Project)](https://github.com/saltstack/salt)** [![GitHub_Stars](https://img.shields.io/github/stars/saltstack/salt?style=social&color=white)](https://github.com/saltstack/salt/stargazers)  
  Event-driven open-source infrastructure and endpoint configuration management engine used to enforce desired OS state, software baselines, and security patches across device fleets.

- **[Snipe-IT](https://github.com/snipe/snipe-it)** [![GitHub_Stars](https://img.shields.io/github/stars/snipe/snipe-it?style=social&color=white)](https://github.com/snipe/snipe-it/stargazers)  
  Flagship open-source IT Asset Management (ITAM) system built on Laravel for tracking physical devices, serial numbers, accessories, software licenses, checkout histories, and depreciation.

- **[Netboot.xyz](https://github.com/netbootxyz/netboot.xyz)** [![GitHub_Stars](https://img.shields.io/github/stars/netbootxyz/netboot.xyz?style=social&color=white)](https://github.com/netbootxyz/netboot.xyz/stargazers)  
  Open-source PXE network booting environment enabling IT engineers to boot and install multiple OS installers and diagnostic/wipe utilities over the network.

- **[Homebox](https://github.com/sysadminsmedia/homebox)** [![GitHub_Stars](https://img.shields.io/github/stars/sysadminsmedia/homebox?style=social&color=white)](https://github.com/sysadminsmedia/homebox/stargazers)  
  Fast, lightweight, self-hosted inventory and asset organization system written in Go with label printing and maintenance tracking.

- **[MeshCentral](https://github.com/Ylianst/MeshCentral)** [![GitHub_Stars](https://img.shields.io/github/stars/Ylianst/MeshCentral?style=social&color=white)](https://github.com/Ylianst/MeshCentral/stargazers)  
  Full-featured open-source remote computer management web portal supporting Intel AMT hardware-level KVM, remote terminal, file transfer, and cross-platform device inventory.

- **[Fleet (`fleetdm/fleet`)](https://github.com/fleetdm/fleet)** [![GitHub_Stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  Open-source cross-platform device management and telemetry platform built on Osquery supporting macOS, Windows, Linux, and ChromeOS MDM policies, vulnerability detection, and GitOps workflows.

- **[GLPI](https://github.com/glpi-project/glpi)** [![GitHub_Stars](https://img.shields.io/github/stars/glpi-project/glpi?style=social&color=white)](https://github.com/glpi-project/glpi/stargazers)  
  Comprehensive open-source IT Asset Management (ITAM), CMDB, and ITSM service desk suite featuring automated hardware/software inventory, lifecycle states, and financial tracking.

- **[Tactical RMM](https://github.com/amidaware/tacticalrmm)** [![GitHub_Stars](https://img.shields.io/github/stars/amidaware/tacticalrmm?style=social&color=white)](https://github.com/amidaware/tacticalrmm/stargazers)  
  Open-source Remote Monitoring & Management (RMM) platform built with Django and Vue offering remote shell access, patch management, script execution, and hardware inventory for Windows/Linux/macOS.

- **[Komiser](https://github.com/tailwarden/komiser)** [![GitHub_Stars](https://img.shields.io/github/stars/tailwarden/komiser?style=social&color=white)](https://github.com/tailwarden/komiser/stargazers)  
  Open-source cloud and infrastructure asset inventory platform providing unified visibility and cost governance across distributed environments.

- **[Munki](https://github.com/munki/munki)** [![GitHub_Stars](https://img.shields.io/github/stars/munki/munki?style=social&color=white)](https://github.com/munki/munki/stargazers)  
  Battle-tested open-source software deployment and lifecycle management tool for macOS enabling automated installation, updates, and removal of applications and packages.

- **[ShredOS](https://github.com/PartialVolume/shredos.x86_64)** [![GitHub_Stars](https://img.shields.io/github/stars/PartialVolume/shredos.x86_64?style=social&color=white)](https://github.com/PartialVolume/shredos.x86_64/stargazers)  
  Specialized, open-source bootable Linux distribution engineered for certified, NIST 800-88 / DoD-compliant secure disk wiping during device offboarding and IT Asset Disposition (ITAD).

- **[Shelf (`shelf-nu/shelf.nu`)](https://github.com/shelf-nu/shelf.nu)** [![GitHub_Stars](https://img.shields.io/github/stars/shelf-nu/shelf.nu?style=social&color=white)](https://github.com/shelf-nu/shelf.nu/stargazers)  
  Modern, open-source QR-code-based physical asset tracking and equipment checkout platform built with Remix and PostgreSQL.

- **[MicroMDM](https://github.com/micromdm/micromdm)** [![GitHub_Stars](https://img.shields.io/github/stars/micromdm/micromdm?style=social&color=white)](https://github.com/micromdm/micromdm/stargazers)  
  Fast, API-first open-source Apple Mobile Device Management server written in Go supporting Apple Business Manager Automated Device Enrollment (ADE), VPP apps, and configuration profiles.

- **[Ralph](https://github.com/allegro/ralph)** [![GitHub_Stars](https://img.shields.io/github/stars/allegro/ralph?style=social&color=white)](https://github.com/allegro/ralph/stargazers)  
  Full-featured open-source Asset Management, DCIM, and CMDB system developed by Allegro for tracking hardware lifecycles, warranties, purchase orders, and data center equipment.

- **[FOG Project](https://github.com/FOGProject/fogproject)** [![GitHub_Stars](https://img.shields.io/github/stars/FOGProject/fogproject?style=social&color=white)](https://github.com/FOGProject/fogproject/stargazers)  
  Free, open-source network computer cloning and management suite enabling IT teams to image, provision, and wipe bare-metal Windows and Linux workstations via PXE boot.

- **[Clonezilla](https://github.com/stevenshiau/clonezilla)** [![GitHub_Stars](https://img.shields.io/github/stars/stevenshiau/clonezilla?style=social&color=white)](https://github.com/stevenshiau/clonezilla/stargazers)  
  Industry-standard open-source partition and disk imaging/cloning solution used for bare-metal workstation provisioning, backup, and rapid hardware redeployment.

- **[Santa (North Pole Security / Google)](https://github.com/northpolesec/santa)** [![GitHub_Stars](https://img.shields.io/github/stars/northpolesec/santa?style=social&color=white)](https://github.com/northpolesec/santa/stargazers)  
  Open-source binary authorization and device security system for macOS monitoring process executions and enforcing allowlist/blocklist policies across corporate laptops.

- **[Zentral](https://github.com/zentralopensource/zentral)** [![GitHub_Stars](https://img.shields.io/github/stars/zentralopensource/zentral?style=social&color=white)](https://github.com/zentralopensource/zentral/stargazers)  
  Open-source event-driven endpoint security and inventory orchestration framework unifying Santa, Osquery, Munki, and Apple MDM telemetry into actionable alerts.

- **[NanoMDM](https://github.com/micromdm/nanomdm)** [![GitHub_Stars](https://img.shields.io/github/stars/micromdm/nanomdm?style=social&color=white)](https://github.com/micromdm/nanomdm/stargazers)  
  Minimalist, scalable, cloud-native Apple MDM protocol server written in Go designed as a modern microservice foundation for managing macOS, iOS, and tvOS fleets.

- **[OCS Inventory NG](https://github.com/OCSInventory-NG/OCSInventory-server)** [![GitHub_Stars](https://img.shields.io/github/stars/OCSInventory-NG/OCSInventory-server?style=social&color=white)](https://github.com/OCSInventory-NG/OCSInventory-server/stargazers)  
  Mature open-source hardware and software inventory and package deployment system scanning Windows, Linux, macOS, and Android endpoints over the network.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Device-Lifecycle-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Device-Lifecycle-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Device Lifecycle Management**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools via Pull Requests
- 📢 **Sharing** it with your IT, SecOps, and DevOps peers
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
