# Zero Trust Architectures – Non-AI Systems, Agentic AI Systems, and Agentic AI Inside Non-AI Systems

Scope: zero trust (ZT) architecture for (1) conventional systems, (2) agentic AI systems, and (3) agentic AI embedded in conventional systems. For each system type: trust boundaries, subjects and resources, where to put policy enforcement points (PEPs), the signals for policy decisions, key controls, maturity steps, common mistakes, and resources. Domain-specific overlays follow each part.
Companion docs: `claude/zero-trust-ai-agents-lab-plan.md` (hands-on lab, controls C1–C15), `claude/security-standards-and-rfcs-for-developers.md`, `claude/threat-modeling-frameworks-resources.md`, `claude/real-world-attacks-on-agentic-ai-systems.md`.
Last update: 27 Dec 2026.

## How to use this doc

- Read Part 0 first. It defines the common model and vocabulary.
- Then go to the system type you design or assess (Part 1, 2 or 3). Each system type has the same layout so that you can compare them.
- Section IDs (for example **N-4**, **A-3**, **H-2**) are stable. Use them in assessment reports.
- **(check)** = I did not confirm the exact date, version or URL.
- Standards status is as of Dec 2026. Key current facts:
  - NIST SP 800-207 is still the August 2020 final.
  - NIST SP 1800-35 (implementation guide) is final (June 2025).
  - NSA published its Zero Trust Implementation Guidelines (ZIGs) in Jan 2026.
  - The MCP specification 2026-07-28 is current.
  - The IETF agent identity draft (AIMS) is a WIMSE working-group draft.

## Contents

- Part 0 – Common zero trust model
- Part 1 – Non-AI systems (N-1 to N-16) + domain overlays
- Part 2 – Agentic AI systems (A-0 to A-8) + agent archetypes + domain overlays
- Part 3 – Agentic AI inside non-AI systems (H-0 to H-8) + domain overlays
- Part 4 – Assessment checklist for Intrucept engagements
- Part 5 – Master resource list and open-source tools
- Part 6 – Open problems

---

# Part 0 – Common zero trust model

## 0.1 Principles (NIST SP 800-207 tenets, short form)

1. All data sources and computing services are resources.
2. All communication is secured, whatever the network location.
3. Access is granted per session, per resource.
4. Access is decided by dynamic policy: identity of the subject, state of the device or workload, behavior, environment.
5. The enterprise monitors the integrity and security posture of all owned assets.
6. Authentication and authorization are dynamic and strictly enforced before access.
7. The enterprise collects as much information as possible about assets, network and communications, and uses it to improve security.

Short form used in practice: **never trust by location, verify explicitly every time, give least privilege, assume breach.**

## 0.2 Logical components

| Component | Role | Examples |
|---|---|---|
| Policy Engine (PE) | Makes the access decision | OPA, Cedar, OpenFGA, IdP conditional access engine |
| Policy Administrator (PA) | Creates or ends the session; issues tokens or credentials | IdP, token service, SPIRE server, ZTNA controller |
| Policy Enforcement Point (PEP) | Lets the request through or blocks it | API gateway, service mesh sidecar, ZTNA connector, MCP gateway, database proxy |
| Policy Information Points (PIPs) | Supply signals | EDR/device posture, threat intel, SIEM/UEBA risk score, data catalog labels, CMDB, HR system |

PE + PA = Policy Decision Point (PDP).

## 0.3 Pillars and maturity

| Model | Pillars | Maturity stages |
|---|---|---|
| CISA ZT Maturity Model v2.0 (2023) | Identity, Devices, Networks, Applications and Workloads, Data + cross-cutting: Visibility and Analytics, Automation and Orchestration, Governance | Traditional → Initial → Advanced → Optimal |
| US DoD (now DoW) ZT Strategy and Reference Architecture v2.0 | User, Device, Application and Workload, Data, Network and Environment, Automation and Orchestration, Visibility and Analytics | Target level (FY2027) → Advanced level; 152 activities |
| NSA Zero Trust Implementation Guidelines (ZIGs), Jan 2026 | Same 7 pillars; Primer, Discovery, Phase One, Phase Two (target level), later phases to follow | Phased, modular activities |

## 0.4 Deployment approaches (NIST SP 800-207 §3)

- **Enhanced identity governance (EIG):** identity and attributes are the main policy input. Best for SaaS and cloud.
- **Micro-segmentation:** gateways, host firewalls or service mesh around small groups of resources.
- **Software-defined perimeter (SDP) / ZTNA:** the network is hidden until the subject is authenticated (overlay).

Most real architectures use all three.

## 0.5 Core resources (all parts)

| Resource | Type |
|---|---|
| ★ NIST SP 800-207 Zero Trust Architecture (2020) – https://csrc.nist.gov/pubs/sp/800/207/final | Standard |
| ★ NIST SP 1800-35 Implementing a Zero Trust Architecture (final, June 2025; 19 example builds, 24 collaborators) – https://www.nccoe.nist.gov/projects/implementing-zero-trust-architecture | Practice guide |
| NIST SP 800-207A Access control for cloud-native applications in multi-cloud environments (2023) | Standard |
| NIST CSWP "Planning for a Zero Trust Architecture: A Starting Guide for Administrators" (2021) | Guide |
| ★ CISA Zero Trust Maturity Model v2.0 – https://www.cisa.gov/zero-trust-maturity-model | Model |
| ★ NSA Zero Trust Implementation Guidelines (Primer, Discovery, Phase One, Phase Two – Jan 2026) and NSA pillar CSIs (User, Device, Network and Environment, Data, Application and Workload, Visibility and Analytics, Automation and Orchestration) | Guide |
| DoD Zero Trust Strategy (2022) and Reference Architecture v2.0 | Model |
| OMB M-22-09 Federal Zero Trust Strategy (2022) | Policy |
| UK NCSC – Zero trust architecture design principles | Guide |
| John Kindervag – "No More Chewy Centers" (Forrester, 2010) | Paper |
| Google – BeyondCorp papers (;login:, 2014–2017) and BeyondProd (2019) | Paper |
| Gilman, Barth, et al. – *Zero Trust Networks*, 2nd ed. (O'Reilly, 2024) | Book |
| Garbis & Chapman – *Zero Trust Security: An Enterprise Guide* (2021) | Book |
| George Finney – *Project Zero Trust* (2022) | Book |
| CSA Software-Defined Perimeter Specification v2 | Spec |

---

# Part 1 – Zero trust for non-AI systems

## 1.0 Layout used for each system type

**Subjects · Resources · Trust boundaries · PEP placement · Decision signals · Key controls · Maturity path · Common mistakes · Resources**

## N-1 Enterprise workforce IT (users, endpoints, SaaS)

- **Subjects:** employees, contractors, admins. **Resources:** SaaS apps, internal web apps, file shares, email.
- **Trust boundaries:** user ↔ IdP; device ↔ management plane; IdP ↔ each SaaS (federation trust).
- **PEPs:** IdP conditional access; identity-aware proxy / ZTNA for internal apps; CASB/SSE for SaaS; endpoint agent.
- **Signals:** phishing-resistant MFA result, device compliance (MDM/EDR), location, user risk (UEBA), session risk (CAEP events).
- **Key controls:** single IdP; FIDO2/passkeys; device certificates; conditional access per app; short sessions with continuous access evaluation; SCIM provisioning and de-provisioning; remove VPN-wide network access.
- **Maturity path:** (1) inventory apps and identities → (2) SSO + MFA everywhere → (3) device posture in access decisions → (4) phishing-resistant MFA only → (5) continuous evaluation (Shared Signals/CAEP), risk-based step-up.
- **Common mistakes:** MFA that can be phished (SMS, push without number match); "trusted network" exceptions; no token-theft protection after login (session cookie replay).
- **Resources:** NIST SP 800-63-4 (2025); CISA "Implementing Phishing-Resistant MFA" fact sheet; OpenID Shared Signals Framework (SSF, CAEP, RISC); Microsoft Zero Trust deployment guides; Google BeyondCorp papers; NIST SP 1800-35 EIG builds.

## N-2 Web applications

- **Subjects:** end users (customers), browsers. **Resources:** application functions and data objects.
- **Trust boundaries:** browser ↔ edge; edge ↔ app; app ↔ data store; app ↔ third-party scripts.
- **PEPs:** WAF/edge; application authorization layer (per object, per function); database access layer.
- **Signals:** session strength, step-up status, device/bot signals, transaction risk.
- **Key controls:** OIDC login; object-level authorization on every request (not only at login); step-up for high-risk actions; CSP and subresource integrity; secure cookies (SameSite, HttpOnly, __Host-); server-side session revocation.
- **Common mistakes:** authorization only at the UI; IDOR; trusting internal headers set by the edge without verifying their source.
- **Resources:** OWASP ASVS 5.0 (V8 Authorization); OAuth 2.0 for Browser-Based Apps (RFC 10017 / BCP 212); OWASP Authorization Cheat Sheet.

## N-3 APIs (internal, partner and public)

- **Subjects:** apps, services, partners, users through apps. **Resources:** API operations and objects.
- **PEPs:** API gateway; service-level authorization middleware; fine-grained authorization service.
- **Signals:** client identity (mTLS or private_key_jwt), token audience and scope, sender-constraint proof (DPoP/mTLS), user context, rate and anomaly data.
- **Key controls:** OAuth 2.0 with RFC 9700 security BCP; sender-constrained tokens (RFC 9449 DPoP or RFC 8705 mTLS); audience restriction (RFC 8707 resource indicators); fine-grained authorization (OpenFGA/Zanzibar, Cedar, OPA); Rich Authorization Requests (RFC 9396) for high-value transactions; schema validation.
- **Common mistakes:** one broad token for all APIs; bearer tokens without binding; BOLA (broken object-level authorization).
- **Resources:** OWASP API Security Top 10; NIST SP 800-204 series; FAPI 2.0 (OpenID) for high-security APIs.

## N-4 Microservices, Kubernetes and service mesh

- **Subjects:** workloads (pods, functions). **Resources:** services, queues, data stores.
- **Trust boundaries:** pod ↔ pod; namespace ↔ namespace; cluster ↔ cloud APIs; CI ↔ cluster.
- **PEPs:** service mesh sidecar or ambient proxy (Envoy, Istio, Linkerd), eBPF network policy (Cilium), admission controller (OPA Gatekeeper, Kyverno), API server RBAC.
- **Signals:** workload identity (SPIFFE ID), image signature and provenance, namespace labels, request attributes.
- **Key controls:** SPIFFE/SPIRE workload identity; mTLS for all east-west traffic; identity-based authorization policy per service (NIST SP 800-207A "identity-tier" policies); default-deny NetworkPolicy; signed images verified at admission (Sigstore/cosign); no long-lived service account tokens; cloud access through workload identity federation.
- **Maturity path:** network policies → mTLS → identity-based L7 authorization → admission control with provenance → runtime detection (Falco, Tetragon).
- **Common mistakes:** mTLS without authorization rules (encryption only); wildcard service accounts; secrets in environment variables; open kubelet or dashboards.
- **Resources:** ★ NIST SP 800-207A; ★ NIST SP 800-204, 204A (service mesh), 204B (ABAC for microservices); SPIFFE/SPIRE docs; NSA/CISA Kubernetes Hardening Guide; Google BeyondProd; *Hacking Kubernetes* (O'Reilly).

## N-5 Public cloud (IaaS / PaaS)

- **Subjects:** humans (console/CLI), workloads, CI pipelines, third-party SaaS integrations. **Resources:** cloud control plane APIs, data services, compute.
- **PEPs:** cloud IAM; organization policies / SCPs; resource policies; VPC endpoints and private service access; cloud-native ZTNA (e.g., identity-aware proxy).
- **Key controls:** federated human access with short sessions; no static access keys (workload identity federation for CI and workloads); permission boundaries; SCP/org policy guardrails; resource-based policies with conditions (source VPC, org ID); just-in-time admin; CSPM/CIEM to find unused permissions; data perimeter (identity + resource + network).
- **Common mistakes:** long-lived keys in CI; cross-account roles with wide trust; IMDSv1; over-broad managed policies.
- **Resources:** AWS "Zero Trust on AWS" and "Data perimeters" whitepapers; Microsoft Azure Zero Trust guidance; Google Cloud BeyondCorp Enterprise / BeyondProd docs; CIS Benchmarks; Hacking the Cloud (hackingthe.cloud).

## N-6 Data platforms (databases, data lakes, warehouses, analytics)

- **Subjects:** analysts, apps, ETL jobs, BI tools. **Resources:** tables, columns, rows, files, models.
- **PEPs:** database proxy; data catalog-driven access control (tag-based); row/column security; tokenization service; DLP.
- **Signals:** data classification labels, purpose of use, user role and attributes, query risk.
- **Key controls:** data classification and labeling; attribute-based access by label; row- and column-level security; encryption with customer-managed keys and key access policies; just-in-time access for sensitive datasets; query logging and anomaly detection; masking and tokenization.
- **Common mistakes:** shared service accounts for BI tools; copies of sensitive data in uncontrolled sandboxes; logs that capture data values.
- **Resources:** NSA CSI "Advancing Zero Trust Maturity Throughout the Data Pillar" (2024); NIST SP 1800-28/1800-29 (data confidentiality); CISA ZTMM Data pillar.

## N-7 CI/CD and software supply chain

- **Subjects:** developers, CI runners, bots, dependencies. **Resources:** source repos, build systems, artifact registries, deploy targets.
- **PEPs:** repo branch protection; CI OIDC trust policies at cloud/registry; admission control at deploy; package proxy.
- **Key controls:** OIDC federation from CI to cloud/registries (no static secrets); per-job least privilege tokens; protected environments and required reviews; SLSA provenance and signed artifacts; dependency allow-list or proxy; ephemeral runners; trusted publishing to package registries.
- **Common mistakes:** `pull_request_target` workflows running untrusted code with secrets; shared runners; long-lived publish tokens (see Clinejection and s1ngularity in `claude/real-world-attacks-on-agentic-ai-systems.md`).
- **Resources:** NIST SP 800-204C (DevSecOps) and 800-204D (supply chain in CI/CD); SLSA v1.x; OpenSSF guides; NIST SSDF (SP 800-218).

## N-8 Remote access, branch and SASE / ZTNA

- **Key controls:** replace network VPN with per-application ZTNA; device posture checks; SSE (SWG, CASB, DLP) for internet and SaaS traffic; no inbound ports (outbound-only connectors).
- **Common mistakes:** ZTNA that still grants whole subnets; unmanaged devices with full access; exposed ZTNA/VPN appliances not patched (frequent KEV entries).
- **Resources:** NIST SP 1800-35 (SDP and SASE builds); CSA SDP spec v2; CISA "Trusted Internet Connections 3.0" use cases; vendor-neutral: OpenZiti docs, Pomerium docs.

## N-9 Privileged access and administration

- **Key controls:** separate admin identities and devices (privileged access workstations); tiered admin model; just-in-time and just-enough access; session recording; break-glass accounts with monitoring; no admin rights on daily accounts.
- **Resources:** Microsoft Enterprise Access Model (replaces the AD tier model); CISA/NSA "Top Ten Cybersecurity Misconfigurations" (2023); NIST SP 800-53 AC-6.

## N-10 Mobile apps and BYOD

- **Key controls:** app attestation (Play Integrity, App Attest); OAuth with PKCE and system browser; certificate pinning only where you can manage rotation; MDM/MAM for corporate data; separate work profile.
- **Resources:** CISA "Applying Zero Trust Principles to Enterprise Mobility"; OWASP MASVS; NIST SP 800-124r2.

## N-11 OT / ICS

- **Subjects:** operators, engineering workstations, vendors, PLCs, historians. **Resources:** control systems, safety systems, data historians.
- **Trust boundaries:** IT ↔ OT (DMZ); zones and conduits inside OT; vendor remote access.
- **PEPs:** OT DMZ brokers; zone firewalls with protocol-aware rules; secure remote access gateways with session recording; unidirectional gateways for high-consequence zones.
- **Special rules:** availability and safety come first; many devices cannot authenticate; patching is slow. Apply ZT to **access paths** (people, vendors, engineering workstations, data flows), not to every PLC.
- **Key controls:** asset inventory; zones and conduits (IEC 62443-3-2); per-session vendor access with approval and recording; no direct IT-to-PLC paths; signed firmware and controlled engineering changes; protocol allow-listing; monitoring of OT protocols.
- **Common mistakes:** "ZT agent on every device"; flat OT networks; permanent vendor VPNs; IT tools that scan OT and cause outages.
- **Resources:** ★ ISA/IEC 62443 (esp. 3-2, 3-3); NIST SP 800-82r3 (2023); CISA et al. "Secure Connectivity Principles for OT" (Jan 2026); SANS "Five ICS Cybersecurity Critical Controls"; INL Cyber-Informed Engineering / CCE.

## N-12 IoT, embedded and edge

- **Key controls:** unique device identity at manufacture (IDevID, IEEE 802.1AR; TPM or secure element); onboarding with FIDO Device Onboard or similar; mutual TLS to cloud; signed updates; segmentation by device class; minimal services.
- **Resources:** NIST IR 8259 series (IoT device baseline); NIST SP 1800-36 (trusted IoT onboarding); ETSI EN 303 645; EU Cyber Resilience Act and EN 40000 series.

## N-13 5G and telecom networks

- **Key controls:** network function identity (mTLS between NFs, OAuth 2.0 for service-based architecture per 3GPP); slice isolation; cloud-native infrastructure hardening; roaming security (SEPP).
- **Resources:** NIST SP 1800-33 (5G cybersecurity); CISA/NSA "Security Guidance for 5G Cloud Infrastructures" (4 parts); 3GPP TS 33.501.

## N-14 Legacy, on-premises and mainframe

- **Approach:** you cannot change the application, so put the PEP in front of it. Use an identity-aware proxy or API facade, terminal-session brokers with MFA, and database proxies.
- **Key controls:** front-end MFA and session brokering; restrict network reach to the proxy only; log at the proxy; plan replacement.
- **Common mistakes:** exempting legacy from ZT "because it is old" — legacy is usually the target.

## N-15 Multi-tenant SaaS products (when you build one)

- **Key controls:** tenant ID in every token and every query; tenant-aware authorization service; per-tenant encryption keys for sensitive data; strict isolation of background jobs; customer SSO and SCIM; customer-visible audit logs.
- **Resources:** AWS SaaS Lens; OWASP Multi-Tenant Cheat Sheet (check).

## N-16 Partner, vendor and third-party integrations

- **Key controls:** inventory all OAuth grants and API keys given to third parties; least-privilege scopes; IP or mTLS binding where possible; token lifetime limits; monitoring for bulk export; contractual security terms. Lessons: Salesloft Drift (2025) and Vercel/Context.ai (2026).
- **Resources:** NIST SP 800-161r1 (C-SCRM); CISA third-party guidance.

## 1.17 Domain overlays (non-AI)

| Domain | Specific requirements and focus | Resources |
|---|---|---|
| **Banking and financial services (India + global)** | Payment systems isolation; strong customer authentication; privileged access; third-party risk; 24×7 SOC. In India: RBI Master Direction on IT Governance (2023), RBI cyber security frameworks, SEBI Cybersecurity and Cyber Resilience Framework (CSCRF, 2024) for regulated entities, CERT-In 6-hour reporting. Global: PCI DSS 4.0.1 (MFA for all CDE access, segmentation testing), SWIFT CSP, DORA (EU). | RBI and SEBI circulars; PCI SSC guidance on segmentation; FFIEC (US). |
| **Healthcare** | Clinical device segmentation; emergency ("break-glass") access with audit; PHI data labels; vendor remote access to medical devices. | HIPAA Security Rule (update proposed 2025, check status); HHS 405(d) HICP; India ABDM security guidelines; FDA premarket cybersecurity guidance. |
| **Government and defense** | Pillar-based maturity targets; classified/unclassified separation; cross-domain solutions. | OMB M-22-09; DoD ZT Strategy and fan charts; NSA ZIGs; India: CERT-In directions, NCIIPC guidelines (check). |
| **Energy and utilities** | IT/OT separation; vendor access; safety systems isolated. | NERC CIP (North America); IEC 62443; IEC 62351 (power system communications); DOE CESER resources. |
| **Manufacturing** | OT zones; engineering workstation control; supply-chain connections to suppliers. | IEC 62443; NIST SP 1800-10 (ICS integrity). |
| **Telecom** | NF identity; slice isolation; lawful-intercept systems isolation. | 3GPP 33-series; NIST SP 1800-33; GSMA FS guidelines. |
| **Retail and e-commerce** | Payment data scope reduction (tokenization); bot and fraud signals at the edge; third-party scripts. | PCI DSS 4.0.1 (6.4.3 script management, 11.6.1 change detection). |
| **Education and research** | Many unmanaged devices; open networks; research computing with sensitive data. | CISA K-12 guidance; NIST SP 800-171 for controlled unclassified research data. |
| **Automotive and transport** | Vehicle E/E architecture zones; secure gateways; signed OTA updates. | ISO/SAE 21434; UNECE R155/R156. |
| **SaaS / software vendors** | Customer data isolation; engineer access to production through JIT and session recording; supply-chain integrity. | SOC 2; ISO 27001:2022; SLSA; CISA Secure by Design. |

---

# Part 2 – Zero trust for agentic AI systems

## A-0 What changes with agents

An AI agent is a **workload that decides its own next step** and **acts with delegated authority**. Four properties break classic assumptions:

1. **Data is also instructions.** Any content the agent reads (web page, email, tool result, file, memory) can change its behavior (prompt injection). So the input channel is part of the control plane.
2. **Non-deterministic behavior.** The same request can produce different tool calls. You cannot approve a fixed code path; you must authorize each action.
3. **Delegation chains.** User → orchestrator → sub-agent → tool → downstream API. Each hop can widen or lose context about who asked and why.
4. **New resources.** Tools, MCP servers, skills, memory, context windows, models and prompts are resources that need identity, integrity and access control.

Consequence: in agentic ZT, **the model is never the security boundary**. Enforcement must sit outside the model, at every tool call, data access and outbound connection. Guidance from governments and standards bodies in 2026 says the same thing: extend existing ZT, least privilege and defense in depth, and do not trust an agent because it is "inside" the system.

## A-1 ZT tenets mapped to agents

| Tenet | Meaning for agents | Hard part |
|---|---|---|
| All resources are resources | Tools, MCP servers, memory stores, models, prompts and agent configs are resources | Inventory: agents appear in shadow IT, browser extensions, SaaS features |
| Secure all communication | Agent ↔ model, agent ↔ tool, agent ↔ agent all authenticated and encrypted | Local stdio MCP servers; browser automation |
| Per-session, per-resource access | Token per task and per tool, not one broad key for the agent | Long-running agents; background tasks |
| Dynamic policy | Decide per action with context: user, task, data labels, taint of inputs, risk score | Knowing whether the action came from the user's intent or from injected content |
| Monitor asset posture | Agent config, prompt, tool pins, model version, skills are measured and verified | Drift in prompts and tools; rug-pull MCP servers |
| Strict authn/authz before access | Every tool call authorized at a PEP outside the agent | Latency; many small calls |
| Collect telemetry | Full trace: prompt → reasoning summary → tool calls → results → output | Logs contain sensitive data and secrets |

## A-2 Reference architecture

```
 Human user / upstream system
        │ (authenticated; intent captured)
        ▼
 ┌──────────────── Agent runtime (sandboxed workload, own identity) ─────────────────┐
 │  Orchestrator / planner ──► sub-agents (separate identities, typed messages)        │
 │  In-process guard (fast feedback; NOT the security boundary)                       │
 └───────┬───────────────┬─────────────────┬──────────────────┬───────────────────────┘
         │               │                 │                  │
         ▼               ▼                 ▼                  ▼
   Model gateway    Tool / MCP gateway   Memory service     Egress proxy
   (PEP: model      (PEP: per-tool       (PEP: source-      (PEP: domain
   allow-list,      authz, schema,       tagged writes,     allow-list,
   DLP, quotas)     approvals)           per-user scope)    DLP, DNS log)
         │               │                 │                  │
         └───────────────┴────────┬────────┴──────────────────┘
                                  ▼
          PDP (OPA / Cedar / OpenFGA) ◄── PIPs: IdP, data catalog labels,
                                            risk score, taint tracking, CMDB
                                  │
          Token service (OAuth token exchange, transaction tokens, ID-JAG)
          Workload identity (SPIFFE/SPIRE)   Secret broker (Vault/OpenBao)
          Human approval service (CIBA / push approval)
          Telemetry (OpenTelemetry GenAI) → SIEM → automated containment
```

**Rule:** put each control in two places where possible — in the agent (fast, helpful feedback to the model) and outside the agent (enforcement that a hijacked agent cannot skip).

## A-3 Pillars for agentic systems

### A-3.1 Agent identity

- **Requirements:** a distinct, verifiable identity per agent and per running instance; an owner; a lifecycle (created, rotated, suspended, retired); separate from the human user's identity.
- **Mechanisms:** SPIFFE IDs and SVIDs (X.509 or JWT) for workload identity; IdP-registered agent identities (enterprise IdPs added "agent identity" objects in 2025–2026); for MCP clients, OAuth Client ID Metadata Documents.
- **Controls:** no shared agent credentials; short-lived credentials (minutes to 1 hour); attestation of where the agent runs (node/workload attestation); registry of all agents with owner and purpose.
- **Resources:** ★ IETF draft-ietf-wimse-aims (AI Identity Management System, WIMSE WG, Nov 2026) – https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/ ; NIST NCCoE concept paper on software and AI agent identity and authorization (Feb 2026); SPIFFE/SPIRE; OpenID Foundation whitepaper "Identity Management for Agentic AI" (2025); CSA "Agentic AI Identity and Access Management" (2025).

### A-3.2 Delegation and authorization

- **The core question at every hop:** *who* is the original principal, *which* agent is acting, *what* task was approved, and *is this action inside that task?*
- **Mechanisms:**
  - OAuth 2.0 Token Exchange (RFC 8693) with `sub` = user and `act` = agent (delegation, not impersonation).
  - Transaction tokens (IETF OAuth WG draft) to carry the call context through internal services.
  - Rich Authorization Requests (RFC 9396) to bind a token to a specific action (for example, "pay vendor X up to ₹50,000").
  - Resource indicators (RFC 8707) and audience checks so tokens cannot be replayed to another tool.
  - Sender-constrained tokens (DPoP RFC 9449 / mTLS RFC 8705).
  - Identity Assertion JWT Authorization Grant (ID-JAG, "Cross App Access") for enterprise-managed agent access to SaaS/MCP servers.
  - CIBA (OpenID Client-Initiated Backchannel Authentication) for out-of-band human approval.
- **Policy model:** default deny; per-tool allow-list; ABAC with data labels and task context; capability tokens that expire with the task; "effects-based" checks for irreversible actions (payments, deletes, external sends).
- **Controls:** no standing privilege; scopes narrowed at each hop (never widened); delegated token lifetime ≤ task lifetime; revocation on task end.
- **Resources:** RFC 8693, 9396, 8707, 9449, 9700; IETF OAuth transaction tokens draft; South et al., "Authenticated Delegation and Authorized AI Agents" (arXiv 2501.09674, 2025); Progent (programmable privilege control for agents, 2025); "Access Control for Agentic AI: From Permissions to Effects" (arXiv 2611.40914, 2026); "Temporary Authority, Permanent Effects: Commit-Time Authorization for LLM Agents" (arXiv 2607.10487, 2026).

### A-3.3 Tools and MCP servers

- **Requirements:** every tool is a protected resource with its own authorization; tool definitions are trusted configuration.
- **MCP specifics (spec 2026-07-28):** OAuth 2.1-based authorization; MCP servers publish Protected Resource Metadata (RFC 9728); Client ID Metadata Documents replace Dynamic Client Registration (DCR deprecated); clients must validate the `iss` parameter (mix-up defense); Enterprise-Managed Authorization extension lets the enterprise IdP provision MCP access centrally.
- **Controls:** MCP gateway as PEP (authn, per-tool authz, rate limits, logging); pin tool descriptions by hash and alert on change (rug pull defense); no local stdio servers launched from untrusted config; parameter validation on both client and server; each MCP server in its own sandbox with its own identity; separate read and write tools; human approval for irreversible tools.
- **Resources:** MCP specification 2026-07-28 (authorization) – https://modelcontextprotocol.io/specification/latest/basic/authorization ; MCP Security Best Practices page; AAIF blog "Authorization in MCP 2026-07-28"; agentgateway docs; OWASP MCP Top 10 (check); Invariant Labs tool-poisoning posts.

### A-3.4 Model access and model supply chain

- **Controls:** model gateway (allow-listed providers and versions, per-agent quotas, DLP on prompts, logging); signed/verified model artifacts for self-hosted models; AI-BOM (CycloneDX ML-BOM); no direct internet model calls from agent sandboxes except through the gateway; provider API keys only in the gateway.
- **Resources:** OWASP LLM04 Supply Chain; CycloneDX ML-BOM; OpenSSF model signing (Sigstore for models).

### A-3.5 Context and data (RAG, files, connectors)

- **Requirements:** the agent should see only the data the *user* may see, for *this* task.
- **Controls:** permission-aware retrieval (filter by the user's ACLs at query time, not at index time only); data labels carried into context; taint tracking — mark content from untrusted sources and block high-risk actions whose arguments come from tainted content (information-flow control as in CaMeL and FIDES); output DLP; no secrets in prompts or context.
- **Resources:** Google DeepMind CaMeL (2025); Microsoft FIDES (2025); Meta "Agents Rule of Two" (2025); Willison "lethal trifecta"; OWASP LLM08/LLM09 (2026).

### A-3.6 Memory

- **Controls:** memory scoped per user and per agent; each entry tagged with source, trust level, time and hash; untrusted entries expire; no memory writes from tool results without review for high-risk agents; versioned snapshots for rollback; users can see and delete stored memories.
- **Resources:** OWASP ASI06; Microsoft "Guarding AI memory" (Jun 2026); MINJA and AgentPoison papers (see `claude/agentic-attacks-threat-models-defenses.md`).

### A-3.7 Execution sandbox (code, shell, browser)

- **Controls:** one sandbox per task; gVisor, Kata or Firecracker microVMs for untrusted code; no host mounts beyond a work folder; read-only root; no cloud metadata access; dropped capabilities; resource limits; sandbox destroyed after the task; browser agents in isolated browser profiles without the user's personal sessions unless explicitly needed.
- **Resources:** gVisor, Firecracker, Kata docs; E2B (open-source sandbox); Anthropic and OpenAI sandboxing write-ups for coding agents (check); "ceLLMate: Sandboxing Browser AI Agents" (2026, check).

### A-3.8 Network egress

- **Controls:** default-deny egress; allow-list of domains per agent; all traffic through a proxy with DLP; DNS logging (DNS exfiltration is common); block markdown image auto-loading in UIs (exfil channel).

### A-3.9 Inter-agent communication (multi-agent, A2A)

- **Controls:** each agent authenticates each other agent (mTLS/SVID or signed tokens); no agent trusts another agent's output as an instruction — treat it like external input; typed messages with schemas instead of free text for actions; delegation tokens carry the original user; per-edge authorization policy; message signing for audit; A2A Agent Cards signed and verified (check A2A spec for card signing).
- **Resources:** Five Eyes "Careful Adoption of Agentic AI Services" (May 2026); A2A protocol spec (Linux Foundation); "Bounded Agents: Delegation Security for Multi-Agent AI Systems" (arXiv 2608.15888); "Agent-ZTA: chain-aware zero trust for multi-agent delegation" (arXiv 2611.18999).

### A-3.10 Human-in-the-loop

- **Controls:** approval for irreversible, high-value, external or new-recipient actions; the approval screen shows the exact action, the parameters, and the **source** of the request (user text or tool data); approvals are logged and signed; prevent approval fatigue (approve sets of low-risk actions, escalate only high risk); approvals happen on a separate channel (CIBA/push), not in the agent's own UI only.

### A-3.11 Visibility, analytics and response

- **Controls:** OpenTelemetry GenAI semantic conventions for traces; audit log of every authorization decision with request ID; behavioral baselines per agent; detection for denied-call bursts, new tools, new domains, unusual data volume; automated containment (revoke tokens, disable agent identity, kill sandbox); redaction of secrets in logs and session transcripts (attackers mine them — see Wiz 2026 cases).
- **Resources:** OpenTelemetry GenAI conventions; OpenID Shared Signals (CAEP) for real-time revocation signals.

### A-3.12 Governance and configuration integrity

- **Controls:** agent registry and risk assessment before deployment; signed agent configs, prompts and tool pins verified at start; change control for prompts like code; kill switch per agent; periodic access review of agent permissions (unused tools removed).
- **Resources:** CSA Agentic Trust Framework (Feb 2026, maturity model); NIST AI RMF and GenAI profile (AI 600-1); ISO/IEC 42001.

## A-4 Agent archetypes

| ID | Archetype | Main ZT risks | Key ZT controls | Resources |
|---|---|---|---|---|
| A-4.1 | **Chat assistant with tools** (email, calendar, files) | Indirect injection → exfiltration; over-broad OAuth scopes | Per-tool scopes; egress allow-list; approval for external sends; taint tracking | Lethal trifecta; Rule of Two |
| A-4.2 | **RAG question-answering** | Over-retrieval across permission boundaries; poisoned documents | Permission-aware retrieval; source trust labels; output DLP | OWASP LLM08 (2026) |
| A-4.3 | **Browser / computer-use agent** | Malicious pages; session reuse; clickjacking of the agent | Separate browser profile; site allow-list; confirmation for purchases/forms; no password managers exposed | Anthropic and OpenAI browser-agent hardening posts; Brave Comet disclosure |
| A-4.4 | **Coding agent – local IDE/CLI** | Repo-borne injection; command execution; secret theft; supply chain | Sandbox or devcontainer; command allow-list; no auto-approve; secrets not in workspace; package proxy | `claude/secure-sdlc-tools-and-ai-coding-agent-security.md` |
| A-4.5 | **Coding / review agent in CI** | Untrusted PR/issue content with CI secrets (Clinejection, Comment and Control) | No secrets in jobs that read untrusted input; read-only tokens; separate publish job with OIDC; config files only from base branch | GitHub Security Lab Actions guidance |
| A-4.6 | **Data / SQL / analytics agent** | Bulk data access; query injection; cross-tenant leaks | Read-only DB roles; row/column security by user; query cost limits; result-size limits | N-6 controls |
| A-4.7 | **Workflow / low-code agent platforms** (Langflow, Flowise, n8n) | Internet-exposed RCE; secrets embedded in flows; cross-tenant IDOR | Never internet-exposed without auth; secrets in a broker; patch within days (KEV history) | Sysdig Langflow analysis; CISA KEV |
| A-4.8 | **Customer-facing agent** (support, sales) | Prompt injection from public users; wrong commitments; data leakage between customers | Per-customer session scope; tools limited to the authenticated customer's records; policy-grounded answers; human handoff | Moffatt v. Air Canada (2024) |
| A-4.9 | **Multi-agent system** | Confused deputy; privilege inheritance; agent-in-the-middle; collusion | A-3.9 controls; split capabilities; each hop authorizes original user + action | OWASP MAS threat modeling guide; CSA MAESTRO |
| A-4.10 | **Autonomous IT/SecOps agent** | Highly privileged; acts on production; attacker can steer through alerts or logs | Read-only by default; pre-approved playbook actions only; JIT elevation with approval; logs as untrusted input | Anthropic eBook Part V (defensive agents) |
| A-4.11 | **Personal / always-on agent** (OpenClaw-type) | Skill marketplace malware; exposed control panel; full device access | Signed skills only; no public exposure; separate OS user; egress control | ClawHavoc reports; Unit 42 |
| A-4.12 | **Voice agents** | Voice spoofing; social engineering through the agent | Out-of-band verification for sensitive actions; no voice-only authentication | — |
| A-4.13 | **Embodied / robotic agents** | Physical harm from hijacked plans | Safety controller outside the AI (hard limits); geofencing; human stop | RoboPAIR, BadRobot papers |

## A-5 Agentic ZT maturity (summary)

| Stage | Identity | Authorization | Tools | Data | Visibility |
|---|---|---|---|---|---|
| Traditional | Agent uses user's credentials or a shared API key | Broad static scopes | Any tool, unpinned | Agent sees all user data | Chat logs only |
| Initial | Unique agent identity, owner, expiry | Per-agent roles, deny by default | Allow-list in agent | Labels known, not enforced | Tool-call logs |
| Advanced | Workload identity (SPIFFE), short-lived credentials | Token exchange with user + agent; per-tool authz at gateway; approvals for high risk | MCP gateway, pinned tools, sandboxed servers | Permission-aware retrieval, output DLP | Traces + baselines + alerts |
| Optimal | Attested identity, per-instance, continuous risk | Per-action, effect-aware, taint-aware decisions; JIT capabilities; real-time revocation | Signed tools and skills; provenance verified | Information-flow control end to end | Automated containment, tested recovery |

## A-6 Domain overlays (agentic systems)

| Domain | Extra requirements | Resources |
|---|---|---|
| Banking, payments, trading | Agents must not initiate payments or trades without bound authorization (RAR, amount and payee limits) and human approval; model risk management; audit trails for regulators. In India: RBI "FREE-AI" framework for responsible AI in finance (2025, check), SEBI AI/ML reporting circulars. | RBI, SEBI publications; FAPI 2.0 for payment APIs |
| Healthcare | PHI minimum-necessary access per task; clinical decisions stay with clinicians; audit for every record access. | "Caging the Agents: A Zero Trust Security Architecture for Autonomous AI in Healthcare" (arXiv 2603.17419); HIPAA; India DPDP Act |
| Government and defense | Classification labels enforced in context; no external model calls for sensitive data; sovereign hosting. | Five Eyes agentic AI guidance (May 2026); NSA ZIGs |
| Legal and professional services | Client matter isolation (ethical walls) in retrieval and memory. | — |
| Software companies | Coding agents and CI agents (A-4.4, A-4.5). | SLSA; GitHub guidance |
| Security service providers (MSSP/MDR) | SOC agents across many client tenants: strict tenant isolation, per-client credentials, logs as untrusted input. | A-4.10 |

---

# Part 3 – Agentic AI inside non-AI systems (hybrid)

## H-0 Why the hybrid case is the hardest

Most real deployments are agents added to existing systems that were designed for humans and deterministic services. Existing ZT controls assume that:
- a session belongs to one human who intends each action;
- a service account runs fixed code;
- data inside an application is used by that application only.

An agent breaks all three. It acts **for** a human but is **steered by content**; it runs **with** a service identity but **chooses** its actions; it **moves data** between systems that never exchanged data before.

## H-1 Integration patterns

| ID | Pattern | Example | Where the PEP must be | Main gaps in existing ZT |
|---|---|---|---|---|
| H-1.1 | **Agent as a user of existing UIs** | Browser/computer-use agent operating an ERP web UI | Identity-aware proxy + app authorization; agent-specific session | App cannot tell agent from human; human MFA reused by agent |
| H-1.2 | **Agent as API client of existing services** | Agent calls CRM and ticketing APIs | API gateway with agent-aware tokens (`act` claim) | APIs accept the user's broad token; no per-action limits |
| H-1.3 | **Agent embedded as a product feature** | Copilot inside a SaaS product | Inside the product: tool layer and data layer | Feature inherits all of the user's permissions; cross-tenant risk |
| H-1.4 | **Agent in the operations plane** | Cloud ops / SRE / SOC agent | Cloud IAM, PAM, change management | Agent needs admin-like rights; existing PAM built for humans |
| H-1.5 | **Agent in CI/CD** | Review, triage, release agents | CI permissions, OIDC trust, branch protection | Untrusted input + secrets in the same job |
| H-1.6 | **Agent over enterprise data** | RAG over file shares, wiki, email | Retrieval layer with live ACL checks | Index built with a super-user account; stale permissions |
| H-1.7 | **Third-party SaaS agent with OAuth** | Sales chat agent, AI note taker, AI office suite | IdP app governance; OAuth grant policies | "Allow all" scopes; tokens stored by vendor (Salesloft Drift, Context.ai) |
| H-1.8 | **Agent touching OT** | Maintenance assistant reads historian; proposes setpoints | OT DMZ; one-way data flows; human execution of changes | Any write path from AI to control systems |
| H-1.9 | **Agent replacing RPA / legacy integration** | Agent drives mainframe terminal screens | Session broker in front of legacy | Legacy has no fine-grained authz; screen-scraping credentials |
| H-1.10 | **Agent in a customer channel** | Support agent with account actions | Customer identity session; per-customer tool scope | Public users can inject; actions on accounts |

## H-2 Pillar-by-pillar: what to add to an existing ZT program

| Pillar | Existing control | Add for agents |
|---|---|---|
| **Identity** | Human IdP, MFA, service accounts | Agent identities as a separate class (owner, purpose, expiry); delegation tokens (`sub` user + `act` agent); no reuse of human MFA sessions by agents; agent identities in access reviews |
| **Devices** | MDM/EDR posture | Agent runtime posture: sandbox type, image signature, config hash, model version as policy inputs |
| **Networks** | ZTNA, segmentation | Egress allow-lists per agent; agents cannot reach admin networks; MCP and model traffic through gateways |
| **Applications and workloads** | App authorization, API gateway | Per-action authorization for agent calls; step-up approval for high-risk functions; rate and volume limits per agent; "agent-aware" APIs that reject the user's broad token when called by an agent |
| **Data** | Classification, DLP | Labels enforced at retrieval and at output; taint tracking of untrusted content; no bulk export by agents without approval |
| **Visibility and analytics** | SIEM, UEBA | Agent traces linked to user and request; baselines per agent; detection rules for injection outcomes (denials, new domains, unusual tools) |
| **Automation and orchestration** | SOAR | Agent kill switch; token revocation playbooks; rollback of agent changes |
| **Governance** | Policies, risk register | AI usage policy; agent registry; agent risk assessment; third-party AI app review; shadow AI discovery |

## H-3 Cross-boundary problems and fixes

| Problem | Description | Fix |
|---|---|---|
| **Confused deputy** | Agent with the user's rights does what injected content asks | Taint-aware authorization; approvals show request source; Rule of Two |
| **Ambient authority** | Agent reuses the user's browser session or SSO cookies | Separate agent sessions with narrower scopes; no access to the personal browser profile |
| **Privilege inheritance** | Agent gets all of the user's permissions, or the orchestrator's | Token exchange that narrows scope at each hop; task-scoped capabilities |
| **OAuth consent sprawl** | Users grant AI apps broad scopes | IdP admin-consent only; scope allow-lists; periodic grant review; detect bulk API use |
| **Legacy without fine-grained authz** | Old system has only "all or nothing" accounts | Put an API facade or proxy in front with per-operation policy; agent never gets the legacy credential |
| **Audit attribution** | Logs show the user, not the agent | Carry `act` claim and request ID to every downstream log; require agent identity in logs |
| **Data mixing** | Agent moves data from a high-sensitivity system into a low one (or into a model provider) | Label propagation; DLP at the model gateway and output; deny cross-label flows |
| **Blast radius and reversibility** | Agent makes many changes quickly | Rate limits; staged changes; dry-run mode; change windows; tested rollback |
| **Secrets in agent artifacts** | Session logs, transcripts and flows contain credentials | Secret broker; redaction; protect transcripts as sensitive data |

## H-4 Reference designs for common hybrid cases

### H-4.1 Enterprise copilot over Microsoft 365 / Google Workspace / SharePoint
- Retrieval with the user's live permissions; sensitivity labels block summarization of restricted content; external sharing tools need approval; prompts and responses logged to the compliance store; restrict connectors to approved ones.
- Watch for: over-shared content becoming visible through the copilot (fix oversharing first); "Summarize with AI" memory poisoning.

### H-4.2 Agent calling internal business APIs (CRM, ERP, ticketing)
- Agent → API gateway with a delegated token (user + agent + task scope) → per-operation policy (OPA/Cedar) → service.
- High-risk operations (refund, price change, delete) require RAR-bound tokens and human approval.
- Gateway enforces per-agent quotas and blocks bulk exports.

### H-4.3 Cloud operations agent
- Read-only role by default; elevation through PAM/JIT with a ticket and human approval; changes through IaC pull requests, not direct API writes; SCP guardrails deny destructive actions for agent roles; every action tagged with agent identity.

### H-4.4 SOC triage agent (relevant to Intrucept MDR work)
- Read-only access to SIEM and EDR per client tenant; alert and log content treated as untrusted input (attackers can plant text in logs); containment actions limited to pre-approved playbooks; analyst approval for anything outside them; per-tenant credentials, never shared across clients.

### H-4.5 Customer support agent in a banking or telecom app
- Customer authenticated in the app; agent token scoped to that customer's records only; account-changing actions require customer step-up (OTP/passkey) and limits; no free-text database queries; full transcript retained for dispute resolution.

### H-4.6 Maintenance assistant in OT
- Agent in IT or the OT DMZ only; reads historian data through a one-way flow or a broker; produces recommendations, not commands; operators execute changes through normal procedures; no remote write path to PLCs or safety systems.

## H-5 Domain overlays (hybrid)

| Domain | Typical hybrid use | Specific ZT requirements |
|---|---|---|
| **Banking and fintech** | Support agents, fraud analyst copilots, payment ops agents | Bound authorization for money movement; maker-checker preserved (agent can be "maker", never "checker"); regulator audit trails; RBI/SEBI outsourcing and cloud rules apply to model providers; data localization for payment data (RBI) |
| **Insurance** | Claims triage agents | Decisions affecting customers need human review and explanation; PII minimization |
| **Healthcare** | Clinical documentation, scheduling, coding agents | Minimum-necessary PHI; no autonomous clinical orders; break-glass logging; BAAs with model providers |
| **Government** | Citizen service agents, case-work copilots | Data classification enforced; sovereign hosting; records-retention for AI interactions |
| **Telecom** | Network ops agents, customer care | Agents never write to core network functions without change control; subscriber data protection |
| **Energy, utilities, manufacturing (OT)** | Maintenance and engineering assistants | H-4.6; CISA et al. "Principles for the Secure Integration of AI in OT" (Dec 2025) |
| **Retail and e-commerce** | Shopping agents (inbound) and merchant agents | Bot vs. agent policy at the edge; payment by agent needs network tokens and user-bound mandates (check card network "agentic commerce" frameworks); refund limits |
| **Software and SaaS** | Coding agents, CI agents, in-product copilots | A-4.4, A-4.5, H-1.3; tenant isolation in product copilots |
| **MSSP / consulting** | SOC agents, pentest agents | H-4.4; client-scoped credentials; rules of engagement enforced by policy, not by prompt |

## H-6 Phased adoption roadmap (hybrid)

1. **Discover:** inventory agents, AI features in SaaS, OAuth grants to AI apps, MCP servers, API keys for model providers (shadow AI).
2. **Contain:** remove broad grants; route model and MCP traffic through gateways; egress allow-lists; no secrets in prompts or flows.
3. **Identify:** give each agent an identity, owner and expiry; stop agents using human sessions.
4. **Authorize per action:** delegation tokens; per-tool and per-operation policy; approvals for high-risk actions.
5. **Protect data:** permission-aware retrieval; labels and DLP; taint tracking for high-risk agents.
6. **Observe and respond:** traces, baselines, detections, kill switch, rollback drills.
7. **Govern:** registry, risk assessment, periodic access review, red-team testing before each major release.

---

# Part 4 – Assessment checklist for Intrucept engagements

Use with `claude/assessment-checklists-and-ai-agent-testing-method.md`.

**Conventional ZT (Part 1)**
- [ ] Single IdP; phishing-resistant MFA for admins and remote access
- [ ] Device posture in access decisions
- [ ] No network-wide VPN access; per-app ZTNA
- [ ] Workload identity and mTLS east-west; identity-based service authorization
- [ ] No static cloud keys in CI; OIDC federation
- [ ] Data labels enforced for sensitive stores
- [ ] JIT privileged access with session recording
- [ ] Third-party OAuth grants inventoried and limited
- [ ] OT: zones and conduits; brokered, recorded vendor access

**Agentic ZT (Part 2)**
- [ ] Agent registry with owner, purpose, expiry
- [ ] Unique, short-lived agent credentials; no shared API keys
- [ ] Delegation carries user + agent; scopes narrow at each hop
- [ ] Tool/MCP gateway enforces per-tool authorization outside the agent
- [ ] Tool definitions pinned; MCP servers sandboxed; no untrusted stdio config
- [ ] Default-deny egress with DLP and DNS logging
- [ ] Approval for irreversible actions, showing the request source
- [ ] Memory scoped and source-tagged
- [ ] Code/browser execution in disposable sandboxes
- [ ] Traces and decision logs; detections; kill switch tested

**Hybrid (Part 3)**
- [ ] Agents do not reuse human sessions or MFA
- [ ] Downstream logs show agent identity and request ID
- [ ] Legacy systems reached only through a policy facade
- [ ] Retrieval respects live permissions; oversharing fixed first
- [ ] No agent write path to OT control systems
- [ ] Maker-checker and segregation of duties preserved with agents

---

# Part 5 – Master resource list

## 5.1 Government and standards (conventional ZT)
- NIST SP 800-207, 800-207A, 1800-35, 800-63-4, 800-204 series, 800-82r3, 1800-33
- CISA ZTMM v2.0; CISA mobility ZT guidance; CISA microsegmentation guidance (2025, check)
- NSA ZIGs (Jan 2026) and pillar CSIs
- DoD ZT Strategy, Reference Architecture v2.0
- OMB M-22-09
- UK NCSC ZT design principles
- ISA/IEC 62443; NERC CIP; 3GPP TS 33.501

## 5.2 Agentic AI ZT and identity (2025–2026)
- ★ Five Eyes (CISA, NSA, ASD ACSC, CCCS, NCSC-NZ, NCSC-UK) – *Careful Adoption of Agentic Artificial Intelligence Services* (May 2026)
- ★ NIST NCCoE – concept paper on software and AI agent identity and authorization (Feb 2026); NIST CAISI AI Agent Standards Initiative (Feb 2026)
- ★ IETF draft-ietf-wimse-aims (AI Identity Management System)
- ★ MCP specification 2026-07-28 – authorization; Enterprise-Managed Authorization extension
- ★ Anthropic – *Zero Trust for AI Agents* eBook (May 2026) (basis of the lab plan)
- CSA – Agentic Trust Framework (Feb 2026); CSA MAESTRO; CSA "Agentic AI IAM" paper
- OpenID Foundation – "Identity Management for Agentic AI" whitepaper (2025)
- OWASP Top 10 for Agentic Applications 2026; OWASP Securing Agentic Applications Guide; OWASP MAS threat modeling guide
- Google – "Approach for Secure AI Agents"; SAIF; Meta "Agents Rule of Two"
- CISA et al. – "Principles for the Secure Integration of AI in OT" (Dec 2025); "Secure Connectivity Principles for OT" (Jan 2026)
- Red Hat – "Wiring zero trust identity for AI agents: SPIFFE, token exchange, and Kagenti" (Jun 2026)

## 5.3 Research papers (agentic ZT)
- South et al. – Authenticated Delegation and Authorized AI Agents (2025)
- Debenedetti et al. – CaMeL (2025); Microsoft FIDES (2025); Progent (2025)
- Agent-ZTA – chain-aware ZT for multi-agent delegation (arXiv 2611.18999)
- Access Control for Agentic AI: From Permissions to Effects (arXiv 2611.40914)
- Bounded Agents: Delegation Security for Multi-Agent AI Systems (arXiv 2608.15888)
- Temporary Authority, Permanent Effects (arXiv 2607.10487); Lingering Authority (arXiv 2606.22504)
- Caging the Agents – ZT architecture for autonomous AI in healthcare (arXiv 2603.17419)
- AI Identity: Standards, Gaps, and Research Directions for AI Agents (arXiv 2604.23280)
- Assurance-Conditioned Continuous Authorization for Autonomous AI Agents (arXiv 2611.05632)

## 5.4 Relevant RFCs and drafts
RFC 6749/OAuth 2.1 draft · RFC 7636 PKCE · RFC 8693 Token Exchange · RFC 8705 mTLS · RFC 8707 Resource Indicators · RFC 9068 JWT access tokens · RFC 9126 PAR · RFC 9396 RAR · RFC 9449 DPoP · RFC 9700 OAuth Security BCP · RFC 9728 Protected Resource Metadata · OAuth Client ID Metadata Document (draft) · Identity Assertion JWT Authorization Grant (draft) · OAuth Transaction Tokens (draft) · WIMSE architecture and workload identity drafts · OpenID CIBA · OpenID Shared Signals Framework (SSF/CAEP/RISC) · FAPI 2.0 · SPIFFE specification

## 5.5 Open-source tools

| Function | Tools |
|---|---|
| Workload identity | SPIFFE/SPIRE |
| IdP / token service | Keycloak, Authentik, Ory |
| Policy engines | OPA (+ OPAL), Cedar, OpenFGA, Casbin |
| Service mesh / proxies | Envoy, Istio (ambient), Linkerd, Cilium |
| ZTNA / access proxy | OpenZiti, Pomerium, Teleport (community), HashiCorp Boundary, Headscale |
| Secrets | OpenBao, HashiCorp Vault |
| Agent / MCP gateway | agentgateway (Linux Foundation), Envoy AI Gateway, LiteLLM (patch carefully) |
| Sandboxing | gVisor, Firecracker, Kata Containers, E2B |
| Kubernetes policy | OPA Gatekeeper, Kyverno |
| Supply chain | Sigstore/cosign, in-toto, SLSA generators |
| Runtime detection | Falco, Tetragon |
| Telemetry | OpenTelemetry (GenAI semantic conventions), Jaeger, Langfuse |
| Guardrails (in-agent, not the boundary) | LLM Guard, Llama Prompt Guard, Presidio, NeMo Guardrails |

---

# Part 6 – Open problems (Dec 2026)

1. **Intent verification:** no standard way to prove that an action matches the user's intent rather than injected content. Taint tracking and effect-based authorization are research-stage.
2. **Delegation across organizations:** multi-hop delegation across trust domains (agent → partner agent → partner API) has drafts, not settled standards.
3. **Agent identity standards are drafts:** WIMSE AIMS and NIST NCCoE work are in progress; vendors use different models.
4. **Revocation speed:** long-running agents with cached tokens; continuous access evaluation for agents is immature.
5. **Policy authoring at scale:** per-action policies for thousands of tools are hard to write and review.
6. **Legacy systems:** many core systems cannot distinguish an agent from a user; facades add cost.
7. **OT:** guidance says "advice, not control" for AI in OT; safe automation patterns are still being defined.
8. **No confirmed in-the-wild cases yet for inter-agent communication attacks (ASI07)** — expect them as multi-agent systems reach production; design for them now.
