# Awesome-IT-Management-Provisioning-Cloud

# Awesome-IT-Management-Provisioning-Cloud

# Top IT Management & Provisioning Cloud Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Zero-Touch Device Provisioning, Identity & SSO/SCIM Lifecycle Management, IT Asset Management (ITAM) & Unified Endpoint Management (UEM)*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Management & Provisioning Clouds**. These systems automate the entire employee IT lifecycle—from zero-touch laptop and mobile hardware provisioning, MDM security policies, and OS/app deployments to automated SSO/SCIM SaaS account onboarding, role-based access control, IT asset inventory (ITAM), and instant one-click offboarding.

**Examples** include Rippling IT Cloud, JumpCloud, Okta, Kandji, Jamf Pro, Microsoft Intune, BetterCloud, Electric, Addigy, and Firstbase (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source Identity Providers & SSO/SCIM directory clouds (Keycloak, Authentik, Zitadel, FreeIPA, Kanidm), unified endpoint & Apple/Android MDM servers (Fleet, NanoHUB, Headwind MDM, Munki), IT asset & hardware lifecycle management (Snipe-IT, GLPI, NetBox), and automated configuration/provisioning engines (Ansible, Semaphore UI, Tactical RMM) — ideal for IT administrators, platform engineers, and SecOps teams building self-hosted IT clouds.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Rippling IT Cloud](https://rippling.com)**  
  Unified workforce-connected IT cloud automating zero-touch laptop shipping, MDM policy enforcement, SSO/SCIM app provisioning, and one-click employee offboarding.

- **[JumpCloud](https://jumpcloud.com)**  
  Open directory platform uniting cloud LDAP/RADIUS, SSO, MFA, SCIM user provisioning, and cross-OS device management (macOS, Windows, Linux, iOS, Android).

- **[Okta (Workforce Identity Cloud)](https://okta.com)**  
  Enterprise identity and access management platform automating SSO, adaptive MFA, Universal Directory, and automated SCIM lifecycle provisioning across thousands of SaaS apps.

- **[Kandji](https://kandji.io)**  
  Apple-focused MDM and endpoint security platform delivering zero-touch Automated Device Enrollment (ADE), CIS compliance templates, and automated app patching.

- **[Jamf Pro](https://jamf.com)**  
  Enterprise Apple ecosystem management platform offering zero-touch macOS/iOS/iPadOS deployment, Declarative Device Management (DDM), and self-service app catalogs.

- **[Microsoft Intune](https://microsoft.com)**  
  Cloud-native Unified Endpoint Management (UEM) suite managing Windows Autopilot provisioning, Android Enterprise, iOS/macOS, and Entra ID conditional access.

- **[BetterCloud](https://bettercloud.com)**  
  SaaS Operations (SaaSOps) management platform automating user onboarding/offboarding workflows, SaaS license reclamation, and shadow IT governance.

- **[Electric](https://electric.ai)**  
  Centralized IT management platform combining hardware procurement/retrieval, device MDM, app provisioning, and real-time employee IT support.

- **[Addigy](https://addigy.com)**  
  Multi-tenant cloud Apple MDM and live RMM platform engineered for distributed IT teams and Managed Service Providers (MSPs).

- **[Firstbase](https://firstbase.com)**  
  Physical IT asset lifecycle and remote equipment provisioning platform automating global laptop procurement, MDM pre-configuration, storage, and offboarding retrieval.

## Open-Source GitHub Projects

- **[Authentik (`goauthentik/authentik`)](https://github.com)**  
  MIT-licensed open-source Identity Provider (Okta/JumpCloud alternative) supporting SAML, OAuth2/OIDC, LDAP, RADIUS, SCIM user provisioning, and reverse-proxy outpost auth.

- **[Keycloak (`keycloak/keycloak`)](https://github.com)**  
  CNCF open-source Identity and Access Management server providing enterprise SSO, identity brokering, LDAP/Active Directory federation, passkeys, and fine-grained RBAC.

- **[Zitadel (`zitadel/zitadel`)](https://github.com)**  
  Apache-2.0 cloud-native identity infrastructure written in Go offering multi-tenant SSO, OIDC/SAML, passkeys, audit trails, and self-service user portals.

- **[Fleet (`fleetdm/fleet`)](https://github.com)**  
  MIT-licensed open-source device management and osquery telemetry platform managing macOS, Windows, Linux, iOS, Android, and ChromeOS fleets via GitOps.

- **[Snipe-IT (`grokability/snipe-it`)](https://github.com)**  
  AGPL-3.0 industry-standard open-source IT Asset Management (ITAM) system tracking laptops, mobile devices, software licenses, accessories, and employee check-in/out lifecycles.

- **[GLPI (`glpi-project/glpi`)](https://github.com)**  
  GPL-2.0 comprehensive open-source IT Asset Management (ITAM), CMDB, and ITSM service desk suite with automated hardware/software inventory agents and MDM plugins.

- **[NanoHUB & NanoMDM (`micromdm/nanohub`)](https://github.com)**  
  MIT-licensed Go Apple MDM and Declarative Device Management (DDM) server supporting Automated Device Enrollment (ADE/DEP) for zero-touch macOS/iOS provisioning.

- **[Headwind MDM (`h-mdm/hmdm-server`)](https://github.com)**  
  Apache-2.0 open-source Android Enterprise Mobile Device Management server and kiosk launcher enabling remote provisioning, silent APK installs, and device lockdown.

- **[Munki (`munki/munki`)](https://github.com)**  
  Apache-2.0 open-source macOS managed software installation, self-service app catalog, and automated patch management platform.

- **[FreeIPA (`freeipa/freeipa`)](https://github.com)**  
  GPL-3.0 integrated identity, policy, and audit suite for Linux/Unix environments combining 389 Directory Server, MIT Kerberos, NTP, DNS, and Dogtag PKI.

- **[Kanidm (`kanidm/kanidm`)](https://github.com)**  
  MPL-2.0 modern, security-focused identity management platform written in Rust providing OAuth2/OIDC, SSH key distribution, RADIUS, and Linux PAM/NSS integration.

- **[LLDAP (`lldap/lldap`)](https://github.com)**  
  GPL-3.0 lightweight, easy-to-configure authentication LDAP server written in Rust for centralizing user directories across self-hosted IT apps.

- **[Ansible (`ansible/ansible`) & Semaphore UI (`semaphoreui/semaphore`)](https://github.com)**  
  GPL-3.0 / MIT agentless IT provisioning and configuration automation engine paired with Semaphore UI for scheduled and webhook-triggered server/workstation setup.

- **[MeshCentral (`Ylianst/MeshCentral`)](https://github.com)**  
  Apache-2.0 full-featured self-hosted remote monitoring and management (RMM) server supporting remote desktop, terminal, file transfer, and Intel AMT out-of-band management.

- **[Tactical RMM (`amidaware/tacticalrmm`)](https://github.com)**  
  AGPL-3.0 remote monitoring and management platform built on Django, Vue, and MeshCentral offering automated script execution, patch management, and hardware/software inventory.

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

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
