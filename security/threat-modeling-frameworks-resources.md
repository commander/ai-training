# Threat Modeling Frameworks: Resources and Applicability

Purpose: one reference for all major threat modeling frameworks, the best resources for each, and which framework to use for which type of system, including LLM apps and agentic AI.
Related docs: `claude/assessment-checklists-and-ai-agent-testing-method.md` (B2 uses this), `claude/security-standards-and-rfcs-for-developers.md` (Section 2), `claude/llm-agent-security-reading-list.md`.
Last update: 13 Dec 2026.

## How to use this document

- **★** = core resource.
- Items marked "(check URL)" or with no URL: search the title and author.
- **Read Section 1 first.** Most frameworks are parts of one process. They are not alternatives to each other.
- Use the **matrix in Section 9** to choose a combination for a system.
- Use **Section 10** for agentic AI.

**Name warning:** "MAESTRO" means two different things:
- **CSA MAESTRO** = Cloud Security Alliance framework for agentic AI (2025).
- **LINDDUN MAESTRO** = the most detailed variant of the LINDDUN privacy method (KU Leuven).

---

## 1. How the frameworks fit together

Threat modeling answers four questions (Shostack's Four Question Framework):

1. **What are we working on?** → system model (data-flow diagram, architecture, trust boundaries)
2. **What can go wrong?** → threat elicitation aids (STRIDE, LINDDUN, PHANTOM-B, attack trees, attack libraries)
3. **What are we going to do about it?** → mitigations, controls, risk decisions (risk rating, control catalogs)
4. **Did we do a good job?** → validation, testing, review

Frameworks fall into five types:

| Type | Purpose | Examples |
|---|---|---|
| **Process frameworks** | The steps of a full threat modeling activity | Four Questions, PASTA, VAST, OCTAVE, Trike, hTMM, ISO 21434 TARA, IEC 62443-3-2, NIST SP 800-154 |
| **Elicitation aids (mnemonics)** | Help you find threats for each element | STRIDE, STRIDE-LM, LINDDUN, PHANTOM-B, Elevation of Privilege cards, Security Cards, Persona non Grata |
| **Attack libraries / knowledge bases** | Real attacker techniques to check against | MITRE ATT&CK, CAPEC, ATLAS, EMB3D, OWASP Agentic Threats taxonomy, OWASP Top 10 lists |
| **Structural models** | Show attacker paths and stages | Attack trees, kill chains (Lockheed, ICS, unified), Diamond Model, attack graphs |
| **Risk rating / quantification** | Decide priority | FAIR, NIST SP 800-30, ISO/IEC 27005, CVSS, OWASP Risk Rating; DREAD (avoid; see 6.3) |
| **Domain frameworks** | Built for one domain | CSA MAESTRO (agentic AI), OWASP MAS guide, LINDDUN (privacy), ISO/SAE 21434 (vehicles), IEC 62443 (OT), MITRE EMB3D (devices) |

A typical good combination: **Four Questions + data-flow diagram + STRIDE + an attack library + a risk method**. Add domain frameworks where they apply.

---

## 2. Foundational books

| Book | Author | Year | Why read it |
|---|---|---|---|
| ★ Threat Modeling: Designing for Security | Adam Shostack (Wiley) | 2014 | The standard reference. STRIDE, attack trees, DFDs, process. |
| ★ Threat Modeling: Designing for Security in an AI World (2nd ed.) | Adam Shostack (Wiley) | Feb 2027 (pre-order) | About half new or rewritten. Two new LLM chapters: using LLMs to threat model, and threats to LLMs/ML. Updated Four Question Framework. |
| Threats: What Every Engineer Should Learn from Star Wars | Adam Shostack (Wiley) | 2023 | Teaches the threat categories in an easy way. Good for training developers. |
| ★ Threat Modeling: A Practical Guide for Development Teams | Izar Tarandach & Matthew J. Coles (O'Reilly) | 2020 | Practical survey of methods, incl. continuous threat modeling. |
| Risk Centric Threat Modeling: Process for Attack Simulation and Threat Analysis | Tony UcedaVélez & Marco Morana (Wiley) | 2015 | The PASTA book. |
| Designing Secure Software: A Guide for Developers | Loren Kohnfelder (No Starch) | 2021 | Co-creator of STRIDE. Design-level security for developers. |
| Securing Systems: Applied Security Architecture and Threat Models | Brook Schoenfield (CRC) | 2015 | Architecture risk assessment in practice. |
| Threat Modeling Best Practices | Derek Fisher (Packt) | Oct 2025 | Recent survey, incl. modern systems. |
| Security Engineering (3rd ed.) | Ross Anderson (Wiley) | 2020 | Background on threat models across many domains. Free chapters online. |
| Building Secure and Reliable Systems | Google (O'Reilly) | 2020 | Ch. 2 "Understanding Adversaries" and design chapters. Free online. |

---

## 3. Process frameworks

### 3.1 ★ Four Question Framework (Shostack)
- **What:** The simplest complete process. Works with any elicitation aid.
- **Best for:** All systems. Default starting point.
- **Resources:**
  - ★ The Four Question Framework for Threat Modeling (whitepaper) – https://shostack.org/whitepapers/
  - Fast, Cheap and Good: An Unusual Tradeoff Available in Threat Modeling (whitepaper) – same page
  - ★ Threat Modeling Manifesto – https://www.threatmodelingmanifesto.org (values and principles, 2020)
  - Threat Modeling Capabilities (community catalog of what a mature practice can do) – threatmodelingmanifesto.org / Threat Modeling Connect (check URL)
  - A Guide to Threat Modelling for Developers ("little and often") – https://martinfowler.com/articles/agile-threat-modelling.html (Jim Gumbley)
  - OWASP Threat Modeling Cheat Sheet and OWASP Threat Modeling Process – https://owasp.org/www-community/Threat_Modeling_Process
  - MDN: Threat modeling frameworks and tools – https://developer.mozilla.org/en-US/docs/Web/Security/Threat_modeling/Frameworks

### 3.2 PASTA – Process for Attack Simulation and Threat Analysis
- **What:** Seven-stage, risk-centric process. Starts from business objectives; ends with attack simulation and risk analysis.
- **Best for:** Large, business-critical systems (finance, healthcare, regulated SaaS) where you must link threats to business impact.
- **Weak for:** Fast agile teams; heavy effort.
- **Resources:** UcedaVélez & Morana book (above); VerSprite PASTA whitepapers and talks (check URL).

### 3.3 VAST – Visual, Agile and Simple Threat modeling
- **What:** Separate application models and operational (infrastructure) models; designed to scale with tooling.
- **Best for:** Large organizations with many teams and an automated tool (ThreatModeler).
- **Resources:** ThreatModeler whitepapers (vendor material; check URL).

### 3.4 OCTAVE / OCTAVE Allegro
- **What:** Organization-level, asset-centric risk assessment (CERT/SEI).
- **Best for:** Enterprise IT risk programs, not individual app design.
- **Resources:** Caralli et al. – Introducing OCTAVE Allegro (SEI Technical Report CMU/SEI-2007-TR-012).

### 3.5 Trike
- **What:** Requirements-based model (actors, assets, allowed actions) that derives threats and risk.
- **Best for:** Systems with a clear access-control matrix. Mainly of historical/academic interest.
- **Resources:** Saitta, Larcom, Eddington – Trike v1 Methodology Document (2005).

### 3.6 hTMM – Hybrid Threat Modeling Method (SEI)
- **What:** Combines Security Cards, Persona non Grata and STRIDE.
- **Best for:** Teams that want more creative and complete coverage.
- **Resources:** Mead et al. – A Hybrid Threat Modeling Method (SEI Technical Note CMU/SEI-2018-TN-002).

### 3.7 NIST SP 800-154 (draft) – Data-Centric System Threat Modeling
- **What:** Threat modeling centered on data: where it is stored, sent, processed.
- **Best for:** Data-heavy systems; data protection programs.

### 3.8 Risk-assessment standards used as process frameworks
- **NIST SP 800-30 Rev. 1** – Guide for Conducting Risk Assessments.
- **ISO/IEC 27005:2022** – Information security risk management.
- **Best for:** Organization and system-level risk registers that must meet ISO 27001 or NIST requirements.

---

## 4. Threat elicitation aids

### 4.1 ★ STRIDE (and variants)
- **What:** Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. Apply per DFD element (STRIDE-per-element) or per interaction.
- **Best for:** Any software system. The default security mnemonic.
- **Variants:** **STRIDE-LM** (adds Lateral Movement; Lockheed Martin) for networks and enterprise IT.
- **Resources:**
  - ★ Loren Kohnfelder & Praerit Garg – The threats to our products (Microsoft, 1999) – origin of STRIDE
  - ★ Shostack – Threat Modeling (2014), Part II
  - ★ Elevation of Privilege card game (Shostack, Microsoft; now open source, also OWASP Cornucopia as a web-app variant)
  - Microsoft Learn – Threat Modeling Tool and STRIDE threat categories documentation
  - Adam Shostack – Experiences Threat Modeling at Microsoft (2008)

### 4.2 ★ LINDDUN (privacy)
- **What:** Linking, Identifying, Non-repudiation, Detecting, Data disclosure, Unawareness & unintervenability, Non-compliance. Knowledge base updated in 2024.
- **Variants:** **LINDDUN GO** (33-card lightweight deck), **LINDDUN PRO** (systematic, DFD-based), **LINDDUN MAESTRO** (most thorough).
- **Best for:** Any system that processes personal data. Needed for DPDP, GDPR privacy-by-design and DPIAs.
- **Resources:**
  - ★ https://linddun.org – method, cards, tutorials
  - NIST Privacy Framework resource entry for LINDDUN
  - Kim Wuyts – PhD thesis on LINDDUN (KU Leuven, 2015)
  - [New 2026] GenAI privacy threat modeling framework built on LINDDUN – arXiv 2603.06051 (adds about 100 GenAI examples)
  - PILLAR: an AI-powered privacy threat modeling tool (LINDDUN + LLM) – arXiv 2410.08755
  - Spanish DPA (AEPD) guidance on privacy threat modelling – https://aepd.es

### 4.3 ★ PHANTOM-B (LLM components) [New 2026]
- **What:** A STRIDE-analogous mnemonic for the LLM parts of a system, from Shostack + Associates. Complements STRIDE; does not replace it.
- **Best for:** Fast threat modeling of LLM features, RAG and agents.
- **Resources:**
  - ★ PHANTOM-B: A STRIDE Analog for LLMs (whitepaper) – https://shostack.org/whitepapers/
  - Why PHANTOM-B? – https://shostack.org/blog/why-phantom-b/
  - Talk: Threat Modeling LLMs: The PHANTOM-B Model (Black Hat USA 2026)

### 4.4 Creative aids
- **Security Cards** (University of Washington, Denning, Friedman, Kohno, 2013) – brainstorm human impact, adversary motives, resources, methods.
- **Persona non Grata** (Cleland-Huang et al., 2014) – describe the attacker as a persona.
- **Elevation of Privilege**, **OWASP Cornucopia**, **LINDDUN GO**, **Elevation of MLsec** (Berryville IML; check URL) – card games for workshops.

---

## 5. Attack libraries and knowledge bases

| Library | Domain | Use |
|---|---|---|
| ★ MITRE ATT&CK (Enterprise, Mobile, ICS) – https://attack.mitre.org | Enterprise, mobile, OT | Real attacker techniques; check threat models against them. |
| ★ MITRE CAPEC – https://capec.mitre.org | Software | Attack patterns linked to CWE. |
| ★ MITRE ATLAS – https://atlas.mitre.org | AI/ML, LLM, agents | Techniques and case studies against AI systems. |
| MITRE EMB3D – https://emb3d.mitre.org | Embedded devices | Device threats linked to mitigations. |
| MITRE D3FEND – https://d3fend.mitre.org | Defense | Map mitigations to techniques. |
| OWASP Top 10 lists (Web 2025, API 2023, LLM 2026, Agentic 2026) | App, AI | Check coverage of common failure types. |
| ★ OWASP Agentic AI – Threats and Mitigations (taxonomy T1–T17) v1.1, Dec 2025 – https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/ | Agentic AI | Reference threat model and taxonomy behind the Agentic Top 10. |
| NIST AI 100-2 E2025 – Adversarial ML taxonomy | AI/ML | Official terms for AI attacks. |
| ENISA Threat Landscape and ENISA AI threat landscape reports | General, AI | European threat catalogs. |

---

## 6. Structural models and risk rating

### 6.1 Attack trees
- ★ Bruce Schneier – Attack Trees (Dr. Dobb's Journal, 1999) – https://www.schneier.com/academic/archives/1999/12/attack_trees.html
- Shostack – Threat Modeling (2014), Ch. 4
- Kordy, Piètre-Cambacédès, Schweitzer – DAG-Based Attack and Defense Modeling: Don't Miss the Forest for the Attack Trees (Computer Science Review, 2014) – survey
- **Best for:** High-value assets with many paths (payment fraud, key theft, safety-critical functions).

### 6.2 Kill chains and intrusion models
- ★ Hutchins, Cloppert, Amin – Intelligence-Driven Computer Network Defense (Lockheed Martin Cyber Kill Chain, 2011)
- Assante & Lee – The Industrial Control System Cyber Kill Chain (SANS, 2015)
- Paul Pols – The Unified Kill Chain (2017)
- Caltagirone et al. – The Diamond Model of Intrusion Analysis (2013)
- **Best for:** Enterprise and OT defense design; detection coverage.

### 6.3 Risk rating
- ★ **FAIR** (Factor Analysis of Information Risk) – Open Group standard; book: Freund & Jones, *Measuring and Managing Information Risk* (2014).
- Douglas Hubbard & Richard Seiersen – *How to Measure Anything in Cybersecurity Risk* (2nd ed., 2023).
- **OWASP Risk Rating Methodology** – simple likelihood × impact for app findings.
- **CVSS v4.0** – technical severity of vulnerabilities; not a full risk method.
- **DREAD** – Microsoft stopped using it because scores were subjective and inconsistent. Know it, but do not use it as the main method.

---

## 7. Domain frameworks (non-AI)

| Domain | Framework | Key resources |
|---|---|---|
| Automotive | ★ ISO/SAE 21434 TARA; UNECE R155 | ISO/SAE 21434:2021 standard; SAE J3061 (predecessor); EVITA and HEAVENS methods (research projects) |
| Industrial / OT / robotics | ★ IEC 62443-3-2 (risk assessment, zones and conduits) | IEC 62443-3-2:2020; NIST SP 800-82 Rev. 3; ICS Kill Chain; MITRE ATT&CK for ICS |
| Embedded / IoT | ★ MITRE EMB3D; ETSI EN 303 645 | EMB3D threat model; ETSI TS 103 701 (test spec); NIST IR 8259 |
| Medical devices | AAMI TIR57; MITRE/MDIC Playbook for Threat Modeling Medical Devices (2021) | FDA premarket cybersecurity guidance (threat model required for submissions) |
| Aviation | DO-326A / DO-356A (security risk assessment) | RTCA/EUROCAE documents |
| Space | NIST IR 8401 (satellite ground segment); Aerospace Corp SPARTA matrix | https://sparta.aerospace.org |
| Cloud / microservices | STRIDE per service + cloud attack libraries | NIST SP 800-204 series; CSA Cloud Controls Matrix; Microsoft "Threat modeling for Azure" guidance |
| Privacy | ★ LINDDUN; ISO/IEC 29134 (PIA) | See 4.2 |

---

## 8. AI/ML and LLM threat modeling (non-agentic)

| Resource | Source | Year | Why read it |
|---|---|---|---|
| ★ Threat Modeling AI/ML Systems and Dependencies | Microsoft (Learn) | 2019, updated | Adds ML questions to the SDL threat modeling process. |
| ★ Failure Modes in Machine Learning | Kumar et al. (Microsoft, Harvard Berkman Klein) | 2019 | Taxonomy of intentional and unintentional ML failures. |
| ★ An Architectural Risk Analysis of Machine Learning Systems | Berryville Institute of ML (McGraw et al.) | 2020 | 78 risks across ML components. |
| An Architectural Risk Analysis of Large Language Models | Berryville Institute of ML | 2024 | 81 LLM-specific risks; "black box" foundation model problem. |
| ★ Google Secure AI Framework (SAIF) and SAIF Risk Map | Google | 2023, 2024 | Component-based map of AI risks and controls. https://saif.google |
| Guidelines for Secure AI System Development | UK NCSC, CISA and partners | 2023 | Secure design, development, deployment, operation of AI. |
| NIST AI RMF 1.0 and AI 600-1 (GenAI Profile) | NIST | 2023, 2024 | Risk management framing for AI. |
| ★ OWASP Top 10 for LLM Applications 2026 | OWASP | Aug 2026 | Use as a coverage check after elicitation. |
| OWASP AI Exchange | OWASP | ongoing | Large open guide; threat model by AI lifecycle. https://owaspai.org |
| ★ PHANTOM-B | Shostack + Associates | 2026 | See 4.3. |
| GenAI privacy extension of LINDDUN | arXiv 2603.06051 | 2026 | Privacy threats in GenAI chatbots. |
| Microsoft AI Bug Bar / vulnerability severity classification for AI systems | Microsoft MSRC | 2023+ | How a vendor rates AI-specific findings. |

---

## 9. Applicability matrix: which framework for which system

| System type | Process | Elicitation | Attack library | Risk rating | Notes |
|---|---|---|---|---|---|
| Web app / API | Four Questions | STRIDE (+ Cornucopia) | CAPEC, OWASP Top 10 / API Top 10 | OWASP Risk Rating or CVSS | Add LINDDUN if personal data. |
| Mobile app | Four Questions | STRIDE | ATT&CK Mobile, MASVS | CVSS | Model the backend API too. |
| Cloud-native / microservices | Four Questions or VAST (at scale) | STRIDE per service, per trust boundary | ATT&CK Cloud | FAIR for big decisions | Identity and IAM paths are the main risk. |
| Enterprise IT / network | NIST 800-30 or ISO 27005; OCTAVE Allegro | STRIDE-LM; attack graphs | ATT&CK Enterprise | FAIR | Lambert: attackers think in graphs. |
| Business-critical / regulated (bank, health SaaS) | PASTA | STRIDE + attack trees | ATT&CK, CAPEC | FAIR | PASTA links threats to business impact. |
| Privacy-heavy (consumer, health, HR) | Four Questions | ★ LINDDUN GO / PRO | – | ISO 29134 PIA | Required for DPDP / GDPR DPIA work. |
| Embedded / IoT device | Four Questions | STRIDE | ★ EMB3D | CVSS | ETSI EN 303 645 as baseline. |
| OT / ICS / robotics | ★ IEC 62443-3-2 | STRIDE per zone/conduit | ATT&CK for ICS; ICS Kill Chain | Consequence-based (safety impact) | Combine with safety analysis (IEC TR 63069). |
| Automotive | ★ ISO/SAE 21434 TARA | STRIDE (HEAVENS) | Automotive attack catalogs; UNECE R155 Annex 5 | 21434 risk matrix | Mandatory for type approval. |
| Medical device | AAMI TIR57 / MITRE-MDIC playbook | STRIDE | CAPEC, EMB3D | CVSS + medical rubric | FDA expects a threat model. |
| Safety-critical (avionics, rail, space) | DO-326A / CLC/TS 50701 / SPARTA | STRIDE + attack trees | SPARTA (space) | Domain risk matrix | Link to safety hazards. |
| ML pipeline (training, data) | Four Questions + BIML ARA | STRIDE + ML failure modes | ★ ATLAS; NIST AI 100-2 | CVSS / AI bug bar | Data and model poisoning focus. |
| LLM app / RAG / chatbot | Four Questions | STRIDE + ★ PHANTOM-B | ATLAS; OWASP LLM Top 10 2026 | AI rating (see assessment doc B6) | Add LINDDUN for personal data. |
| Single AI agent with tools | Four Questions + ★ CSA MAESTRO layers | STRIDE + PHANTOM-B + OWASP Agentic taxonomy | ATLAS; OWASP Agentic Top 10 | AI rating | Run trifecta and Rule of Two screens. |
| Multi-agent system | ★ CSA MAESTRO + OWASP MAS guide | OWASP Agentic taxonomy | ATLAS | AI rating | Focus on inter-agent trust and cascades. |
| Coding / CI agents | Four Questions + MAESTRO | STRIDE + PHANTOM-B | ATLAS; supply-chain catalogs | AI rating | Untrusted repo content is the main input. |

---

## 10. Agentic AI threat modeling

### 10.1 Recommended combined approach

1. **What are we working on?** Build an inventory and data-flow diagram of agents, models, tools, MCP servers, memory, RAG sources, identities and output sinks. Map components to the **seven CSA MAESTRO layers**: foundation models, data operations, agent frameworks, deployment and infrastructure, evaluation and observability, security and compliance, agent ecosystem.
2. **Quick screens:** Willison's **lethal trifecta** and Meta's **Agents Rule of Two** for each agent context.
3. **What can go wrong?**
   - **STRIDE** for conventional components (APIs, storage, identity).
   - **PHANTOM-B** for LLM components.
   - **OWASP Agentic Threats taxonomy (T1–T17)** for agent-specific threats (memory poisoning, tool misuse, privilege compromise, cascading hallucination, intent breaking, rogue agents, etc.).
   - **Cross-layer threats** with MAESTRO (for example: poisoned data at layer 2 → tool execution at layer 3/4 → propagation to peer agents at layer 7).
   - **LINDDUN** if agents process personal data.
4. **Check coverage** against **OWASP Agentic Top 10 2026 (ASI01–ASI10)**, **OWASP LLM Top 10 2026** and **MITRE ATLAS**.
5. **What are we going to do about it?** Choose system-level controls first (least agency, scoped identity, egress control, human approval, plan/data separation). Use the design patterns in 10.3.
6. **Did we do a good job?** Validate with the test catalog in `claude/assessment-checklists-and-ai-agent-testing-method.md` (Part B) and the OWASP/CSA Agentic AI Red Teaming Guide.

### 10.2 Core agentic threat modeling resources

| Resource | Source | Year | Why read it |
|---|---|---|---|
| ★ Agentic AI Threat Modeling Framework: MAESTRO – https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro | CSA (Ken Huang) | Feb 2025 | Original MAESTRO post. Compares STRIDE, PASTA, LINDDUN, OCTAVE, Trike, VAST for agents. |
| Applying MAESTRO to Real-World Agentic AI Threat Models: From Framework to CI/CD Pipeline – https://cloudsecurityalliance.org/blog/2026/02/11/applying-maestro-to-real-world-agentic-ai-threat-models-from-framework-to-ci-cd-pipeline | CSA (Leath, Huang) | Feb 2026 | Automated, continuous MAESTRO threat modeling (TITO tool). |
| MAESTRO: Layered Threat Modeling for Agentic AI Ecosystems – https://labs.snyk.io/resources/maestro-threat-modeling/ | Snyk Labs | Feb 2026 | Practical walkthrough. |
| MAESTRO Is Now the De Facto Industry Standard for Agentic AI Threat Modeling | CSA (Ken Huang) | Dec 2026 | Adoption status and how MAESTRO combines with STRIDE, OWASP and ATLAS. Written by the framework's author. |
| ★ Agentic AI – Threats and Mitigations v1.1 – https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/ | OWASP ASI | Feb 2025, v1.1 Dec 2025 | Reference architecture, reference threat model, taxonomy, four example threat models. |
| ★ Multi-Agentic System Threat Modeling Guide v1.0 – https://genai.owasp.org/resource/multi-agentic-system-threat-modeling-guide/ | OWASP ASI | Apr 2025 | Applies the taxonomy to multi-agent systems with MAESTRO. |
| Extending the OWASP Multi-Agentic System Threat Modeling Guide – arXiv 2508.09815 | Krawiecka, Schroeder de Witt | 2025 | Adds multi-agent threat classes (emergent insider threats, multi-agent backdoors). |
| ★ OWASP Top 10 for Agentic Applications 2026 | OWASP | Dec 2025 | Coverage check. |
| Securing Agentic Applications Guide (v2) | OWASP ASI | Nov 2026 | Secure design guidance after threat modeling. |
| Agent Control Standard (ACS) | OWASP GenAI | 2026 | Control requirements for agents. |
| GenAI Security Industry Framework Crosswalk | OWASP GenAI | Sep 2026 | Maps OWASP lists to NIST, ISO, MITRE and others. |
| Agentic AI Red Teaming Guide | CSA with OWASP | 2025 | Turns MAESTRO threat paths into twelve test categories. |
| ★ Google's Approach for Secure AI Agents: An Introduction – https://research.google/pubs/an-introduction-to-googles-approach-for-secure-ai-agents/ | Google (Díaz, Kern, Olive) | May 2025 | Three principles: defined human controllers, limited powers, observable actions. Key risks: rogue actions and data disclosure. |
| Securing the future of AI agents (AI Control Roadmap) – https://deepmind.google/blog/securing-the-future-of-ai-agents/ | Google DeepMind | Jun 2026 | Treats untrusted agents like insider threats. Includes a threat-modelling framework and threat taxonomy for AI control. |
| Taxonomy of Failure Modes in Agentic AI Systems | Microsoft AI Red Team | Apr 2025 | Security and safety failure modes for agents; includes a memory-poisoning case study. |
| Securing Agentic AI: A Comprehensive Threat Model and Mitigation Framework (ATFAA / SHIELD) – arXiv 2504.19956 (check number) | Narajala, Narayan | 2025 | Academic agent threat model. |
| Securing Agentic AI: Threat Modeling and Risk Analysis for a Network Monitoring Agentic AI System – arXiv 2508.10043 | Academic | 2025 | Worked MAESTRO example. |
| MITRE ATLAS agent techniques and case studies – https://atlas.mitre.org | MITRE | ongoing | Attack library for agents. |

### 10.3 Design patterns to use as mitigations
These are in `claude/llm-agent-security-reading-list.md` §4.2. The most useful:
- ★ Willison – The Lethal Trifecta (2025)
- ★ Meta – Agents Rule of Two (2025)
- ★ Beurer-Kellner et al. – Design Patterns for Securing LLM Agents against Prompt Injections (2025)
- ★ Debenedetti et al. – CaMeL: Defeating Prompt Injections by Design (2025)
- Costa et al. – FIDES: information-flow control for agents (2025)

---

## 11. Tools

| Tool | Type | Notes |
|---|---|---|
| Microsoft Threat Modeling Tool | Desktop, STRIDE per element | Free; Windows only; Azure templates. |
| ★ OWASP Threat Dragon | Open source, web/desktop | STRIDE, LINDDUN, CIA; DFD diagrams. |
| pytm (OWASP) | Threat model as code (Python) | Generates DFDs and findings from code. |
| Threagile | Threat model as code (YAML) | Risk rules; fits CI pipelines. |
| IriusRisk, ThreatModeler, others | Commercial platforms | Template libraries; IriusRisk implements MAESTRO. |
| STRIDE GPT | Open source, LLM-assisted | Generates STRIDE threats and attack trees from a description. Check results by hand. |
| PILLAR | Research tool, LLM + LINDDUN | Privacy threat modeling. |
| Elevation of Privilege, OWASP Cornucopia, LINDDUN GO | Card games | Workshops and training. |

**Using LLMs to threat model:** useful for drafting and for finding missed threats. They also produce plausible but generic threats. Always review the output. Shostack's 2nd edition has a full chapter on this.

---

## 12. Research and comparisons

| Resource | Source | Year | Why read it |
|---|---|---|---|
| ★ Threat Modeling: A Summary of Available Methods | Shevchenko et al. (SEI) | 2018 | Short comparison of 12 methods. |
| A Systematic Literature Review on Threat Modeling | Xiong & Lagerström (Computers & Security) | 2019 | Academic overview. |
| Threat modeling – a systematic literature review | Bygdås et al. (Computers & Security, check details) | 2023 | Newer review. |
| Shostack – Experiences Threat Modeling at Microsoft | Microsoft | 2008 | Lessons from scaling. |
| Reflecting on 20 years of work to scale threat modeling | Shostack blog | 2026 | History and current state. https://shostack.org/blog/ |
| Why threat modeling is the technique that survives AI disruption – https://shostack.org/blog/threat-modeling-technique-survives-ai-disruption/ | Shostack + Associates | 2026 | Argument for threat modeling in AI-heavy development. |

---

## 13. Suggested learning path

1. **Week 1:** Threat Modeling Manifesto, Four Question whitepaper, Fowler "little and often" guide, play Elevation of Privilege.
2. **Week 2:** Shostack (2014) Parts I–II or Tarandach & Coles; practise STRIDE on one real system with OWASP Threat Dragon.
3. **Week 3:** LINDDUN GO for the same system; attack trees for its most valuable asset; FAIR basics.
4. **Week 4:** AI: Microsoft Failure Modes in ML, BIML LLM ARA, PHANTOM-B whitepaper, OWASP Agentic Threats and Mitigations, CSA MAESTRO; then threat model one agent with the approach in 10.1.
5. **Domain extra:** ISO/SAE 21434, IEC 62443-3-2, EMB3D or MITRE-MDIC playbook as needed.
6. **2027:** Read Shostack's 2nd edition when it is released (Feb 2027).
