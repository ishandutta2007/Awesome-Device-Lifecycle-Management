# Awesome-Device-Lifecycle-Management

## Top Device Lifecycle Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Hardware Asset Tracking (ITAM), Mobile Device Management (MDM), Zero-Touch Provisioning, Endpoint Security & Remote Offboarding*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Device Lifecycle Management (DLM)**. These tools orchestrate the complete lifecycle of corporate laptops, mobile phones, and edge hardware—covering procurement, zero-touch OS enrollment, IT Asset Management (ITAM) inventory tracking, configuration and patch compliance, remote lock/wipe offboarding, and end-of-life retrieval across distributed teams.



**Examples** include Deel Device Lifecycle Management (DLM), Hofy, Firstbase, GroWrk, Rippling Device Management, Oomnitza, Allwhere, Quipt, Kandji, and Jamf Pro (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, IT Asset Management (Snipe-IT, GLPI), Unified Endpoint Management & MDM (Fleet, Headwind MDM, MicroMDM), OS imaging, and remote endpoint telemetry — ideal for IT administrators, SecOps engineers, DevOps teams, and workplace operations architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Deel IT (formerly Hofy & Deel DLM)](https://deel.com)** | Global Device Lifecycle Management platform handling procurement, pre-configuration, international shipping, repairs, and offboarding retrieval for remote teams across 130+ countries. | **$49/user/month** (Starter Plan; hardware/rental billed separately) | **Free forever (Essentials Plan, $0/mo)** for basic global device procurement, asset visibility, and custom IT policies (hardware/store fees apply); no self-serve free trial for paid tiers. |
| **[Firstbase](https://firstbase.com)** | End-to-end physical IT operations platform automating laptop provisioning, MDM enrollment, asset tracking, employee upgrades, and secure remote retrievals. | **$35–$60/employee/month** (Full Lifecycle, est. market rate) or **$50–$150/device** (Procurement only) | **No free tier or self-serve free trial**; evaluation is available via a scheduled sales demo and custom consultation. |
| **[GroWrk](https://growrk.com)** | Global IT asset management and logistics SaaS enabling distributed companies to procure, deploy, store, maintain, and recover employee hardware worldwide. | **$449/month** base platform fee + **$10/seat/month** (Flex Plan for 50–100 workstations) | **Free forever (A La Carte Plan, $0/mo)** for platform dashboard and asset tracking (best for <50 employees; pay-as-you-go for orders, logistics, and retrievals). |
| **[Rippling Device Management](https://rippling.com)** | Unified workforce and IT platform that automatically orders, ships, configures via MDM, and remotely wipes employee laptops based on HR onboarding and offboarding triggers. | **$8/user/month** (billed annually; modular add-ons billed separately) | **14-day free trial** for IT and Device Management features (no permanent free tier). |
| **[Oomnitza](https://oomnitza.com)** | Enterprise Technology Management (ETM) platform providing unified asset lifecycle tracking, SaaS/hardware reconciliation, audit reporting, and automated offboarding workflows. | **~$10,000+/year** (est. enterprise annual contract, quote-based by asset volume) | **No self-serve free tier**; offers a **14–21 day (2–3 week) guided Proof of Concept (POC)** against sample environment data after sales qualification. |
| **[Allwhere](https://allwhere.co)** | Workplace hardware logistics and asset lifecycle platform streamlining laptop procurement, global warehousing, Kitting, repairs, and offboarding retrievals. | **$0/month** base software fee + **~4% service fee** on hardware procurement (retrieval kits from ~$120) | **Free forever software access ($0/mo)** with pay-as-you-go logistics; includes a **Free IT Assessment** and pilot/trial account option upon consultation. |
| **[Quipt](https://getquipt.com)** | IT Asset Disposition (ITAD) and device lifecycle logistics platform focused on automated laptop retrievals, certified data erasure, refurbishment, and redeployment. | **Custom enterprise quote** (varies by inventory volume and channel integrations) | **No public free tier or self-serve free trial**; evaluation is available via a scheduled consultation and live demo. |
| **[Kandji](https://kandji.io)** | Modern Apple Device Management (MDM) and endpoint security platform featuring zero-touch deployment, automated app patching, and CIS compliance templates for macOS, iOS, and iPadOS. | **~$2.50–$7.00/device/month** ($30–$80+/device/year est., billed annually) | **14-day free trial** covering Endpoint Management, EDR, Vulnerability Management, and Workforce Identity (no permanent free tier). |
| **[Jamf Pro](https://jamf.com)** | Industry-standard enterprise Apple Mobile Device Management solution offering zero-touch Automated Device Enrollment (ADE), inventory management, self-service app catalogs, and security enforcement. | **$5.75/device/month** (Mobile) or **$12.50/device/month** (Jamf for Mac; 25-device minimum; Jamf Now from **$4/device/month**) | **14-day free trial** for Jamf Pro/Business tiers; **Jamf Now** offers a **free forever tier for up to 3 devices**. |
| **[JumpCloud Device Management](https://jumpcloud.com)** | Cross-platform cloud directory and MDM solution unifying Windows, macOS, Linux, iOS, and Android device policies, patch management, and zero-trust user authentication. | **$9/user/month** (billed annually) or **$11/user/month** (billed monthly) | **30-day full platform free trial** for new accounts (legacy free tier of up to 10 users & 10 devices is grandfathered for pre-Feb 2024 accounts only). |



## Open-Source GitHub Projects



- **[Snipe-IT](https://github.com)**  

  Flagship open-source IT Asset Management (ITAM) system built on Laravel for tracking physical devices, serial numbers, accessories, software licenses, checkout histories, and depreciation.



- **[Fleet (`fleetdm/fleet`)](https://github.com)**  

  Open-source cross-platform device management and telemetry platform built on Osquery supporting macOS, Windows, Linux, and ChromeOS MDM policies, vulnerability detection, and GitOps workflows.



- **[GLPI](https://github.com)**  

  Comprehensive open-source IT Asset Management (ITAM), CMDB, and ITSM service desk suite featuring automated hardware/software inventory, lifecycle states, and financial tracking.



- **[Headwind MDM](https://github.com)**  

  Open-source enterprise Mobile Device Management (MDM) solution for Android fleets offering kiosk mode, remote app installation, geofencing, and remote device wipe/lock.



- **[MicroMDM](https://github.com)**  

  Fast, API-first open-source Apple Mobile Device Management server written in Go supporting Apple Business Manager Automated Device Enrollment (ADE), VPP apps, and configuration profiles.



- **[NanoMDM](https://github.com)**  

  Minimalist, scalable, cloud-native Apple MDM protocol server written in Go designed as a modern microservice foundation for managing macOS, iOS, and tvOS fleets.



- **[Zentral](https://github.com)**  

  Open-source event-driven endpoint security and inventory orchestration framework unifying Santa, Osquery, Munki, and Apple MDM telemetry into actionable alerts.



- **[Munki](https://github.com)**  

  Battle-tested open-source software deployment and lifecycle management tool for macOS enabling automated installation, updates, and removal of applications and packages.



- **[Santa (North Pole Security / Google)](https://github.com)**  

  Open-source binary authorization and device security system for macOS monitoring process executions and enforcing allowlist/blocklist policies across corporate laptops.



- **[Osquery](https://github.com)**  

  Open-source operating system instrumentation framework exposing hardware specs, installed packages, disk encryption status, and security posture across macOS, Windows, and Linux as SQL tables.



- **[NetBox](https://github.com)**  

  Leading open-source Infrastructure Resource Modeling (IRM) and Data Center Infrastructure Management (DCIM) platform for tracking servers, network hardware, racks, and IP assets.



- **[Ralph](https://github.com)**  

  Full-featured open-source Asset Management, DCIM, and CMDB system developed by Allegro for tracking hardware lifecycles, warranties, purchase orders, and data center equipment.



- **[OCS Inventory NG](https://github.com)**  

  Mature open-source hardware and software inventory and package deployment system scanning Windows, Linux, macOS, and Android endpoints over the network.



- **[FOG Project](https://github.com)**  

  Free, open-source network computer cloning and management suite enabling IT teams to image, provision, and wipe bare-metal Windows and Linux workstations via PXE boot.



- **[Clonezilla](https://github.com)**  

  Industry-standard open-source partition and disk imaging/cloning solution used for bare-metal workstation provisioning, backup, and rapid hardware redeployment.



- **[ShredOS](https://github.com)**  

  Specialized, open-source bootable Linux distribution engineered for certified, NIST 800-88 / DoD-compliant secure disk wiping during device offboarding and IT Asset Disposition (ITAD).



- **[Tactical RMM](https://github.com)**  

  Open-source Remote Monitoring & Management (RMM) platform built with Django and Vue offering remote shell access, patch management, script execution, and hardware inventory for Windows/Linux/macOS.



- **[MeshCentral](https://github.com)**  

  Full-featured open-source remote computer management web portal supporting Intel AMT hardware-level KVM, remote terminal, file transfer, and cross-platform device inventory.



- **[SaltStack (Salt Project)](https://github.com)**  

  Event-driven open-source infrastructure and endpoint configuration management engine used to enforce desired OS state, software baselines, and security patches across device fleets.



- **[Ansible](https://github.com)**  

  Agentless open-source IT automation tool widely used for declarative workstation provisioning, OS hardening, and repeatable software configuration across Linux, macOS, and Windows.



### Additional Strong Open-Source Options



- **[Shelf (`shelf-nu/shelf.nu`)](https://github.com)** — Modern, open-source QR-code-based physical asset tracking and equipment checkout platform built with Remix and PostgreSQL.

- **[Homebox](https://github.com)** — Fast, lightweight, self-hosted inventory and asset organization system written in Go with label printing and maintenance tracking.

- **[Komiser](https://github.com)** — Open-source cloud and infrastructure asset inventory platform providing unified visibility and cost governance across distributed environments.

- **[CMDBuild](https://github.com)** — Configurable open-source Configuration Management Database (CMDB) and asset lifecycle workflow engine for enterprise IT departments.

- **[OpenWRT / Netboot.xyz](https://github.com)** — Open-source PXE network booting environment enabling IT engineers to boot and install multiple OS installers and diagnostic/wipe utilities over the network.
