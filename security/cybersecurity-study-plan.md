# Cyber Security Overview: 5-Day Study Plan for a Software Architect

**Status date:** 30 October 2026. All versions and exam dates in this document were checked on this date.
**Time:** 1 hour each day, for 5 days. Days 6 and 7 are optional.
**Reader:** A software architect who knows secure SDLC, but who is new to the cyber security domain.

---

## 1. How to use this plan

- Do the days in sequence. Each day builds on the previous day.
- Spend approximately 40 minutes on the "core" items and 20 minutes on the "map to your work" task.
- Do not read every link from start to end. Read the summary pages first. Keep the full documents for later reference.
- At the end of each day, write 5 lines: what is new to you, and how it changes one of your designs.

### Current versions to use (October 2026)

| Item | Current version | Note |
|---|---|---|
| OWASP Top 10 (web apps) | **2025** | Final release. Replaces 2021. Adds "Software Supply Chain Failures" and "Mishandling of Exceptional Conditions". SSRF is now part of Broken Access Control. |
| OWASP Top 10 for LLM Applications | **2025** (v2.0) | For chatbot, copilot, and RAG systems. |
| OWASP Top 10 for Agentic Applications | **First edition** (Dec 2025) | For autonomous AI agents. Use it together with the LLM Top 10. |
| NIST Cybersecurity Framework | **CSF 2.0** (Feb 2024) | Still current. Added the "Govern" function. |
| MITRE ATT&CK | **v20** (13 Oct 2026) | v19 (Apr 2026) split "Defense Evasion" into "Stealth" and "Impair Defenses". v20 adds prompt-injection and other AI techniques. Make sure that the website shows v20 before you use it. |
| CyBOK (body of knowledge) | **v1.1** | Still the latest version. Free. |
| MIT 6.566 Computer Systems Security | **Spring 2026** lectures | Free videos on YouTube. |

### Do NOT use these (outdated)

- OWASP Top 10 **2021** material.
- NIST CSF **1.1** material.
- ATT&CK material that shows a single "Defense Evasion" tactic (before v19).
- Security+ **SY0-601** material (retired 2024).
- CASP+ **CAS-004** material (retired June 2025; the certification is now "SecurityX").
- Old "OSCP" guides that mention 10 bonus points (removed).

---

## 2. Five-day plan

### Day 1: The domain map and the vocabulary

**Goal:** Know the parts of the cyber security domain and the basic terms.

Core (40 min):
1. **CyBOK v1.1, "Introduction to CyBOK"** (read sections 1–2 and look at the diagram of the 21 knowledge areas). This is the best one-page map of the full domain.
   https://www.cybok.org/knowledgebase1_1/
2. **MIT 6.566 (Spring 2026), Lecture 1: Introduction** (video). It teaches the "threat model" view: policy, threat model, mechanism.
   https://css.csail.mit.edu/6.566/2026/

Map to your work (20 min):
- Make a list of the 21 CyBOK knowledge areas. Mark each one as "I know", "I know a little", or "new". This list is your plan for later deep study.

Key terms to know after Day 1: CIA triad, threat, vulnerability, risk, exploit, attack surface, defense in depth, least privilege, threat actor.

---

### Day 2: Governance, risk, and the frameworks

**Goal:** Know how an organization manages security as a business risk.

Core (40 min):
1. **NIST CSF 2.0** – read the "Quick Start Guides" and the summary of the six functions: Govern, Identify, Protect, Detect, Respond, Recover.
   https://www.nist.gov/cyberframework
2. **NIST SP 800-207 Zero Trust Architecture** – read the executive summary and section 3 (logical components). This is the most important architecture model in the domain today.
   https://csrc.nist.gov/pubs/sp/800/207/final
3. Skim the names of the main standards and regulations, so you recognize them: ISO/IEC 27001, SOC 2, PCI DSS 4.0, GDPR, India DPDP Act, EU NIS2, EU AI Act.

Map to your work (20 min):
- Take one system that you designed. Write one control for each CSF function.

---

### Day 3: The attacker view (threats and offensive security)

**Goal:** Know how attacks occur and how defenders describe them.

Core (40 min):
1. **MITRE ATT&CK** – read "Getting Started", then look at the Enterprise matrix. Know the difference between a tactic (the "why") and a technique (the "how").
   https://attack.mitre.org/
2. **Lockheed Martin Cyber Kill Chain** – a simpler model of the attack sequence. Compare it with ATT&CK.
3. **CISA Known Exploited Vulnerabilities (KEV) catalog** – look at the list. It shows which vulnerabilities attackers use now.
   https://www.cisa.gov/known-exploited-vulnerabilities-catalog
4. **Verizon Data Breach Investigations Report (DBIR), latest edition** – read the executive summary only. It gives data on how real breaches start (stolen credentials, phishing, vulnerability exploitation, third parties).

Optional (audio, for travel time): **Darknet Diaries** podcast. Real stories of attacks.

Map to your work (20 min):
- Select 5 ATT&CK techniques that apply to your system (for example: valid accounts, exploit public-facing application, supply chain compromise). Write one design control for each.

---

### Day 4: Application, cloud, supply chain, and AI security

**Goal:** Connect your secure-SDLC knowledge to the current threat lists.

Core (40 min):
1. **OWASP Top 10:2025** – read the Introduction page and the list. Compare with what you know from 2021.
   https://owasp.org/Top10/2025/
2. **OWASP Top 10 for LLM Applications 2025** – read the list and LLM01 (Prompt Injection).
   https://genai.owasp.org/llm-top-10/
3. **OWASP Top 10 for Agentic Applications** – read the list. Read ASI01 (Agent Goal Hijack) and ASI02 (Tool Misuse).
   https://genai.owasp.org/
4. **SLSA** (Supply-chain Levels for Software Artifacts) – read the "About" page.
   https://slsa.dev/

Map to your work (20 min):
- For one service, write how you control: build provenance, dependency updates, secrets, and (if you use LLMs) the tools that an agent can call.

---

### Day 5: The defender view (operations) and the career map

**Goal:** Know what a security operations team does every day, and how the roles in the industry connect.

Core (40 min):
1. **Security operations concepts** – learn these terms: SOC, SIEM, SOAR, EDR/XDR, threat intelligence, threat hunting, incident response, digital forensics, vulnerability management, penetration testing, red team, blue team, purple team.
   Good source: watch 2–3 short videos from **Professor Messer's free Security+ (SY0-701) course**, section 4 "Security Operations".
   https://www.professormesser.com/
2. **NIST SP 800-61 Rev. 3** (Incident Response Recommendations, April 2025) – read the summary. It now aligns incident response with CSF 2.0.
   https://csrc.nist.gov/pubs/sp/800/61/r3/final
3. **NICE Workforce Framework for Cybersecurity** – look at the list of work roles. It shows the job families in the domain.
   https://niccs.cisa.gov/workforce-development/nice-framework

Map to your work (20 min):
- Write what logs and telemetry your system sends to a SOC. Write how an on-call engineer would detect and contain one attack from Day 3.

---

### Optional Days 6–7: Practice

- **PortSwigger Web Security Academy** (free, hands-on labs). Do the SQL injection and access-control labs.
  https://portswigger.net/web-security
- **TryHackMe** "Pre Security" or "Cyber Security 101" path (beginner, browser-based labs).
- **OWASP Threat Dragon** or **Microsoft Threat Modeling Tool** – model one of your own systems.

---

## 3. Longer structured courses (after the 5 days)

| Course | Type | Time | Why |
|---|---|---|---|
| MIT 6.566 Computer Systems Security (Spring 2026) | Free video lectures | ~25 lectures | Deep, design-level. Best fit for an architect. Includes a 2026 lecture on supply-chain security. https://css.csail.mit.edu/6.566/2026/ |
| Google Cybersecurity Professional Certificate (Coursera) | Paid course (approx. USD 49/month) | 3–6 months | Broad, beginner-friendly. Updated in 2026 with AI content. https://www.coursera.org/professional-certificates/google-cybersecurity |
| Professor Messer Security+ SY0-701 | Free videos | ~20 hours | Fast, broad coverage of all basic topics. |
| ISC2 Certified in Cybersecurity (CC) self-paced course | Paid now | ~15 hours | Note: the free "One Million CC" program closed to new users on 20 May 2026. |

---

## 4. Certifications

### Recommended path for a software architect

1. **Start (optional, to validate breadth):** CompTIA Security+ or ISC2 CC.
2. **Main target:** ISC2 **CSSLP** (closest to your current work) and/or ISC2 **CISSP** (the most recognized general certification).
3. **Architect specialization:** **CISSP-ISSAP**, CompTIA **SecurityX**, or **SABSA** Chartered Security Architect.
4. **Cloud:** ISC2 **CCSP** or a cloud provider security specialty.
5. **Management track (optional):** ISACA **CISM**.

### Certification table

| Certification | Body | Level | Focus | Fit for you | Status on 30 Oct 2026 |
|---|---|---|---|---|---|
| **Security+** | CompTIA | Entry | Broad fundamentals | Good fast validation | SY0-701 is current. **SY0-801 (V8) launches 17 Nov 2026**. SY0-701 (English) retires 11 Jun 2027. V8 adds more AI-risk and security-operations content. |
| **CC (Certified in Cybersecurity)** | ISC2 | Entry | Basic concepts | Optional | Free program closed 20 May 2026. Outline refreshed 1 Sep 2026 with AI topics. |
| **CSSLP** | ISC2 | Advanced | Secure software lifecycle (8 domains, incl. secure supply chain) | **Very high** | Outline effective 15 Sep 2023 is current. Needs 4 years of SDLC experience. |
| **CISSP** | ISC2 | Advanced | All 8 security domains, management and architecture | **High** – the "standard" credential | Outline of 15 Apr 2024 is current. ISC2 added AI guidance in Apr 2026. **New outline from 15 Apr 2027.** Needs 5 years of experience in 2 of 8 domains. |
| **CISSP-ISSAP** | ISC2 | Expert | Security architecture | **Very high** (after CISSP) | Concentration on top of CISSP. |
| **CCSP** | ISC2 | Advanced | Cloud security | High if you design cloud systems | **Revised outline effective 1 Aug 2026** (AI/ML security added across all 6 domains). |
| **SecurityX** (was CASP+) | CompTIA | Expert | Hands-on enterprise security architecture and engineering | High | CAS-005 is current (since Dec 2024). Domains: GRC 20%, Architecture 27%, Engineering 31%, Operations 22%. |
| **CISM** | ISACA | Advanced | Security management and governance | Medium (if you move to leadership) | **New outline from 3 Nov 2026.** Adds enterprise architecture and information security architecture. |
| **SABSA Foundation / Practitioner** | SABSA Institute | Advanced | Business-driven security architecture method | High for enterprise architects | Method-based; similar in style to TOGAF. |
| **OSCP+** | OffSec | Advanced, practical | Penetration testing (hands-on 24-hour exam) | Medium – useful to understand attackers | **Scaled scoring starts 1 Dec 2026.** OSCP+ expires after 3 years; OSCP is lifetime. Approx. USD 1,749 with course. |
| **GIAC (for example GSEC, GCIH, GWEB, GCSA)** | GIAC / SANS | Intermediate–advanced | Specific technical areas | Medium – high quality, high cost | Usually taken with SANS training. |

### Avoid

- Buying "exam dumps" (sites that sell "actual exam questions"). This breaks the certification agreements and can cause revocation.

---

## 5. Further reading for deep study, by subtopic

### 5.1 Foundations and security engineering
- Ross Anderson, *Security Engineering*, 3rd edition (2020). Many chapters are free. https://www.cl.cam.ac.uk/~rja14/book.html
- Google, *Building Secure and Reliable Systems* (free online). https://sre.google/books/
- CyBOK v1.1 – full knowledge-area documents (free).

### 5.2 Secure design and threat modeling
- Adam Shostack, *Threat Modeling: Designing for Security*.
- Adam Shostack, *Threats: What Every Engineer Should Learn from Star Wars* (2023).
- Loren Kohnfelder, *Designing Secure Software* (2021).
- Threat Modeling Manifesto. https://www.threatmodelingmanifesto.org/
- CISA "Secure by Design" guidance. https://www.cisa.gov/securebydesign

### 5.3 Application and API security
- OWASP Top 10:2025, OWASP API Security Top 10, OWASP ASVS (Application Security Verification Standard) 5.0.
- OWASP Cheat Sheet Series. https://cheatsheetseries.owasp.org/
- OWASP SAMM (Software Assurance Maturity Model).
- PortSwigger Web Security Academy (labs).

### 5.4 Software supply chain
- SLSA framework. https://slsa.dev/
- OpenSSF Scorecard and Sigstore.
- NIST SP 800-218 (Secure Software Development Framework, SSDF).
- SBOM formats: CycloneDX and SPDX.

### 5.5 Cloud and infrastructure security
- CSA (Cloud Security Alliance) Security Guidance and Cloud Controls Matrix.
- AWS / Azure / Google Cloud Well-Architected security pillars.
- CIS Benchmarks and CIS Critical Security Controls v8.1.
- Kubernetes: NSA/CISA Kubernetes Hardening Guide; OWASP Kubernetes Top 10.

### 5.6 Identity and Zero Trust
- NIST SP 800-207 (Zero Trust Architecture).
- NIST SP 800-63-4 (Digital Identity Guidelines, final 2025).
- OAuth 2.0 Security Best Current Practice (RFC 9700).

### 5.7 Cryptography
- Jean-Philippe Aumasson, *Serious Cryptography*, 2nd edition (2024).
- Post-quantum cryptography: NIST FIPS 203, 204, 205 (2024). Learn the migration plan for your systems.

### 5.8 AI and LLM security
- OWASP Top 10 for LLM Applications 2025 and OWASP Top 10 for Agentic Applications.
- MITRE ATLAS (attack knowledge base for AI systems). https://atlas.mitre.org/
- NIST AI Risk Management Framework (AI RMF 1.0) and its Generative AI Profile (NIST AI 600-1).
- ISO/IEC 42001 (AI management system).

### 5.9 Security operations, detection, and incident response
- NIST SP 800-61 Rev. 3 (Incident Response, 2025).
- MITRE ATT&CK v20 and MITRE D3FEND (defensive techniques). https://d3fend.mitre.org/
- Sigma rules (open detection-rule format).

### 5.10 Governance, risk, and compliance
- NIST CSF 2.0 and NIST SP 800-53 Rev. 5 (control catalog).
- ISO/IEC 27001:2022 and ISO/IEC 27002:2022.
- FAIR (Factor Analysis of Information Risk) for quantitative risk.

### 5.11 Offensive security
- PortSwigger Web Security Academy, Hack The Box, TryHackMe.
- *The Web Application Hacker's Handbook* concepts are now best learned from PortSwigger Academy (the book is old).

---

## 6. Stay current (15 minutes each week)

- **CISA KEV catalog** – new exploited vulnerabilities.
- **SANS Internet Storm Center** daily podcast (5 minutes).
- **Risky Business** podcast (weekly news).
- **tl;dr sec** newsletter (application and cloud security).
- **OWASP GenAI Security Project** updates (AI security).

---

## 7. Sources used to check versions and dates

- OWASP Top 10:2025 – https://owasp.org/Top10/2025/
- OWASP LLM Top 10 2025 – https://genai.owasp.org/llm-top-10/
- OWASP Agentic Top 10 – https://www.promptfoo.dev/docs/red-team/owasp-agentic-ai
- CompTIA Security+ V8 – https://www.comptia.org/en/certifications/security/v8/
- Security+ 701 retirement date – https://www.nist.gov/nice/ccw-events/252831
- CompTIA SecurityX – https://comptia.org/blog/comptia-securityx-elevate-your-cybersecurity-offerings
- ISC2 One Million CC program end – https://www.isc2.org/100k
- CISSP 2026 updates – https://www.infosectrain.com/?p=53461
- CCSP outline Aug 2026 – https://certmage.com/?p=20715
- CSSLP outline – https://www.isc2.org/Certifications/csslp/Certification-Exam-Outline
- CISM Nov 2026 update – https://www.isaca.org/about-us/newsroom/press-releases/2026/isaca-updates-cism-exam-content-outline-factoring-in-todays-technologies-security-responsibilities
- OSCP+ scoring update – https://www.offsec.com/blog/oscp-scoring-update/
- MITRE ATT&CK v19 – https://attack.mitre.org/resources/updates/
- MITRE ATT&CK v20 – https://gbhackers.com/mitre-attack-v20-ai-techniques/amp/
- NIST CSF 2.0 – https://nist.gov/nist-work/improved-cybersecurity
- CyBOK v1.1 – https://cybok.org
- MIT 6.566 2026 – https://css.csail.mit.edu/6.858/2026/general.html
- Google Cybersecurity Certificate 2026 update – https://www.coursera.org/programs/it-automation-with-python-jb-ghpfe/professional-certificates/google-cybersecurity
