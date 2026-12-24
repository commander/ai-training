# Security Standards and RFCs for Software Developers

Scope: all software systems: web, API, mobile, cloud, embedded and IoT, robotics and industrial, automotive, safety-critical, mission-critical, business and finance, and AI.
Last update: 11 Dec 2026.

## How to use this document

- **★** = every developer must know this, whatever the domain.
- **Domain tags:** [Web] [API] [Mobile] [Cloud] [Embedded] [Industrial] [Auto] [Safety] [Finance] [Health] [AI] [All].
- **Status** is given where it changed recently or is still in progress. "Draft" means not final. Use the final version for compliance claims.
- Some identifiers come from memory and are marked "(check number)" or "(check status)". Confirm them on the publisher's site before you cite them in a contract or audit.
- RFC status: Proposed Standard / Internet Standard = normative. BCP = Best Current Practice (security guidance you should follow). Informational = guidance only.
- Sections 1–12 apply to all developers. Sections 13–21 are domain-specific. Section 22 is regulation. **Section 23 lists drafts and standards in progress.**

## The core set (read these first)

| # | Item | Why |
|---|---|---|
| 1 | ★ OWASP Top 10:2025 | Common language for web risks. New in 2025: A03 Software Supply Chain Failures and A10 Mishandling of Exceptional Conditions. |
| 2 | ★ OWASP ASVS 5.0 (May 2025) | Testable security requirements for applications. Use it as your requirement list. |
| 3 | ★ CWE and CWE Top 25 | Names for weakness types. Tools and CVEs use it. |
| 4 | ★ NIST SP 800-218 SSDF | Secure development practices. Required for US federal software suppliers. Version 1.2 is in draft. |
| 5 | ★ RFC 9700 – OAuth 2.0 Security BCP (Jan 2025) | Current rules for safe OAuth use. |
| 6 | ★ OpenID Connect Core 1.0 | Standard for login on top of OAuth. |
| 7 | ★ RFC 7519 JWT + RFC 8725 JWT BCP | Token format and how not to misuse it. |
| 8 | ★ RFC 8446 TLS 1.3 + RFC 9325 (BCP 195) | Transport security and safe TLS configuration. |
| 9 | ★ W3C WebAuthn Level 3 / FIDO2 (passkeys) | Phishing-resistant authentication. |
| 10 | ★ NIST SP 800-63-4 (final Jul 2025) | Identity proofing, authentication and federation assurance levels. |
| 11 | ★ CVSS 4.0, EPSS, CISA KEV | How to rate and prioritize vulnerabilities. |
| 12 | ★ ISO/IEC 29147 + ISO/IEC 30111 + RFC 9116 security.txt | How to receive and handle vulnerability reports. |
| 13 | ★ SBOM: SPDX 3.0 and CycloneDX 1.6 (ECMA-424) | List your components. Required by many regulations. |
| 14 | ★ SLSA 1.x + Sigstore | Build integrity and artifact signing. |
| 15 | ★ FIPS 140-3 + NIST SP 800-57 + SP 800-131A | Approved crypto modules, key management, algorithm transitions. |
| 16 | ★ FIPS 203 / 204 / 205 (post-quantum) + RFC 10024 (hybrid ML-KEM in TLS) | Plan the migration now. |
| 17 | ★ NIST SP 800-207 Zero Trust Architecture | Design model for modern access control. |
| 18 | ★ MITRE ATT&CK + CAPEC | Attacker behavior and attack patterns for threat models. |
| 19 | ★ OWASP Cheat Sheet Series + Proactive Controls | Practical "how to do it right" guides. |
| 20 | ★ EU Cyber Resilience Act | Reporting duties apply from 11 Sep 2026; main duties from 11 Dec 2027. Affects any product with digital elements sold in the EU. |

---

## 1. Secure development lifecycle and governance [All]

| Standard | Notes |
|---|---|
| ★ NIST SP 800-218 – Secure Software Development Framework (SSDF) 1.1 | Base practice set. SSDF 1.2 (SP 800-218 Rev. 1) is in public draft. See Section 23. |
| NIST SP 800-218A – SSDF Community Profile for Generative AI and Dual-Use Foundation Models | SSDF additions for AI development. [AI] |
| OWASP SAMM 2.0 | Maturity model to measure and improve a secure SDLC. |
| BSIMM (yearly) | Data on what real security programs do. |
| Microsoft Security Development Lifecycle (SDL) | Practical lifecycle reference. |
| ISO/IEC 27034 (series) – Application security | Organization-level application security framework. |
| ★ ISO/IEC 27001:2022 and 27002:2022 | ISMS and control catalog. Most customers ask for this. |
| ISO/IEC 27005:2022 | Information security risk management. |
| NIST Cybersecurity Framework (CSF) 2.0 | Organization-level outcomes (Govern, Identify, Protect, Detect, Respond, Recover). |
| NIST SP 800-53 Rev. 5 (+ 800-53B baselines) | Full control catalog. SA and SI families matter to developers. |
| NIST SP 800-160 Vol. 1 Rev. 1 and Vol. 2 | Systems security engineering and cyber resiliency. |
| CISA Secure by Design / Secure by Default guidance and pledge | Vendor responsibility principles: memory safety, MFA by default, no default passwords. |
| CISA / NSA – The Case for Memory Safe Roadmaps | Move to memory-safe languages. |
| UK Software Security Code of Practice (2025) | UK government baseline for software vendors. |
| ISO/IEC/IEEE 12207 and 15288 | Software and system life cycle processes. Security fits into these. |

## 2. Threat modeling and risk analysis [All]

| Standard / method | Notes |
|---|---|
| STRIDE (Microsoft) | Simple threat categories for design reviews. |
| ★ MITRE ATT&CK (Enterprise, Mobile, ICS) | Real attacker techniques. |
| ★ MITRE CAPEC | Attack patterns linked to CWE. |
| MITRE D3FEND | Defensive techniques mapped to ATT&CK. |
| MITRE EMB3D | Threat model for embedded devices. [Embedded] |
| LINDDUN | Privacy threat modeling. |
| PASTA | Risk-centric threat modeling process. |
| NIST SP 800-30 Rev. 1 | Risk assessment method. |
| NIST SP 800-154 (draft) | Data-centric threat modeling. |
| Threat Modeling Manifesto | Short principles. |
| ISO/SAE 21434 TARA | Threat analysis and risk assessment for vehicles. [Auto] |
| IEC 62443-3-2 | Risk assessment and zones/conduits for industrial systems. [Industrial] |

## 3. Weaknesses, vulnerabilities and disclosure [All]

| Standard | Notes |
|---|---|
| ★ CWE (MITRE) and CWE Top 25 | Weakness dictionary. |
| ★ CVE | Vulnerability identifiers. |
| ★ CVSS v4.0 (FIRST) | Severity scoring. v3.1 is still common. |
| EPSS (FIRST) | Probability of exploitation. |
| SSVC (CISA / CERT/CC) | Decision tree for patch priority. |
| ★ CISA Known Exploited Vulnerabilities (KEV) catalog | Fix these first. |
| ★ ISO/IEC 29147:2018 – Vulnerability disclosure | How to receive and publish reports. |
| ★ ISO/IEC 30111:2019 – Vulnerability handling processes | Internal process after a report. |
| ★ RFC 9116 – security.txt | Standard file for security contact information. |
| CERT/CC Guide to Coordinated Vulnerability Disclosure | Practical CVD guide. |
| OASIS CSAF 2.0 | Machine-readable security advisories. |
| VEX (CSAF VEX, CycloneDX VEX, OpenVEX) | State if a known CVE affects your product. |
| OSV schema (OpenSSF) | Open-source vulnerability data format. |
| CPE and Package URL (purl, ECMA-427) | Product and package identifiers. |
| FIRST PSIRT Services Framework | How to run a product security team. |

## 4. Application security requirements, testing and coding standards

| Standard | Domain | Notes |
|---|---|---|
| ★ OWASP Top 10:2025 | [Web] | Awareness document. |
| ★ OWASP ASVS 5.0 | [Web][API] | Verification requirements in three levels. |
| ★ OWASP API Security Top 10 (2023) | [API] | BOLA, broken auth, excessive data exposure. |
| OWASP Web Security Testing Guide (WSTG) | [Web] | Test procedures. |
| ★ OWASP Cheat Sheet Series | [All] | Practical implementation guides. |
| OWASP Proactive Controls | [All] | Top developer controls. |
| ★ OWASP MASVS 2.x and MASTG | [Mobile] | Mobile requirements and testing guide. |
| OWASP Top 10 for LLM Applications and for Agentic Applications 2026 | [AI] | See the project reading lists. |
| SEI CERT Coding Standards (C, C++, Java, Perl, Android) | [All] | Secure coding rules per language. |
| ISO/IEC TS 17961 – C secure coding rules | [Embedded] | Analyzable C rules. |
| ★ MISRA C:2023 and MISRA C++:2023 | [Embedded][Safety][Auto] | Required in most safety-critical C/C++ work. |
| AUTOSAR C++14 Coding Guidelines | [Auto] | Now merged into MISRA C++:2023. |
| JSF AV C++ Coding Standard | [Safety] | Aerospace legacy. |
| ISO/IEC 24772 – Programming language vulnerabilities | [All] | Language-by-language weaknesses. |
| NIST SP 800-115 | [All] | Technical security testing guide. |
| PTES and OSSTMM | [All] | Penetration testing methods. |
| OASIS SARIF 2.1.0 | [All] | Standard output format for static analysis tools. |

## 5. Identity, authentication and authorization

### 5.1 OAuth 2.0 family (IETF) [Web][API][Mobile]

| RFC | Title | Notes |
|---|---|---|
| ★ RFC 6749 | OAuth 2.0 Authorization Framework | Base protocol. |
| ★ RFC 6750 | Bearer Token Usage | |
| RFC 6819 | OAuth 2.0 Threat Model | Older; updated by RFC 9700. |
| ★ RFC 9700 (BCP 240) | OAuth 2.0 Security Best Current Practice (Jan 2025) | PKCE always, no implicit grant, exact redirect URI match, sender-constrained tokens. |
| ★ RFC 7636 | PKCE | Required for all clients under current BCP. |
| ★ RFC 8252 | OAuth 2.0 for Native Apps | Use system browser, not embedded web views. |
| ★ RFC 10017 (BCP 212) | OAuth 2.0 for Browser-Based Applications (Aug 2026) | New. SPA patterns: BFF, token-mediating backend. |
| RFC 10027 (BCP 247) | Security of Cross-Device Flows (Aug 2026) | New. Consent phishing in QR and device-code flows. |
| RFC 8628 | Device Authorization Grant | TVs, CLIs, IoT. Read with RFC 10027. |
| RFC 7009 | Token Revocation | |
| RFC 7662 | Token Introspection | |
| RFC 9068 | JWT Profile for OAuth Access Tokens | |
| RFC 8414 | Authorization Server Metadata | |
| ★ RFC 9728 | Protected Resource Metadata (2025) | Used by MCP authorization. [AI] |
| RFC 7591 / 7592 | Dynamic Client Registration / Management | |
| RFC 8707 | Resource Indicators | Audience-restrict tokens. Required by MCP. |
| RFC 8693 | Token Exchange | Delegation and impersonation; agent-to-service chains. |
| ★ RFC 9449 | DPoP – Demonstrating Proof of Possession | Sender-constrained tokens without mTLS. |
| RFC 8705 | Mutual-TLS Client Auth and Certificate-Bound Tokens | |
| RFC 9126 | Pushed Authorization Requests (PAR) | |
| RFC 9101 | JWT-Secured Authorization Request (JAR) | |
| RFC 9207 | Authorization Server Issuer Identification | Stops mix-up attacks. |
| RFC 9396 | Rich Authorization Requests (RAR) | Fine-grained consent (payments, agents). |
| RFC 9470 | Step-Up Authentication Challenge | |
| RFC 7521 / 7522 / 7523 | Assertion framework, SAML and JWT bearer grants and client auth | |
| RFC 10070 | Updates to JWT Client Authentication and Assertion Grants (Nov 2026) | New. Fixes the "audience injection" attack. Updates 7521, 7522, 7523, 9126. |
| RFC 9635 | GNAP – Grant Negotiation and Authorization Protocol | Alternative to OAuth. Low adoption. |
| OAuth 2.1 and other OAuth drafts | See Section 23.1 | |

### 5.2 OpenID Foundation [Web][API][Mobile][Finance]

| Spec | Notes |
|---|---|
| ★ OpenID Connect Core 1.0 | ID token, nonce, claims. |
| OpenID Connect Discovery 1.0 and Dynamic Client Registration 1.0 | |
| OIDC Session Management, Front-Channel Logout, Back-Channel Logout, RP-Initiated Logout | Logout is often done wrong. |
| OpenID Connect CIBA | Decoupled (out-of-band) authentication. |
| ★ FAPI 2.0 Security Profile and FAPI 2.0 Message Signing | High-security OAuth profile. Open banking and health. |
| Shared Signals Framework (SSF), CAEP, RISC | Session revocation and risk events between services. |
| OpenID4VCI 1.0 Final (Sep 2025), OpenID4VP 1.0 Final (Jul 2025), HAIP 1.0 Final (Dec 2025) | Digital wallets. Selected for the EUDI wallet (eIDAS 2.0). Conformance tests available since Aug 2026. |
| OpenID Federation 1.0 | Trust chains for large federations. |
| OpenID AuthZEN Authorization API 1.0 | Standard interface between apps and policy decision points. |
| iGov and HEART profiles | Government and health profiles. |

### 5.3 Other identity and federation standards

| Standard | Domain | Notes |
|---|---|---|
| ★ SAML 2.0 (OASIS) | [Web] | Enterprise SSO. Signature wrapping is a classic bug. |
| ★ SCIM 2.0 – RFC 7642, 7643, 7644 | [Web][Cloud] | User provisioning. |
| ★ W3C WebAuthn Level 3 | [Web][Mobile] | Passkeys. |
| ★ FIDO2 CTAP 2.1 / 2.2, FIDO UAF/U2F | [All] | Authenticator protocols. |
| ★ RFC 4226 HOTP and RFC 6238 TOTP | [All] | One-time passwords. |
| ★ NIST SP 800-63-4 (63A, 63B, 63C) | [All] | IAL, AAL, FAL. Password rules (length over complexity, no forced rotation, breach checks). |
| LDAP – RFC 4511, RFC 4513 | [Cloud] | Directory access. LDAP injection. |
| Kerberos – RFC 4120 | [Cloud] | Windows and enterprise authentication. |
| RADIUS – RFC 2865; RADIUS over TLS RFC 6614 | [Network] | Blast-RADIUS (2024) shows MD5 weakness. Use TLS. |
| EAP – RFC 3748; EAP-TLS 1.3 – RFC 9190; IEEE 802.1X | [Network][Embedded] | Network access control. |
| SASL – RFC 4422; SCRAM – RFC 5802, RFC 7677 | [All] | Challenge-response auth for protocols. |
| HTTP authentication – RFC 9110, Basic RFC 7617, Digest RFC 7616 | [Web] | Know the weaknesses. |
| OPAQUE – aPAKE (RFC 9807, check number) | [All] | Password authentication without the server seeing the password. |
| SPIFFE / SPIRE (CNCF) | [Cloud] | Workload identity. See WIMSE drafts in Section 23.2. |
| W3C Verifiable Credentials Data Model 2.0, DID 1.0 | [Web] | Decentralized identity. |
| ISO/IEC 18013-5 and 18013-7 – mobile driving licence | [Mobile] | mdoc credentials. |
| EUDI Wallet Architecture and Reference Framework (eIDAS 2.0) | [Web][Mobile] | EU wallet requirements. |
| Authorization models: NIST SP 800-162 (ABAC), ANSI INCITS 359 (RBAC), OASIS XACML 3.0, Google Zanzibar paper (ReBAC) | [All] | Pick a model. Broken access control is OWASP A01. |

## 6. Tokens, signing formats and data encoding

| Standard | Notes |
|---|---|
| ★ RFC 7515 JWS, RFC 7516 JWE, RFC 7517 JWK, RFC 7518 JWA | JOSE family. |
| ★ RFC 7519 JWT | |
| ★ RFC 8725 – JWT BCP | alg=none, algorithm confusion, key confusion. Update (rfc8725bis) in WG last call. |
| RFC 7638 – JWK Thumbprint | |
| RFC 8037 – EdDSA in JOSE | |
| RFC 7797 – Unencoded JWS payload | |
| SD-JWT – Selective Disclosure JWT (IETF, published 2025; check number) | Privacy-preserving claims. |
| RFC 8417 – Security Event Token (SET) and RFC 9493 – Subject Identifiers | Used by Shared Signals. |
| ★ RFC 9421 – HTTP Message Signatures | Sign HTTP requests and responses. |
| RFC 9052 / 9053 – COSE | Compact signing for CBOR. [Embedded] |
| RFC 8392 – CWT (CBOR Web Token) | [Embedded] |
| RFC 9711 – Entity Attestation Token (EAT) (check number) | Device attestation claims. |
| RFC 8949 – CBOR | |
| RFC 8259 – JSON; RFC 7493 – I-JSON; RFC 8785 – JSON Canonicalization Scheme | Parser differences cause security bugs. |
| W3C XML Signature and XML Encryption | Needed for SAML. Know XXE and wrapping attacks. |

## 7. Transport, network and protocol security [All]

| Standard | Notes |
|---|---|
| ★ RFC 8446 – TLS 1.3 | Revision (rfc8446bis) in progress. |
| RFC 5246 – TLS 1.2 | Still widely needed. Use only AEAD suites. |
| ★ RFC 8996 – Deprecating TLS 1.0 and 1.1 | |
| ★ RFC 9325 (BCP 195) – Recommendations for Secure Use of TLS and DTLS | Configuration guidance. |
| RFC 7457 – Summary of known attacks on TLS | Background. |
| RFC 9147 – DTLS 1.3 | UDP and IoT. |
| RFC 9000 / 9001 – QUIC and QUIC-TLS | |
| RFC 9110 / 9112 / 9113 / 9114 – HTTP semantics, HTTP/1.1, HTTP/2, HTTP/3 | Request smuggling and parsing differences. |
| Encrypted Client Hello (ECH) (RFC published 2025–26, check number) | Hides the server name. |
| ★ RFC 10024 – Post-quantum hybrid ECDHE-MLKEM key agreement for TLS 1.3 (2026) | X25519MLKEM768 (recommended), SecP256r1MLKEM768, SecP384r1MLKEM1024. Deployed by major browsers and CDNs. |
| ★ RFC 5280 – X.509 PKI certificate and CRL profile | Certificate validation rules. |
| RFC 6960 – OCSP | Revocation. Browsers are moving to short-lived certificates. |
| ★ RFC 9162 (v2) / RFC 6962 – Certificate Transparency | |
| RFC 8555 – ACME | Automated certificates. |
| RFC 8659 – CAA DNS record | Limit which CAs can issue. |
| CA/Browser Forum Baseline Requirements | Rules for public CAs, incl. shorter certificate lifetimes (to 47 days by 2029). |
| ★ RFC 6797 – HSTS | |
| RFC 6698 / 7671 – DANE | |
| RFC 4033–4035 – DNSSEC | |
| RFC 7858 – DNS over TLS; RFC 8484 – DNS over HTTPS | |
| RFC 4251–4254 – SSH; RFC 8332 – RSA SHA-2 in SSH; RFC 8709 – Ed25519 in SSH | |
| RFC 4301 – IPsec architecture; RFC 7296 – IKEv2 | |
| WireGuard (whitepaper, not an RFC) | |
| RFC 8915 – Network Time Security (NTS) | Time is a security dependency (certs, tokens, logs). |
| RFC 6480 / 6811 – RPKI and route origin validation; RFC 8205 – BGPsec; MANRS | Network operators. |
| RFC 5425 – Syslog over TLS | |
| IEEE 802.1AE (MACsec), IEEE 802.11i / WPA3 | Link-layer security. |

### 7.1 Email security

| Standard | Notes |
|---|---|
| ★ RFC 7208 – SPF | |
| ★ RFC 6376 – DKIM | |
| ★ RFC 7489 – DMARC (DMARCbis in progress) | |
| RFC 8461 – MTA-STS; RFC 8460 – TLS-RPT | |
| RFC 8617 – ARC | |
| RFC 8551 – S/MIME 4.0; RFC 9580 – OpenPGP | |
| BIMI | Brand indicator. Needs DMARC enforcement. |

## 8. Web platform security (W3C / WHATWG / IETF) [Web]

| Standard | Notes |
|---|---|
| ★ Content Security Policy Level 3 (W3C) | Main XSS mitigation. |
| ★ Fetch Standard incl. CORS (WHATWG) | Understand CORS. It is not an access control for your API. |
| ★ RFC 6265 – Cookies, and RFC 6265bis (SameSite, prefixes) | `__Host-`, `Secure`, `HttpOnly`, `SameSite`. |
| RFC 6454 – Web Origin Concept | |
| Subresource Integrity (W3C) | |
| Trusted Types (W3C) | DOM XSS prevention. |
| Cross-Origin-Opener-Policy, Cross-Origin-Embedder-Policy, Cross-Origin-Resource-Policy | Isolation against side channels. |
| Fetch Metadata Request Headers (W3C) | Server-side CSRF and XSSI defense. |
| Permissions Policy, Referrer Policy, Clear-Site-Data (W3C) | |
| RFC 7034 – X-Frame-Options (legacy); CSP frame-ancestors | Clickjacking. |
| Secure Contexts (W3C) | Powerful APIs only on HTTPS. |
| Web Cryptography API (W3C) | |
| URL Standard (WHATWG) | URL parser differences cause SSRF and open-redirect bugs. |
| Credential Management Level 1, Storage Access API | |

## 9. Cryptography [All]

### 9.1 NIST and FIPS

| Standard | Notes |
|---|---|
| ★ FIPS 140-3 (ISO/IEC 19790 / 24759) | Validated crypto modules (CMVP). |
| FIPS 197 – AES; SP 800-38A/B/C/D/E/F – modes (GCM is 38D) | |
| FIPS 180-4 – SHA-2; FIPS 202 – SHA-3 | |
| FIPS 198-1 – HMAC | |
| FIPS 186-5 – Digital signatures (RSA, ECDSA, EdDSA) | |
| SP 800-186 – Elliptic curves | |
| SP 800-56A/B/C – Key establishment and derivation | |
| ★ SP 800-57 Part 1–3 – Key management | Key lengths, lifetimes, roles. Part 1 Rev. 6 is in draft. |
| SP 800-90A/B/C – Random number generation | |
| SP 800-108 – KDF; SP 800-132 – PBKDF2 | |
| ★ SP 800-131A – Transitions (which algorithms are disallowed) | |
| SP 800-175B – Guide to using crypto standards | |
| SP 800-208 – Stateful hash-based signatures (LMS, XMSS) | Firmware signing. [Embedded] |
| ★ FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA (Aug 2024) | Post-quantum. |
| FIPS 206 FN-DSA (Falcon) – in development; HQC (backup KEM) – final planned 2027 | See Section 23.5. |
| NIST IR 8547 – Transition to Post-Quantum Cryptography | Deprecation timeline for RSA/ECC (2030/2035). |
| NSA CNSA 2.0 | US national security systems PQC timeline. |

### 9.2 IETF and others

| Standard | Notes |
|---|---|
| RFC 2104 HMAC; RFC 5869 HKDF | |
| RFC 8439 – ChaCha20-Poly1305 | |
| RFC 7748 – X25519/X448; RFC 8032 – EdDSA | |
| RFC 8017 – PKCS #1 v2.2 (RSA-OAEP, RSA-PSS) | |
| ★ RFC 9106 – Argon2 | Password hashing. Also see OWASP Password Storage Cheat Sheet. |
| RFC 8018 – PKCS #5 (PBKDF2) | |
| RFC 9180 – HPKE | Used by ECH and MLS. |
| RFC 9420 – Messaging Layer Security (MLS) | Group end-to-end encryption. |
| RFC 8554 – LMS; RFC 8391 – XMSS | |
| OASIS PKCS #11 3.x; OASIS KMIP 2.x | HSM and key management interfaces. |
| ISO 11568 / ANSI X9.24 | Key management in banking. [Finance] |
| BSI TR-02102 (Germany), ANSSI guides (France), ENISA crypto guidance | National algorithm recommendations. |

## 10. Software supply chain and build integrity [All]

| Standard | Notes |
|---|---|
| ★ SLSA 1.0 / 1.1 (OpenSSF) | Build provenance levels. |
| ★ in-toto (CNCF) and in-toto attestations | Supply-chain metadata. |
| ★ Sigstore (cosign, Fulcio, Rekor) | Keyless signing and transparency log. |
| ★ SPDX 3.0 (ISO/IEC 5962:2021 for 2.2.1) | SBOM format. |
| ★ CycloneDX 1.6 (ECMA-424) | SBOM, also ML-BOM and crypto-BOM (CBOM). |
| CISA Minimum Elements for an SBOM (2025 update) and NTIA 2021 minimum elements | |
| The Update Framework (TUF); Uptane (vehicles) | Secure update distribution. |
| OpenSSF Scorecard; OpenSSF OSPS Baseline; S2C2F | Open-source project and consumption security. |
| NIST SP 800-161 Rev. 1 – Cyber Supply Chain Risk Management | |
| NIST SP 800-204D – Supply chain in DevSecOps CI/CD | |
| Reproducible Builds | |
| US EO 14028 and CISA Secure Software Development Attestation Form | Federal supplier duty. |

## 11. Cloud, containers, configuration and zero trust [Cloud]

| Standard | Notes |
|---|---|
| ★ NIST SP 800-207 – Zero Trust Architecture; SP 800-207A | |
| CISA Zero Trust Maturity Model 2.0 | |
| ★ CIS Benchmarks and CIS Controls v8.1 | Hardening baselines. |
| DISA STIGs | US defense configuration baselines. |
| NIST SP 800-190 – Container security | |
| NIST SP 800-204 / 204A / 204B / 204C – Microservices and service mesh security | |
| NSA/CISA Kubernetes Hardening Guide; Kubernetes Pod Security Standards | |
| CSA Cloud Controls Matrix v4 and STAR | |
| ISO/IEC 27017 (cloud controls) and 27018 (PII in public cloud) | |
| NIST SP 800-144 / 800-210 – Cloud security and access control | |
| SOC 2 (AICPA Trust Services Criteria) | Common customer requirement. [Finance][Business] |

## 12. Logging, detection and incident response [All]

| Standard | Notes |
|---|---|
| ★ NIST SP 800-61 Rev. 3 (2025) – Incident response, aligned to CSF 2.0 | |
| NIST SP 800-92 – Log management (Rev. 1 draft) | |
| ★ OWASP Logging Cheat Sheet and Logging Vocabulary | What to log and what not to log (no secrets, no tokens). |
| RFC 5424 – Syslog | |
| OCSF – Open Cybersecurity Schema Framework | Common event schema. |
| STIX 2.1 / TAXII 2.1 (OASIS) | Threat intelligence exchange. |
| RFC 9424 – Indicators of Compromise | |
| ISO/IEC 27035 (series) | Incident management. |
| Sigma rule format | Detection rule format (community standard). |

---

## 13. Privacy [All]

| Standard | Notes |
|---|---|
| ★ GDPR (EU) | Privacy by design (Art. 25), breach notice in 72 hours. |
| ISO/IEC 27701 (2025 edition) – Privacy information management | |
| ISO/IEC 29100 – Privacy framework; ISO/IEC 29134 – Privacy impact assessment | |
| ISO/IEC 20889 – De-identification techniques | |
| NIST Privacy Framework 1.1 | |
| NIST SP 800-226 – Evaluating differential privacy guarantees | |
| NIST SP 800-188 – De-identifying government datasets | |
| RFC 6973 – Privacy considerations for Internet protocols | |
| LINDDUN | Privacy threat modeling. |

## 14. Mobile [Mobile]

| Standard | Notes |
|---|---|
| ★ OWASP MASVS 2.x and MASTG | |
| App Defense Alliance – Mobile Application Security Assessment (MASA) | Based on MASVS. |
| NIAP Protection Profile for Application Software | US government apps. |
| RFC 8252 – OAuth for native apps | |
| Android App Links / iOS Universal Links verification | Stops redirect hijack. |
| FIDO / passkeys platform APIs | |

## 15. Embedded and IoT [Embedded]

| Standard | Notes |
|---|---|
| ★ ETSI EN 303 645 – Consumer IoT security baseline | No default passwords, update policy, disclosure policy. |
| ★ NIST IR 8259 / 8259A / 8259B and SP 800-213 / 213A | IoT device capabilities for manufacturers and federal buyers. Revisions in draft. |
| ★ IEC 62443-4-1 (secure product development) and 62443-4-2 (component requirements) | Also used outside industry. |
| EU RED Delegated Act and EN 18031-1/-2/-3 | Mandatory for radio equipment in the EU since Aug 2025. |
| EU CRA harmonised standards (EN 40000 series) | EN 40000-1-1 and 1-2 published Nov 2026. See Section 23.6. |
| UK PSTI Act 2022 and regulations | UK consumer connected products. |
| US Cyber Trust Mark (FCC) | Voluntary label. |
| ISO/IEC 27400 and 27402 | IoT security and baseline. |
| ★ NIST SP 800-193 – Platform Firmware Resiliency | Protect, detect, recover. |
| NIST SP 800-147 / 147B – BIOS protection | |
| UEFI Secure Boot (UEFI spec) | |
| ★ TCG TPM 2.0 Library; TCG DICE | Hardware root of trust and device identity. |
| PSA Certified / Arm PSA; GlobalPlatform TEE specs | |
| RFC 9334 – RATS architecture (remote attestation) | |
| RFC 9019 / 9124 – SUIT firmware update architecture and manifest | |
| RFC 8613 – OSCORE; RFC 9528 – EDHOC | Lightweight security for CoAP. |
| RFC 9200 – ACE-OAuth | OAuth for constrained devices. |
| RFC 8576 – IoT security state of the art | |
| OMA LwM2M | Device management with DTLS/OSCORE. |
| Matter specification (CSA) – device attestation, PASE/CASE | Smart home. |
| Bluetooth Core Spec security (LE Secure Connections); Thread; Zigbee 3.0 | |
| MITRE EMB3D | Embedded threat model. |

## 16. Industrial, OT and robotics [Industrial]

| Standard | Notes |
|---|---|
| ★ ISA/IEC 62443 series (1-1, 2-1, 2-4, 3-2, 3-3, 4-1, 4-2) | Main industrial standard. Security levels SL 1–4. |
| IEC 62351 (series) | Power system communication security. |
| IEC 62541-2 – OPC UA security model | |
| Modbus/TCP Security (Modbus Organization) | |
| NERC CIP | North American power grid. |
| NIST SP 800-82 Rev. 3 – OT security | |
| ISO 10218-1/-2:2025 – Industrial robot safety (now refers to cybersecurity) | [Robotics] |
| ISO/TS 15066 – Collaborative robots | [Robotics] |
| OMG DDS Security and ROS 2 SROS2 | [Robotics] Secure middleware. |
| IEC TR 63069 and IEC TS 63074 | How safety (IEC 61508/62061) and security (IEC 62443) work together. |
| ISO 13849 and IEC 62061 | Machine safety. Security failures can cause safety failures. |
| MITRE ATT&CK for ICS | |

## 17. Automotive [Auto]

| Standard | Notes |
|---|---|
| ★ ISO/SAE 21434 – Road vehicle cybersecurity engineering | |
| ★ UNECE R155 (CSMS) and R156 (software update management) | Mandatory for type approval in many markets. |
| ISO 24089 – Software update engineering | |
| AUTOSAR SecOC, Crypto Stack, IdsM | |
| ISO 26262 – Functional safety; ISO 21448 – SOTIF | |
| ISO/PAS 8800 (2024) – AI in road vehicles | [AI] |
| IEEE 1609.2 / ETSI ITS security | V2X message security. |
| Uptane | Secure OTA updates. |
| SAE J3061 | Predecessor of 21434. |

## 18. Safety-critical and mission-critical [Safety]

| Standard | Domain | Notes |
|---|---|---|
| ★ IEC 61508 | Generic functional safety | Base for many sector standards. |
| DO-178C | Avionics software | Safety assurance. |
| ★ DO-326A / ED-202A, DO-356A / ED-203A, DO-355 / ED-204 | Aviation | Airworthiness security process, methods, continuing airworthiness. |
| ARP 4754B / ARP 4761A | Aviation | System development and safety assessment. |
| EN 50716 (replaces EN 50128) and CLC/TS 50701 | Rail | Rail software and rail cybersecurity. |
| IEC 62304 and IEC 81001-5-1 | Medical devices | Software life cycle and health software security. [Health] |
| FDA – Cybersecurity in Medical Devices premarket guidance (Section 524B FD&C Act) | Medical (US) | SBOM and threat model are required for submissions. |
| ISO 14971; AAMI TIR57; MDCG 2019-16 (EU) | Medical | Risk and security for devices. |
| IEC 60601-4-5 | Medical | Security for medical electrical equipment. |
| IEC 62645 and US NRC RG 5.71 | Nuclear | |
| NASA-STD-1006 and NASA-STD-8739.8 | Space | Space system protection and software assurance. |
| CCSDS 350.x and 355.x (SDLS) | Space | Space link security. |
| MIL-STD-882E | Defense | System safety. |
| ★ ISO/IEC 15408 Common Criteria + ISO/IEC 18045 (CEM); EUCC scheme | All high-assurance | Product evaluation and certification. |
| NIST SP 800-171 Rev. 3 and CMMC 2.0 | US defense supply chain | Protect CUI. |

## 19. Finance, payments and business systems [Finance]

| Standard | Notes |
|---|---|
| ★ PCI DSS v4.0.1 | Any system that stores, processes or sends card data. |
| ★ PCI Secure Software Standard and Secure SLC Standard (PCI SSF) | For payment software vendors. |
| PCI 3DS, PCI PIN, PCI PTS POI, PCI MPoC | Payment device and protocol standards. |
| EMV specifications (EMVCo) incl. EMV 3-D Secure and tokenisation | |
| PSD2 RTS on Strong Customer Authentication (EU) | SCA and dynamic linking. |
| ★ FAPI 2.0 | Open banking APIs (UK, Brazil, Australia, Saudi Arabia, others). |
| SWIFT Customer Security Controls Framework (CSCF) | |
| DORA (EU) | ICT risk and incident reporting for financial firms. |
| HIPAA Security Rule; HITRUST CSF | [Health] US health data. |
| ISO 27001 and SOC 2 | Usual B2B customer demands. |

## 20. AI-specific standards [AI]

| Standard | Notes |
|---|---|
| ★ ISO/IEC 42001:2023 – AI management system | |
| ISO/IEC 23894 – AI risk management; ISO/IEC 22989 – AI concepts; ISO/IEC 5338 – AI life cycle; ISO/IEC 42005 – AI impact assessment; ISO/IEC 42006 – certification bodies | |
| ISO/IEC 27090 – Security for AI systems | In development. See Section 23.7. |
| ★ NIST AI RMF 1.0 and NIST AI 600-1 – Generative AI Profile | |
| ★ NIST AI 100-2 E2025 – Adversarial ML taxonomy | |
| NIST SP 800-218A | Secure development for GenAI. |
| ETSI TS 104 223 – Baseline cyber security requirements for AI | |
| ★ OWASP Top 10 for LLM Applications and for Agentic Applications 2026; OWASP AI Exchange | |
| MITRE ATLAS | |
| ★ Model Context Protocol (MCP) Authorization specification | Uses OAuth 2.1, RFC 9728, RFC 8707, RFC 8414. |
| EU AI Act | Obligations phased in from 2025 to 2027. |
| CycloneDX ML-BOM; SPDX 3.0 AI profile | AI bill of materials. |
| AI agent identity drafts (IETF WIMSE AIMS, NIST Cyber AI Profile) | See Sections 23.2 and 23.5. |

## 21. Domain checklist: what to read for your system

| System type | Must-know beyond the core set |
|---|---|
| Web and API | ASVS 5.0, API Top 10, OAuth BCPs (RFC 9700, 10017), OIDC, CSP3, cookies 6265bis, CORS, HTTP Message Signatures, WSTG |
| Mobile | MASVS/MASTG, RFC 8252, passkeys, certificate pinning guidance, App Links |
| Cloud and SaaS | SP 800-207, CIS Benchmarks, SP 800-190/204, CSA CCM, SCIM, SPIFFE, SOC 2, ISO 27017/27018 |
| Embedded and IoT | ETSI EN 303 645, NIST IR 8259, IEC 62443-4-1/4-2, SP 800-193, TPM/DICE, SUIT, OSCORE/EDHOC, MISRA C, EN 18031, CRA |
| Robotics and industrial | IEC 62443 (all), ISO 10218:2025, DDS Security / SROS2, OPC UA security, IEC TR 63069 |
| Automotive | ISO/SAE 21434, UNECE R155/R156, ISO 24089, AUTOSAR SecOC, ISO 26262, Uptane, MISRA |
| Avionics and space | DO-326A/356A/355, DO-178C, CCSDS SDLS, NASA-STD-1006 |
| Medical | IEC 62304, IEC 81001-5-1, FDA 524B guidance, ISO 14971, AAMI TIR57 |
| Rail | EN 50716, CLC/TS 50701 |
| Payments and banking | PCI DSS 4.0.1, PCI SSF, FAPI 2.0, PSD2 SCA, EMV, DORA, ISO 11568 |
| AI and agents | ISO/IEC 42001, NIST AI RMF + 600-1, NIST AI 100-2, OWASP LLM/Agentic Top 10, MCP authorization, SP 800-218A, WIMSE AIMS draft |
| Defense and government | NIST SP 800-53/171, CMMC 2.0, FIPS 140-3, Common Criteria, CNSA 2.0, DISA STIGs |

## 22. Laws and regulations that set security duties for software

### European Union
- ★ **Cyber Resilience Act (Regulation (EU) 2024/2847)** – reporting of actively exploited vulnerabilities and severe incidents from 11 Sep 2026; essential requirements, conformity and SBOM duties from 11 Dec 2027.
- **NIS2 Directive** – essential and important entities.
- **GDPR** – personal data.
- **DORA** – financial sector ICT risk.
- **EU AI Act** – AI systems.
- **eIDAS 2.0** – digital identity wallets and trust services.
- **Radio Equipment Directive Delegated Act** – connected radio devices (EN 18031).

### United States
- **EO 14028** and the CISA secure software attestation; OMB M-22-18 / M-23-16; **EO 14306** (basis for SSDF 1.2).
- **FDA Section 524B** – medical device cybersecurity.
- **SEC cyber incident disclosure rules** – public companies.
- **HIPAA Security Rule**; **GLBA Safeguards Rule**; **NERC CIP**; **CMMC / DFARS 252.204-7012**.

### United Kingdom
- **PSTI Act 2022**, **Software Security Code of Practice**, **Cyber Essentials**, **NCSC guidance**.

### India
- **IT Act 2000** and **CERT-In Directions (April 2022)** – report incidents within 6 hours; keep logs for 180 days.
- **Digital Personal Data Protection Act 2023** and **DPDP Rules 2025**.
- **RBI** cyber security frameworks and IT governance directions (banks, NBFCs, payment operators).
- **SEBI CSCRF (2024)** – regulated entities in securities markets.
- **TEC / MeitY** IoT and telecom security requirements (e.g. TEC ITSAR, Communication Security Certification Scheme).

### Other
- **Singapore** CCoP 2.0 and Cybersecurity Labelling Scheme; **Australia** Cyber Security Act 2024 (smart-device standards, ransomware reporting) and ASD Essential Eight; **Japan** JC-STAR IoT labelling.

---

## 23. Drafts and standards in progress (Dec 2026)

Drafts change. Do not claim conformance to a draft in a contract or audit. Track them so that you can plan, prototype and give feedback during public comment.

**Legend:** Stage = how close the draft is to final. "WG doc" = working group draft (early). "WGLC" = working group last call (late). "IESG / RFC Editor" = approved or almost approved. "ipd" = NIST initial public draft. "FprEN" = final draft of a European Norm.

### 23.1 IETF – OAuth, identity and tokens

| Draft | Stage | Why it matters |
|---|---|---|
| ★ OAuth 2.1 – draft-ietf-oauth-v2-1 | WG doc (draft-17, Oct 2026) | Will replace RFC 6749 + 6750. PKCE required, implicit and password grants removed, exact redirect match. MCP already uses it. |
| Transaction Tokens – draft-ietf-oauth-transaction-tokens | WGLC (Dec 2026) | Short-lived tokens that carry user and request context through a chain of internal services. Useful for agent and microservice calls. |
| JWT BCP update – draft-ietf-oauth-rfc8725bis | WGLC | Will replace RFC 8725. Adds cross-JWT confusion and other new attacks. |
| Updates to OAuth 2.0 Security BCP – draft-ietf-oauth-security-topics-update | WG doc | Additions to RFC 9700 for new attacks. |
| Token Status List – draft-ietf-oauth-status-list | RFC Editor queue | Revocation status for JWT/CWT credentials. |
| SD-JWT VC – draft-ietf-oauth-sd-jwt-vc | WG consensus, waiting for write-up | Credential format for digital wallets (EUDI). |
| Attestation-Based Client Authentication – draft-ietf-oauth-attestation-based-client-auth | WG doc | Wallet and mobile app instance attestation. |
| OAuth SPIFFE Client Authentication – draft-ietf-oauth-spiffe-client-auth | WG doc | Workloads authenticate to OAuth servers with SPIFFE IDs. |
| Identity Assertion JWT Authorization Grant – draft-ietf-oauth-identity-assertion-authz-grant | WG doc | Enterprise SSO for agent and app-to-app access ("cross-app access"). |
| Client ID Metadata Document – draft-ietf-oauth-client-id-metadata-document | WG doc | Client ID as a URL. Used in MCP to avoid dynamic registration. |
| OAuth 2.0 for First-Party Applications – draft-ietf-oauth-first-party-apps | WG doc | Native login without a browser redirect. Needs care. |
| Refresh Token and Authorization Expiration – draft-ietf-oauth-refresh-token-expiration | WG doc | |
| Global Token Revocation – draft-parecki-oauth-global-token-revocation | Individual draft | Revoke all tokens for a user after compromise. |

### 23.2 IETF – Workload and AI agent identity

| Draft | Stage | Why it matters |
|---|---|---|
| ★ WIMSE Architecture – draft-ietf-wimse-arch | WG doc (draft-08, Jul 2026) | Reference model for workload identity across clouds and services. |
| WIMSE Workload Identifier – draft-ietf-wimse-identifier | WG doc | Canonical workload ID format. |
| WIMSE Service-to-Service Protocol – draft-ietf-wimse-s2s-protocol | WG doc | Workload Identity Token and proof of possession between services. |
| WIMSE Workload Identity Practices – draft-ietf-wimse-workload-identity-practices | Submitted to IESG | Practical guidance. Closest to publication in this group. |
| ★ AI Identity Management System (AIMS) – draft-ietf-wimse-aims | WG doc (adopted Sep 2026) | Best practices for AI agent authentication and authorization, built on WIMSE and OAuth. Previously draft-klrc-aiagent-auth. Authors from AWS, OpenAI, Okta, Ping, Zscaler. |
| Agent authorization use cases and gap analysis – draft-chen-oauth-agent-authz-use-cases | Individual draft | Lists where OAuth does not yet fit agent use cases. |

### 23.3 IETF – TLS, PKI and post-quantum

| Draft | Stage | Why it matters |
|---|---|---|
| TLS 1.3 revision – draft-ietf-tls-rfc8446bis | Late stage (check status) | Will replace RFC 8446. Clarifications, no new protocol. |
| Hybrid key exchange design – draft-ietf-tls-hybrid-design | Late stage (check status) | Framework that RFC 10024 uses. |
| Pure ML-KEM key agreement for TLS – draft-ietf-tls-mlkem | WG doc (check status) | Post-quantum only, no classical part. Debated. |
| LAMPS: ML-KEM and ML-DSA in X.509 and CMS; composite ML-DSA signatures | Several drafts; some may already be RFCs (check numbers) | Post-quantum certificates and signed data. |
| SSH post-quantum key exchange (mlkem768x25519-sha256) | Draft (check status) | Already default in recent OpenSSH. |
| OpenPGP post-quantum cryptography | Draft (check status) | Post-quantum email and file signing. |
| ACME extensions (device attestation, client certificates) | Drafts | Automated certificates for devices and workloads. |

### 23.4 IETF – Web, email, supply chain and attestation

| Draft | Stage | Why it matters |
|---|---|---|
| Cookies – draft-ietf-httpbis-rfc6265bis | Late stage (check status) | SameSite defaults, cookie prefixes. Browsers already follow it. |
| DMARCbis | Late stage (check status) | Will replace RFC 7489. |
| SCITT – Supply Chain Integrity, Transparency and Trust (architecture and SCRAPI) | WG docs (check status) | Transparency logs for SBOMs, attestations and signed statements. |
| RATS – EAR (Attestation Results), CoRIM (reference values) | WG docs | Formats for remote attestation results. |

### 23.5 NIST (United States)

| Draft | Stage | Why it matters |
|---|---|---|
| ★ SP 800-218 Rev. 1 – SSDF Version 1.2 | ipd Dec 2025; comment period closed Jan 2026; final pending | Next version of the secure development baseline. Issued under EO 14306. |
| SP 800-57 Part 1 Rev. 6 – Key Management | ipd (comments closed Feb 2026) | Updated key management, incl. post-quantum. |
| FIPS 206 – FN-DSA (Falcon) | In development | Compact post-quantum signatures. |
| HQC KEM standard | Draft expected; final planned 2027 | Backup to ML-KEM with different math. |
| SP 800-185 revision – cSHAKE, KMAC, TupleHash, ParallelHash | Draft (comments closed Dec 2026) | |
| SP 800-108 Rev. 2 – Key Derivation (pre-draft call) | Pre-draft (comments to 18 Dec 2026) | |
| SP 800-213 Rev. 1 (ipd) and SP 800-213A (pre-draft) – IoT device guidance and requirement catalog | Drafts | Federal IoT requirements. |
| NIST Cyber AI Profile (CSF 2.0 profile for AI) | Preliminary draft | How to apply CSF to AI systems and AI-enabled attacks. |
| SP 800-100 Rev. 1 – Information Security Handbook | ipd (comments closed Dec 2026) | Leadership-level guide aligned to CSF 2.0. |
| SP 800-70 Rev. 5 – National Checklist Program | ipd | Secure configuration checklists. |
| SP 800-92 Rev. 1 – Log Management | Draft | |
| SP 800-154 – Data-Centric Threat Modeling | Draft (long-standing) | |

### 23.6 European Union

| Draft | Stage | Why it matters |
|---|---|---|
| ★ CRA horizontal standards – EN 40000 series (CEN-CENELEC JTC 13 WG 9) | EN 40000-1-1 (vocabulary) and EN 40000-1-2 (principles, risk management, lifecycle) published Nov 2026. FprEN 40000-1-3 (vulnerability handling) missed its 30 Nov 2026 deadline. EN 40000-1-4 (generic technical controls) expected 2027. | Presumption of conformity starts only after citation in the Official Journal. |
| CRA vertical (product-specific) standards – mostly ETSI | Public drafts | For important and critical products: browsers, password managers, firewalls, OS, routers, smart cards and others. |
| EU AI Act harmonised standards (CEN-CENELEC JTC 21), incl. AI cybersecurity and robustness | Drafts, delayed (check status) | Presumption of conformity for high-risk AI. |
| EUCC delegated act for CRA presumption of conformity | Planned Q4 2026 (check status) | Links Common Criteria certification to CRA. |

### 23.7 ISO/IEC and IEC

| Draft | Stage | Why it matters |
|---|---|---|
| ISO/IEC 27090 – Guidance for addressing security threats to AI systems | In development (check status) | First ISO security standard for AI threats. |
| ISO/IEC 27091 – AI privacy protection | In development (check status) | |
| IEC 62443 revisions (incl. 3-3 and 4-2 updates) and new parts | In development (check status) | Industrial and component requirements. |
| ISO/SAE 21434 revision | In development (check status) | Automotive cybersecurity engineering. |

### 23.8 OpenID Foundation

| Draft | Stage | Why it matters |
|---|---|---|
| OpenID4VP 1.1 and OpenID4VCI 1.1 | Drafts | Next versions. 1.0 Final and HAIP 1.0 Final are already published. |
| IPSIE – Interoperability Profiling for Secure Identity in the Enterprise | Drafts (check status) | Enterprise SSO, provisioning, session and logout profiles. |
| AuthZEN extensions beyond Authorization API 1.0 | Drafts (check status) | Search and batch authorization. |

### 23.9 W3C and WHATWG

| Draft | Stage | Why it matters |
|---|---|---|
| Content Security Policy Level 3 | Working Draft | Browsers already implement most of it. |
| Trusted Types | Working Draft | |
| WebAuthn Level 3 | Candidate Recommendation (check status) | Passkeys features. |
| Digital Credentials API | Working Draft | Browser API for wallet presentations. |
| Note: WHATWG standards (Fetch, URL, HTML) are "living standards" and change all the time. | | |

### 23.10 Open source and industry specifications

| Draft | Stage | Why it matters |
|---|---|---|
| CycloneDX 2.0 | In development | Next SBOM version. |
| SPDX 3.1 | In development (check status) | |
| SLSA 1.2 incl. Source track | Draft (check status) | Adds source-code integrity levels. |
| OpenSSF OSPS Baseline | Versioned releases | Security baseline for open-source projects. |
| Model Context Protocol specification | Dated revisions | Authorization rules change between revisions. Pin the version you implement. |
| Agent2Agent (A2A) protocol (Linux Foundation) | Evolving | Agent-to-agent trust and authentication. |

---

## Status notes (Dec 2026)

- **OAuth 2.1** is still an Internet-Draft (draft-17). Use RFC 6749 + RFC 9700 + RFC 10017 for normative references.
- **New RFCs in 2026:** RFC 10017 (browser-based apps, BCP 212), RFC 10024 (hybrid ML-KEM key agreement for TLS 1.3), RFC 10027 (cross-device flows, BCP 247), RFC 10070 (JWT client authentication updates, audience injection fix).
- **Close to final:** Transaction Tokens and JWT BCP update (both in WG last call), Token Status List (RFC Editor queue), WIMSE Workload Identity Practices (at IESG).
- **NIST SP 800-63-4** became final in July 2025 and replaces 800-63-3. **SSDF 1.2** (SP 800-218 Rev. 1) is a public draft.
- **PQC:** FIPS 203/204/205 are final. FIPS 206 (FN-DSA) is in development. HQC final standard is planned for 2027.
- **OpenID wallets:** OpenID4VP 1.0, OpenID4VCI 1.0 and HAIP 1.0 are Final. Version 1.1 drafts are in progress.
- **EU CRA standards:** EN 40000-1-1 and 1-2 published Nov 2026; vulnerability-handling part 1-3 is late; part 1-4 is expected in 2027.
- **OWASP:** ASVS 5.0 released May 2025. Top 10:2025 released Nov 2025.
