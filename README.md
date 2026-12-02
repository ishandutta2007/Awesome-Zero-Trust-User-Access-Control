<p align="center">
  <img src="assets/banner.svg" alt="Awesome Zero Trust User Access Control — Curated ZTNA, BeyondCorp & Identity-Aware Access Tools" width="100%" />
</p>

<h1 align="center">🔐 Awesome Zero Trust User Access Control</h1>

<p align="center">
  <strong>Curated Directory of Enterprise SaaS ZTNA Platforms &amp; Open-Source Identity-Aware Access Control Projects</strong><br />
  <em>Zero Trust Architecture (ZTA) • Zero Trust Network Access (ZTNA) • BeyondCorp • Identity-Aware Proxies (IAP) • Self-Hosted PAM &amp; IAM</em>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-User-Access-Control/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Zero-Trust-User-Access-Control?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Zero-Trust-User-Access-Control?style=flat-square&color=blue" alt="License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Zero-Trust-User-Access-Control/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

> **Last updated: December 2026**  
> **Zero Trust User Access Control** replaces implicit network trust (perimeter firewalls and legacy corporate VPNs) with **continuous identity verification**, **device posture attestation**, **least-privilege policy enforcement**, and **per-request authorization (RBAC/ABAC)** across web applications, SSH servers, Kubernetes clusters, databases, and AI agent workflows.

Whether you are evaluating commercial **SaaS Zero Trust Network Access (ZTNA)** vendors (such as **Google BeyondCorp Enterprise**, **Palo Alto Prisma Access**, **Zscaler Private Access**, **Okta**, **Cloudflare Access**, **Tailscale**, **Twingate**, **Teleport**, and **StrongDM**) or deploying **open-source self-hosted zero trust infrastructure** (**Headscale**, **Keycloak**, **NetBird**, **Authelia**, **Authentik**, **OpenZiti**, **Pomerium**, **Octelium**, **Warpgate**, and **OPA**), this curated resource compares pricing, free-tier limits, company scale, and live GitHub adoption.

---

## 🧭 Table of Contents

- [📊 Sector Overview & Market Dynamics](#sector-overview)
- [☁️ SaaS / Hosted Zero Trust Platforms](#saas-platforms)
- [🛠️ Open-Source Zero Trust GitHub Projects](#open-source-projects)
- [🧱 Reference Stacks for Self-Hosted Zero Trust](#reference-stacks)
- [🤝 How to Contribute](#how-to-contribute)
- [💖 Support](#support)
- [📈 Star History](#star-history)
- [⚠️ Disclaimer](#disclaimer)

---

<a id="sector-overview"></a>
## 📊 Sector Overview & Market Dynamics

The pure-play **Zero Trust Network Access (ZTNA)** market is estimated at **$1.62B–$2.8B in 2026** (expanding at roughly **22%–25% CAGR**), operating inside a broader **$30B–$47B+ Zero Trust Security and SASE** ecosystem. The sector is **moderately concentrated at the enterprise top**—where cloud-scale SASE/SSE platforms like Palo Alto Networks, Zscaler, Cloudflare, Okta, and Google bundle ZTNA with identity, secure web gateways, and browser security—yet **remains fragmented across developer, infrastructure, and self-hosted niches**, where specialized challengers (Tailscale, Twingate, Teleport) and open-source control planes prevent a single winner-take-all monopoly.

---

<a id="saas-platforms"></a>
## ☁️ SaaS / Hosted Zero Trust Platforms

*Sorted descending by company scale (annual revenue or private valuation).*

| Platform | Core Focus & Architecture | Company Size (Revenue / Valuation) | Starting Paid Pricing | Free Tier / Free Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Google BeyondCorp Enterprise](https://cloud.google.com/beyondcorp)** *(Chrome Enterprise Premium)* | Context-aware zero trust access for GCP, SaaS, and on-prem apps via browser enforcement, app connectors, and endpoint posture checks. | **$402.84B** annual revenue *(Alphabet FY2025; ~$471B TTM 2026)* | **$6 / user / month** *(Chrome Enterprise Premium baseline tier)* | **60-day free trial** supporting up to **5,000 users** *(plus $300 new-customer GCP trial credits)* |
| **[Palo Alto Prisma Access](https://www.paloaltonetworks.com/prisma/access)** | Cloud-delivered SASE & ZTNA 2.0 platform enforcing default-deny policies using User-ID, App-ID, and Device-ID inspection. | **$11.48B** annual revenue *(Palo Alto Networks FY2026)* | **$110 / user / year** *(~$9.17/mo SWG entry)*; **$120 / user / year** *($10/mo ZTNA Edition)* | **30-day PoC free trial** via vendor/AWS Marketplace partner offer *(15-day VM-Series & 30-day Prisma Browser add-on trials)* |
| **[Zscaler Private Access (ZPA)](https://www.zscaler.com/)** | Cloud-delivered ZTNA / Software-Defined Perimeter (SDP) isolating private applications behind outbound-only App Connectors. | **$3.35B** annual revenue *(Zscaler FY2026)* | **$72 / user / year** *(~$6.00/mo ZPA Essentials starting tier; $72–$140/user/yr by volume)* | **14–30 day guided PoC free trial** with temporary enterprise tenant, App Connectors, and SSO testing |
| **[Okta](https://www.okta.com/)** *(Workforce Identity Cloud)* | Enterprise IAM control plane with adaptive MFA, SSO, Universal Directory, lifecycle governance, and AI agent identity controls. | **$2.92B** annual revenue *(Okta FY2026)* | **$6 / user / month** *(Starter plan, billed annually; ~$1,500/yr contract floor)* | **30-day free trial** for up to **100 pilot users** *(Developer Free tier allows up to 15,000 MAUs for test apps)* |
| **[Cloudflare Access (Zero Trust)](https://www.cloudflare.com/zero-trust/)** | Global edge identity-aware proxy enforcing per-request identity, device posture, MFA, approval flows, and remote browser isolation. | **$2.17B** annual revenue *(FY2025; ~$2.73B TTM 2026)* | **$7 / user / month** *(Pay-as-you-go plan; 30-day log retention, unlimited users)* | **Free forever up to 50 users**, 24-hour log retention, 2 CASB integrations, 2 DLP profiles, and 10 DEX tests |
| **[Tailscale](https://tailscale.com/)** | WireGuard-based zero-trust mesh VPN authenticating every node via IdP SSO with default-deny ACLs, SSH, and exit nodes. | **$1.5B** valuation *(Series C Apr 2025; ~$19M–$45M est. ARR)* | **$8 / user / month** *(Standard plan; up to 10 ACL groups & team management)* | **Free forever** Personal plan for up to **6 users**, unlimited personal devices, **50 tagged servers**, and **3 ACL groups** |
| **[Teleport](https://goteleport.com/)** | Identity-native infrastructure access plane for SSH, Kubernetes, databases, RDP, and internal web apps using short-lived certificates. | **$1.1B** valuation *(Series C; ~$1.9B secondary market 2026)* | **$15 / user / month** *(team benchmark)*; **$50,000 / year** minimum Enterprise Cloud annual contract | **14-day free trial** on Teleport Enterprise Cloud *(unlimited self-hosted OSS Community Edition available)* |
| **[Twingate](https://www.twingate.com/)** | Resource-level ZTNA platform & Identity Firewall delivering just-in-time access to users, services, and AI agents with zero exposed ports. | **$400M** valuation *(Series B; ~$12M–$13M est. ARR)* | **$5 / user / month** *(Teams plan, up to 100 users; $10/user/mo Business up to 500 users)* | **Free forever** Starter plan for up to **5 users** and **50 protected resources** with split-tunnel peer-to-peer ZTNA |
| **[StrongDM](https://www.strongdm.com/)** | Policy-driven Privileged Access Management (PAM) & zero-trust control plane for servers, databases, Kubernetes, and cloud consoles. | **~$16M** est. ARR *($96M funding; acquired by Delinea Mar 2026)* | **$50 / user / month** *(all-inclusive starting tier, billed annually; up to $70/user/mo)* | **14-day self-serve free trial** *(no credit card required; full server, database, and Kubernetes access plane evaluation)* |

---

<a id="open-source-projects"></a>
## 🛠️ Open-Source Zero Trust GitHub Projects

*Sorted descending by GitHub Stars_Count. Click any Stars_Badge to open that repository's stargazers page.*

- **[Headscale](https://github.com/juanfont/headscale)** [![GitHub_Stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers) — Open-source, self-hosted implementation of the Tailscale control server (`BSD-3-Clause`), enabling WireGuard mesh networking with OIDC identity integration and granular ACLs without relying on a hosted coordination plane.
- **[Tailscale (OSS Client)](https://github.com/tailscale/tailscale)** [![GitHub_Stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers) — Open-source WireGuard-based zero-trust node client (`BSD-3-Clause`) supporting identity-based authentication, MagicDNS, Tailscale SSH, and NAT traversal across Linux, macOS, Windows, and containers.
- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers) — Industry-standard open-source Identity and Access Management (IAM) server (`Apache-2.0`) providing OIDC, OAuth 2.0, SAML 2.0, MFA, passkeys, and fine-grained authorization backing zero-trust proxies.
- **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers) — Peer-to-peer WireGuard zero-trust overlay network with SSO, MFA, posture checks, and granular network ACLs; offers a fully self-hostable control plane as an open-source alternative to Tailscale and Twingate.
- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers) — Lightweight, OpenID Certified authentication and authorization portal (`Apache-2.0`) for reverse proxies (Traefik, Nginx, Caddy, HAProxy) with TOTP, WebAuthn/passkeys, and per-route access policies.
- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers) — Self-hosted identity provider and zero-trust forward-auth/proxy outpost supporting OIDC, SAML, LDAP, SCIM, and flexible policy flows for protecting internal web applications.
- **[Teleport Community](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers) — Open-source infrastructure access plane (`AGPL-3.0`) for SSH, Kubernetes, databases, and web apps using short-lived cryptographic certificates and session recording *(Community edition includes GitHub SSO; OIDC/SAML and device trust are Enterprise features)*.
- **[Nebula](https://github.com/slackhq/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers) — Scalable overlay networking tool created at Slack (`MIT`) using mutual certificate-based cryptographic identities, Noise protocol encryption, and group-based security firewalls across multi-cloud hosts.
- **[Ory Hydra](https://github.com/ory/hydra)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/hydra?style=social&color=white)](https://github.com/ory/hydra/stargazers) — High-throughput, OpenID Certified OAuth 2.1 and OIDC server written in Go (`Apache-2.0`) designed for zero-trust API gateways and custom identity stacks.
- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers) — Cloud-native, multi-tenant IAM and zero-trust identity infrastructure (`AGPL-3.0`) featuring event-sourced audit trails, OIDC/SAML, passkeys, and B2B delegated RBAC.
- **[OAuth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy)** [![GitHub_Stars](https://img.shields.io/github/stars/oauth2-proxy/oauth2-proxy?style=social&color=white)](https://github.com/oauth2-proxy/oauth2-proxy/stargazers) — Battle-tested reverse proxy and middleware (`MIT`) that enforces OIDC/OAuth2 authentication with Google, Microsoft Entra ID, GitHub, or Keycloak in front of internal services and Kubernetes Ingress.
- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub_Stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers) — UI-first open-source IAM, SSO, and MCP/AI-agent gateway (`Apache-2.0`) supporting OAuth 2.0, OIDC, SAML, LDAP, SCIM, WebAuthn, and MFA.
- **[Ory Kratos](https://github.com/ory/kratos)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers) — Headless, API-first identity and user management system in Go (`Apache-2.0`) supporting passkeys, MFA/TOTP, magic links, and zero-trust session verification.
- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) — CNCF graduated general-purpose policy engine (`Apache-2.0`) using Rego to enforce fine-grained, context-aware zero-trust authorization across microservices, Envoy, Kubernetes, and APIs.
- **[smallstep `step-ca`](https://github.com/smallstep/certificates)** [![GitHub_Stars](https://img.shields.io/github/stars/smallstep/certificates?style=social&color=white)](https://github.com/smallstep/certificates/stargazers) — Private certificate authority (`Apache-2.0`) for automated short-lived X.509 mTLS certificates, ACME, and OIDC-backed SSH single sign-on.
- **[Warpgate](https://github.com/warp-tech/warpgate)** [![GitHub_Stars](https://img.shields.io/github/stars/warp-tech/warpgate?style=social&color=white)](https://github.com/warp-tech/warpgate/stargazers) — Smart, transparent SSH, HTTPS, Kubernetes, PostgreSQL, and MySQL bastion/PAM (`Apache-2.0`) in Rust with OIDC SSO, session recording, and zero client-side agent requirements.
- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers) — Identity- and context-aware BeyondCorp reverse proxy (`Apache-2.0`) evaluating every HTTP/TCP request against OIDC/SAML identity, group membership, and device posture.
- **[Cerbos](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers) — Stateless, decoupled authorization engine (`Apache-2.0`) for enforcing contextual RBAC/ABAC policies across applications, gateways, and AI agents.
- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers) — Complete, fully open-source zero-trust programmable overlay network (`Apache-2.0`) with cryptographic endpoint identities, outbound-only dark services, and embeddable zero-trust SDKs.
- **[Octelium](https://github.com/octelium/octelium)** [![GitHub_Stars](https://img.shields.io/github/stars/octelium/octelium?style=social&color=white)](https://github.com/octelium/octelium/stargazers) — Unified, self-hosted zero-trust secure access platform (`AGPL-3.0`) combining ZTNA/BeyondCorp, remote access VPN, API/MCP gateway, and secure tunneling without a proprietary cloud control plane.
- **[HashiCorp Boundary](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers) *(Archived)* — Identity-based access management for dynamic infrastructure, providing just-in-time session brokering for SSH, RDP, and databases.
- **[SPIFFE / SPIRE](https://github.com/spiffe/spire)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers) — CNCF graduated runtime environment (`Apache-2.0`) issuing verifiable cryptographic identities (SVIDs) for workloads and services in zero-trust architectures.
- **[Cedar Policy](https://github.com/cedar-policy/cedar)** [![GitHub_Stars](https://img.shields.io/github/stars/cedar-policy/cedar?style=social&color=white)](https://github.com/cedar-policy/cedar/stargazers) — Fast, formally verifiable authorization policy language and evaluation engine (`Apache-2.0`) for fine-grained RBAC and ABAC access control.
- **[Hoop.dev](https://github.com/hoophq/hoop)** [![GitHub_Stars](https://img.shields.io/github/stars/hoophq/hoop?style=social&color=white)](https://github.com/hoophq/hoop/stargazers) — Open-source runtime access gateway (`MIT`) for databases, infrastructure, and AI agents featuring sensitive data masking and destructive command blocking.

---

<a id="reference-stacks"></a>
## 🧱 Reference Stacks for Self-Hosted Zero Trust

- 🌐 **BeyondCorp Web & API Access:** Pair **Pomerium** or **Authelia + Traefik/Nginx** with **Keycloak** or **Authentik** as your OIDC IdP, backed by **OPA** or **Cerbos** for fine-grained ABAC.
- 🛡️ **Zero-Trust Mesh & Private Overlay:** Deploy **Headscale + Tailscale**, **NetBird**, or **OpenZiti** for encrypted peer-to-peer connectivity with zero open inbound firewall ports.
- 🖥️ **Privileged Infrastructure & SSH/DB Access:** Use **Teleport Community** or **Warpgate** with **smallstep `step-ca`** for short-lived certificates and full session auditing.

---

<a id="how-to-contribute"></a>
## 🤝 How to Contribute

1. Fork this repository.
2. Add or update entries in `README.md` following the existing table or star-sorted list format.
3. For SaaS entries, include verifiable starting pricing, specific free-tier/trial limits, and company scale. For open-source entries, include the GitHub link, stargazers badge, license, and concise factual summary.
4. Submit a Pull Request with a brief explanation.

⭐ **Star this repository** if you find it useful!

---

<a id="support"></a>
## 💖 Support

Thank you for checking out **Awesome Zero Trust User Access Control**! Maintaining accurate pricing tiers, free-tier limits, and open-source project tracking takes ongoing effort.

If this repository helped you evaluate a ZTNA platform or build a self-hosted zero trust stack, please consider supporting the project:

- ⭐ **Star** this repository so more engineers and teams can discover it.
- 🍴 **Fork** it to customize or contribute new tools and updates via Pull Requests.
- 📣 **Share** it with your security, platform, DevOps, and homelab communities.
- ☕ **Buy me a coffee / Sponsor** on the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007):

<p align="left">
  <a href="https://github.com/sponsors/ishandutta2007">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee%20%2F%20Sponsor-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor ishandutta2007 on GitHub Sponsors" />
  </a>
</p>

---

<a id="star-history"></a>
## 📈 Star History

<!-- [![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Zero-Trust-User-Access-Control&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Zero-Trust-User-Access-Control&type=date&legend=top-left) -->
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Trust-User-Access-Control&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Trust-User-Access-Control&type=date&legend=top-left)

---

<a id="disclaimer"></a>
## ⚠️ Disclaimer

- This is a **community-curated** directory — neither exhaustive nor a vendor endorsement.
- Pricing, free-tier quotas, and revenue/valuation figures reflect publicly available disclosures and estimates as of 2025–2026 and are subject to change by vendors.
- Evaluate Zero Trust platforms against your organization's compliance requirements (**SOC 2, ISO 27001, HIPAA, FedRAMP**); self-hosted stacks require internal ownership of patching, key rotation, and security audits.
- Open-source editions may gate enterprise SSO (OIDC/SAML) or device-trust capabilities behind commercial licenses — verify feature parity before production rollout.

---

**Built for security engineers, platform teams, homelab operators, and developers implementing identity-aware access without vendor lock-in.**
