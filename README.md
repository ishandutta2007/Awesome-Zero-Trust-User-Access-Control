# Awesome-Zero-Trust-User-Access-Control

## Top Zero Trust User Access Control Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Identity-Aware Access, ZTNA & BeyondCorp Architectures*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust User Access Control**. These tools enforce identity-based, context-aware access to applications and infrastructure—eliminating implicit trust based on network location and replacing it with continuous verification, least-privilege policies, and per-request authorization.

**Examples** include Cloudflare Access, Okta, Tailscale, Twingate, Teleport, Google BeyondCorp Enterprise, Zscaler Private Access, Palo Alto Prisma Access, Pomerium, StrongDM, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting zero trust access planes, transparent policy engines, and privacy-respecting identity-aware proxies—ideal for security teams, homelab operators, and developers building vendor-neutral access infrastructure without per-seat SaaS pricing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Access (Zero Trust)](https://www.cloudflare.com/zero-trust/)**  
  Identity-aware proxy that sits in front of internal applications, evaluating policies per request based on identity, device posture, and context; supports MFA, approval workflows, and browser isolation [citation:2].

- **[Okta](https://www.okta.com/)**  
  Identity and access management platform serving as a central control plane for workforce and customer identity, with adaptive MFA, lifecycle management, and governance; increasingly extended to govern AI agent identities [citation:3][citation:14].

- **[Tailscale](https://tailscale.com/)**  
  WireGuard-based mesh VPN that authenticates every connection through identity providers and enforces granular ACLs; default-deny by design, with exit nodes, SSH, and self-hosted control plane option via Headscale [citation:4][citation:15].

- **[Twingate](https://www.twingate.com/)**  
  Zero trust access platform with Identity Firewall extending privileged access to users, services, and AI agents; just-in-time permissions based on identity, device posture, and context, with no public endpoints exposed [citation:5].

- **[Teleport](https://goteleport.com/)**  
  Identity-aware access plane for SSH, Kubernetes, databases, RDP, and web apps using short-lived certificates; includes session recording and audit, with an open-source Community edition and enterprise Cloud option [citation:1][citation:6].

- **[Google BeyondCorp Enterprise](https://cloud.google.com/beyondcorp)**  
  Google's zero trust solution for secure access to GCP and on-prem applications, with app connectors, client connectors for non-web apps, and context-aware access policies [citation:7].

- **[Zscaler Private Access (ZPA)](https://www.zscaler.com/)**  
  Cloud-delivered ZTNA/SDP solution that forms a virtual boundary around private applications, enforcing least-privilege access based on identity and context without exposing apps to the internet [citation:8].

- **[Palo Alto Prisma Access](https://www.paloaltonetworks.com/prisma/access)**  
  Cloud-delivered security platform with ZTNA Connector for private app access; denies all traffic by default and enforces policy based on User-ID, App-ID, and Device-ID constructs [citation:9].

- **[StrongDM](https://www.strongdm.com/)**  
  Identity-aware access platform providing unified control over servers, databases, Kubernetes, and cloud services, with entitlement visibility, resource discovery, and just-in-time access for Microsoft Cloud [citation:10].

## Open-Source GitHub Projects

- **[OpenZiti](https://github.com/openziti/ziti)**  
  The most complete fully open-source zero trust networking platform (Apache 2.0, including control plane); cryptographic identity per endpoint, policy-based service authorization, outbound-only connections, and SDKs for embedding zero trust directly into applications [citation:1].

- **[Pomerium](https://github.com/pomerium/pomerium)**  
  Identity-aware reverse proxy providing per-request authorization against OIDC/SAML identity providers; supports context-aware policies (identity, group, device), Kubernetes ingress, and continuous verification rather than one-time session gates [citation:1].

- **[Teleport Community](https://github.com/gravitational/teleport)**  
  Open-source access plane for SSH, Kubernetes, databases, and web apps using short-lived certificates; Community edition supports GitHub SSO, while OIDC/SAML and device trust are enterprise features [citation:1][citation:12].

- **[Octelium](https://github.com/octelium/octelium)**  
  Self-hosted unified zero trust platform that functions as a modern remote access VPN, ZTNA/BeyondCorp implementation, and secure tunnel alternative to ngrok/Cloudflare Tunnel; fully open source with no proprietary cloud control plane [citation:11].

- **[Headscale](https://github.com/juanfont/headscale)**  
  Open-source, self-hosted implementation of the Tailscale control server; enables WireGuard-based mesh networking with ACLs and identity integration without relying on Tailscale's hosted coordination service [citation:4][citation:15].

- **[Authelia](https://github.com/authelia/authelia)**  
  Lightweight companion for identity-aware proxies, providing authentication and authorization for small deployments; often paired with reverse proxies like Traefik or Nginx for zero trust-style web app protection [citation:1].

- **[HashiCorp Boundary](https://github.com/hashicorp/boundary)**  
  Identity-based access management for human-to-machine access, providing just-in-time credentials and session brokering for infrastructure resources.

- **[NetBird](https://github.com/netbirdio/netbird)**  
  WireGuard-based overlay network with SSO, MFA, and granular access policies; positioned as an open-source alternative to Tailscale and Twingate with a self-hostable control plane.

### Additional Strong Open-Source Options

- **Keycloak** — Open-source identity and access management (OIDC/SAML) often used as the identity provider backing zero trust proxies.
- **Ory Hydra / Ory Kratos** — Open-source OAuth2/OIDC and identity management components for building custom zero trust stacks.
- **Traefik ForwardAuth** — Middleware pattern for integrating identity-aware authentication into reverse proxies, commonly paired with Authelia.
- **OpenVPN / WireGuard** — Lower-level VPN primitives that form the transport layer for overlay-based zero trust tools, though they lack identity-aware policy on their own.

**Frameworks for building custom systems**: Combine **OpenZiti** for protocol-agnostic zero trust overlay (if you need TCP/SSH/non-HTTP), **Pomerium** or **Authelia** for web application fronting with OIDC, **Headscale** for self-hosted mesh VPN, and **Keycloak** as the identity provider. For infrastructure access, **Teleport Community** handles SSH/Kubernetes with session recording. Deploy on Kubernetes with **cert-manager** for certificate automation.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Zero trust tools must be evaluated against your organization's compliance requirements (SOC 2, HIPAA, FedRAMP, etc.); self-hosted solutions require you to assume responsibility for security audits and patching.
- Open-source editions often lack enterprise features (OIDC/SAML in Teleport Community, for example); verify feature parity before committing to a stack [citation:12].
- WireGuard-based mesh tools (Tailscale, Headscale, NetBird) require careful key management and ACL review; default configurations may not suit all threat models.

---

**Made for security engineers, platform teams, homelab operators, and developers building identity-aware access without per-seat SaaS lock-in.**  
Let's make zero trust access control more open, auditable, and self-hostable.
