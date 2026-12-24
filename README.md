![Awesome IT Management & Provisioning Cloud](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-IT-Management-Provisioning-Cloud

## 🌐 Top IT Management & Provisioning Cloud Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Zero-Touch Device Provisioning, Identity & SSO/SCIM Lifecycle Management, IT Asset Management (ITAM) & Unified Endpoint Management (UEM)*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Management & Provisioning Clouds**. These systems automate the entire employee IT lifecycle—from zero-touch laptop and mobile hardware provisioning, MDM security policies, and OS/app deployments to automated SSO/SCIM SaaS account onboarding, role-based access control, IT asset inventory (ITAM), and instant one-click offboarding.



**Examples** include Rippling IT Cloud, JumpCloud, Okta, Kandji, Jamf Pro, Microsoft Intune, BetterCloud, Electric, Addigy, and Firstbase (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source Identity Providers & SSO/SCIM directory clouds (Keycloak, Authentik, Zitadel, FreeIPA, Kanidm), unified endpoint & Apple/Android MDM servers (Fleet, NanoHUB, Headwind MDM, Munki), IT asset & hardware lifecycle management (Snipe-IT, GLPI, NetBox), and automated configuration/provisioning engines (Ansible, Semaphore UI, Tactical RMM) — ideal for IT administrators, platform engineers, and SecOps teams building self-hosted IT clouds.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global IT Management, Unified Endpoint Management (UEM), and Identity & Access Management (IAM) cloud sector is estimated at **$40B–$55B+ annually**, driven by remote/hybrid workforces, zero-trust security mandates, and automated SaaS lifecycle management. The market is **moderately fragmented**: hyperscalers and enterprise incumbents (Microsoft Intune, Okta) dominate large-enterprise deployments, while specialized platforms (Rippling, Kandji, Jamf, JumpCloud) and self-hosted open-source ecosystems (Keycloak, Authentik, Fleet, Snipe-IT) capture strong market share across SMBs, Apple-first fleets, and privacy-conscious DevOps teams.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Intune](https://microsoft.com)** | Cloud-native Unified Endpoint Management (UEM) suite managing Windows Autopilot provisioning, Android Enterprise, iOS/macOS, and Entra ID conditional access. | $8.00/user/month (Intune Plan 1, billed annually) | 30-day free trial (dedicated test tenant for MDM/app protection evaluation) | ~$3.41T market cap (~$331.8B annual revenue) |
| **[Okta (Workforce Identity Cloud)](https://okta.com)** | Enterprise identity and access management platform automating SSO, adaptive MFA, Universal Directory, and automated SCIM lifecycle provisioning across thousands of SaaS apps. | $6/user/month (Starter tier, billed annually; ~$1,500/yr min) | 30-day free trial (up to 100 users) | ~$39.5B–$40B market cap (~$3.1B TTM revenue) |
| **[Rippling IT Cloud](https://rippling.com)** | Unified workforce-connected IT cloud automating zero-touch laptop shipping, MDM policy enforcement, SSO/SCIM app provisioning, and one-click employee offboarding. | $8/user/month base + ~$40/month platform fee (IT Cloud modules priced separately) | No public free tier/trial; 6 months free for eligible VC-backed US startups | $16.8B valuation (~$1B+ ARR) |
| **[JumpCloud](https://jumpcloud.com)** | Open directory platform uniting cloud LDAP/RADIUS, SSO, MFA, SCIM user provisioning, and cross-OS device management (macOS, Windows, Linux, iOS, Android). | $9/user/month (Device Management, billed annually; à la carte from $3/user/mo) | 30-day full-platform free trial (legacy pre-Feb 2024 accounts: 10 users & 10 devices free) | ~$2.62B valuation (~$408M+ total funding) |
| **[Jamf Pro](https://jamf.com)** | Enterprise Apple ecosystem management platform offering zero-touch macOS/iOS/iPadOS deployment, Declarative Device Management (DDM), and self-service app catalogs. | $12.50/device/month (Jamf for Mac, 25-device min) / $4/device/month (Jamf Now) | 14-day free trial (Jamf Now free forever for up to 3 devices) | ~$2.2B valuation (~$730M+ annual revenue) |
| **[Electric](https://electric.ai)** | Centralized IT management platform combining hardware procurement/retrieval, device MDM, app provisioning, and real-time employee IT support. | $10/user/month (Essentials) / $25/user/month (Pro / IT Hub) | Free forever tier ($0/user/mo for basic hardware asset tracking & device assignments) | ~$1.0B–$1.04B valuation (~$211M+ total funding) |
| **[Kandji](https://kandji.io)** | Apple-focused MDM and endpoint security platform delivering zero-touch Automated Device Enrollment (ADE), CIS compliance templates, and automated app patching. | ~$3.20–$5.00+/device/month (est. core MDM, billed annually; 25–50 device min) | 14-day free trial (up to 21 days via partner/sales; no credit card required) | $850M valuation (~$65M+ est. ARR) |
| **[BetterCloud](https://bettercloud.com)** | SaaS Operations (SaaSOps) management platform automating user onboarding/offboarding workflows, SaaS license reclamation, and shadow IT governance. | $0–$1/user/month (basic spend optimization); full per-managed-user tiers via sales | 14–21 day free trial (e.g., 21-day File Governance trial); $0/mo basic spend optimization | ~$210M–$270M valuation (~$50M–$67M est. ARR) |
| **[Firstbase](https://firstbase.com)** | Physical IT asset lifecycle and remote equipment provisioning platform automating global laptop procurement, MDM pre-configuration, storage, and offboarding retrieval. | $27,500/year (AWS Marketplace Starter Edition, ~100 users & action pools) | No free trial or free tier (demo/sales-led onboarding) | ~$134M–$188M est. valuation (~$20M–$27M est. ARR) |
| **[Addigy](https://addigy.com)** | Multi-tenant cloud Apple MDM and live RMM platform engineered for distributed IT teams and Managed Service Providers (MSPs). | $2.25/device/month (Mobile/iOS) / $6.25–$8.25/device/month (Core Mac MDM) | 14-day free trial (cloud-hosted, no credit card required) | ~$10M–$50M+ est. ARR ($6.1M total funding) |



## 🛠️ Open-Source GitHub Projects

- **[Ansible (`ansible/ansible`)](https://github.com/ansible/ansible)** [![GitHub Repo stars](https://img.shields.io/github/stars/ansible/ansible?style=social&color=white)](https://github.com/ansible/ansible/stargazers) & **[Semaphore UI (`semaphoreui/semaphore`)](https://github.com/semaphoreui/semaphore)** [![GitHub Repo stars](https://img.shields.io/github/stars/semaphoreui/semaphore?style=social&color=white)](https://github.com/semaphoreui/semaphore/stargazers)  
  GPL-3.0 / MIT agentless IT provisioning and configuration automation engine paired with Semaphore UI for scheduled and webhook-triggered server/workstation setup.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![GitHub Repo stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  CNCF open-source Identity and Access Management server providing enterprise SSO, identity brokering, LDAP/Active Directory federation, passkeys, and fine-grained RBAC.

- **[Authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** [![GitHub Repo stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  MIT-licensed open-source Identity Provider (Okta/JumpCloud alternative) supporting SAML, OAuth2/OIDC, LDAP, RADIUS, SCIM user provisioning, and reverse-proxy outpost auth.

- **[NetBox (`netbox-community/netbox`)](https://github.com/netbox-community/netbox)** [![GitHub Repo stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers)  
  Apache-2.0 leading open-source source-of-truth for network infrastructure, IPAM, DCIM, and IT asset/device provisioning automation.

- **[Zitadel (`zitadel/zitadel`)](https://github.com/zitadel/zitadel)** [![GitHub Repo stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Apache-2.0 cloud-native identity infrastructure written in Go offering multi-tenant SSO, OIDC/SAML, passkeys, audit trails, and self-service user portals.

- **[Snipe-IT (`grokability/snipe-it`)](https://github.com/grokability/snipe-it)** [![GitHub Repo stars](https://img.shields.io/github/stars/grokability/snipe-it?style=social&color=white)](https://github.com/grokability/snipe-it/stargazers)  
  AGPL-3.0 industry-standard open-source IT Asset Management (ITAM) system tracking laptops, mobile devices, software licenses, accessories, and employee check-in/out lifecycles.

- **[Ory Kratos (`ory/kratos`)](https://github.com/ory/kratos)** [![GitHub Repo stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Apache-2.0 cloud-native identity and user management system written in Go supporting passwordless flows, MFA, WebAuthn, and headless identity APIs.

- **[MeshCentral (`Ylianst/MeshCentral`)](https://github.com/Ylianst/MeshCentral)** [![GitHub Repo stars](https://img.shields.io/github/stars/Ylianst/MeshCentral?style=social&color=white)](https://github.com/Ylianst/MeshCentral/stargazers)  
  Apache-2.0 full-featured self-hosted remote monitoring and management (RMM) server supporting remote desktop, terminal, file transfer, and Intel AMT out-of-band management.

- **[Fleet (`fleetdm/fleet`)](https://github.com/fleetdm/fleet)** [![GitHub Repo stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  MIT-licensed open-source device management and osquery telemetry platform managing macOS, Windows, Linux, iOS, Android, and ChromeOS fleets via GitOps.

- **[GLPI (`glpi-project/glpi`)](https://github.com/glpi-project/glpi)** [![GitHub Repo stars](https://img.shields.io/github/stars/glpi-project/glpi?style=social&color=white)](https://github.com/glpi-project/glpi/stargazers)  
  GPL-2.0 comprehensive open-source IT Asset Management (ITAM), CMDB, and ITSM service desk suite with automated hardware/software inventory agents and MDM plugins.

- **[LLDAP (`lldap/lldap`)](https://github.com/lldap/lldap)** [![GitHub Repo stars](https://img.shields.io/github/stars/lldap/lldap?style=social&color=white)](https://github.com/lldap/lldap/stargazers)  
  GPL-3.0 lightweight, easy-to-configure authentication LDAP server written in Rust for centralizing user directories across self-hosted IT apps.

- **[Kanidm (`kanidm/kanidm`)](https://github.com/kanidm/kanidm)** [![GitHub Repo stars](https://img.shields.io/github/stars/kanidm/kanidm?style=social&color=white)](https://github.com/kanidm/kanidm/stargazers)  
  MPL-2.0 modern, security-focused identity management platform written in Rust providing OAuth2/OIDC, SSH key distribution, RADIUS, and Linux PAM/NSS integration.

- **[Tactical RMM (`amidaware/tacticalrmm`)](https://github.com/amidaware/tacticalrmm)** [![GitHub Repo stars](https://img.shields.io/github/stars/amidaware/tacticalrmm?style=social&color=white)](https://github.com/amidaware/tacticalrmm/stargazers)  
  AGPL-3.0 remote monitoring and management platform built on Django, Vue, and MeshCentral offering automated script execution, patch management, and hardware/software inventory.

- **[Munki (`munki/munki`)](https://github.com/munki/munki)** [![GitHub Repo stars](https://img.shields.io/github/stars/munki/munki?style=social&color=white)](https://github.com/munki/munki/stargazers)  
  Apache-2.0 open-source macOS managed software installation, self-service app catalog, and automated patch management platform.

- **[FreeIPA (`freeipa/freeipa`)](https://github.com/freeipa/freeipa)** [![GitHub Repo stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social&color=white)](https://github.com/freeipa/freeipa/stargazers)  
  GPL-3.0 integrated identity, policy, and audit suite for Linux/Unix environments combining 389 Directory Server, MIT Kerberos, NTP, DNS, and Dogtag PKI.

- **[Headwind MDM (`h-mdm/hmdm-server`)](https://github.com/h-mdm/hmdm-server)** [![GitHub Repo stars](https://img.shields.io/github/stars/h-mdm/hmdm-server?style=social&color=white)](https://github.com/h-mdm/hmdm-server/stargazers)  
  Apache-2.0 open-source Android Enterprise Mobile Device Management server and kiosk launcher enabling remote provisioning, silent APK installs, and device lockdown.

- **[NanoHUB & NanoMDM (`micromdm/nanohub`)](https://github.com/micromdm/nanohub)** [![GitHub Repo stars](https://img.shields.io/github/stars/micromdm/nanohub?style=social&color=white)](https://github.com/micromdm/nanohub/stargazers)  
  MIT-licensed Go Apple MDM and Declarative Device Management (DDM) server supporting Automated Device Enrollment (ADE/DEP) for zero-touch macOS/iOS provisioning.



- **[NetBox (`netbox-community/netbox`)](https://github.com)**  

  Apache-2.0 infrastructure resource modeling (IRM) and DCIM/IPAM source of truth tracking physical servers, racks, network circuits, and corporate IT infrastructure.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Fair-code self-hosted workflow automation platform widely used to build BetterCloud-style IT onboarding/offboarding pipelines across Slack, Google Workspace, GitHub, and Snipe-IT.



### Additional Strong Open-Source Options



- **[Zentral (`zentralopensource/zentral`)](https://github.com)** for event-driven Apple MDM and endpoint security orchestration combining NanoMDM, osquery, Santa, and Munki.

- **[FOG Project (`FOGProject/fogproject`)](https://github.com)** for GPL-3.0 network PXE boot cloning and automated bare-metal OS imaging across Windows, Linux, and macOS fleets.

- **[Netboot.xyz (`netbootxyz/netboot.xyz`)](https://github.com)** for an Apache-2.0 iPXE network provisioning menu booting and installing dozens of operating systems over HTTP/HTTPS.

- **[RustDesk (`rustdesk/rustdesk`)](https://github.com)** for an AGPL-3.0 self-hosted remote desktop and IT helpdesk support tool replacing TeamViewer and AnyDesk.

- **[osquery (`osquery/osquery`)](https://github.com)** for SQL-powered endpoint visibility and compliance auditing across macOS, Windows, and Linux workstations.



**Frameworks for building custom systems**: Combine **Authentik / Keycloak** (for SSO, MFA & SCIM directory) with **Fleet + NanoHUB + Headwind MDM** (for zero-touch multi-OS MDM), **Snipe-IT / GLPI** (for ITAM hardware tracking), **MeshCentral / RustDesk** (for remote IT support), and **n8n** (for onboarding/offboarding automation) for a complete, self-hosted Rippling/JumpCloud IT cloud.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-IT-Management-Provisioning-Cloud&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-IT-Management-Provisioning-Cloud&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IT-Management-Provisioning-Cloud&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IT-Management-Provisioning-Cloud&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-IT-Management-Provisioning-Cloud**! If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your IT, SecOps, and platform engineering teams

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.
