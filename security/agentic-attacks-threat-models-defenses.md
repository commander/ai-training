# Attacks on Agentic Systems – All Attack Classes, Threat Models and Defenses

Purpose: companion to `claude/llm-agent-security-reading-list.md`. That list focuses on prompt injection, jailbreaks and alignment attacks. This doc covers **all attack classes** against **all types of agentic systems**, plus threat models and defenses.
Last update: 16 Dec 2026.

## How to use this document

- **★** = core paper or article.
- **Agent type tags:** [Tool] tool-using agents · [MCP] MCP / plugin ecosystems · [Web] web and browser agents · [GUI] computer-use / OS agents · [Code] coding agents · [RAG] retrieval systems · [Mem] agents with memory · [MAS] multi-agent systems · [Emb] embodied / robotic / VLA agents · [Fin] financial and Web3 agents · [Ent] enterprise copilots.
- "(check)" = I am not sure of the exact arXiv ID or venue. Search the title.
- Items already in the earlier reading list are marked "(see reading list)" and are only repeated when they are the key paper for a class.

## Map of attack classes

| # | Attack class | Target | Section |
|---|---|---|---|
| 1 | Goal hijack / instruction injection | Model input | Earlier reading list §3–5 |
| 2 | Tool selection and tool misuse attacks | Tool layer | §3 |
| 3 | Tool / MCP / plugin supply chain | Ecosystem | §4 |
| 4 | Memory and state poisoning | Persistent state | §5 |
| 5 | Knowledge / RAG poisoning | Retrieval | §6 |
| 6 | Environment and perception attacks | Web, GUI, sensors | §7 |
| 7 | Backdoors in agents and models | Model weights, fine-tuning | §8 |
| 8 | Multi-agent attacks (communication, collusion, contagion) | Agent network | §9 |
| 9 | Denial of service and resource exhaustion | Availability, cost | §10 |
| 10 | Privacy and data exfiltration | Confidentiality | §11 |
| 11 | Code execution and coding-agent attacks | Host, CI/CD | §12 |
| 12 | Embodied / physical-world attacks | Robots, vehicles | §13 |
| 13 | Financial / Web3 agent attacks | Assets | §14 |
| 14 | Identity, delegation and authorization failures | Identity layer | §15 |
| 15 | Misalignment, scheming and insider-like behavior | The agent itself | §16 |
| 16 | Offensive use of agents | Third parties | §17 |

---

## 1. Surveys and systematizations (start here)

| Item | Year | Why read it |
|---|---|---|
| ★ Chu – A Systematic Survey of Security Threats and Defenses in LLM-Based AI Agents: A Layered Attack Surface Framework – arXiv 2604.23338 | 2026 | Maps 116 papers onto a 7-layer × 4-timescale grid. Shows that research is heavy on jailbreaks and prompt injection, and thin on multi-agent collusion and ecosystem supply chain. Includes an Agent Bill of Materials (ABOM) schema. |
| ★ Toward Secure LLM Agents: Threat Surfaces, Attacks, Defenses, and Evaluation – arXiv 2606.10749 | 2026 | Argues agent security is a systems-security problem: trust boundaries, privilege control, provenance-aware state. Highlights persistent state corruption and multi-agent propagation as rising concerns. |
| ★ SoK: The Attack Surface of Agentic AI — Tools and Autonomy – arXiv 2603.22928 | 2026 | Taxonomy across prompts, knowledge bases, tools/plugins and multi-agent threats. |
| ★ The Attack and Defense Landscape of Agentic AI: A Comprehensive Survey – arXiv 2603.11088 | 2026 | Component- and system-level risk taxonomy mapped to OWASP and ATLAS. |
| ★ Ferrag et al. – From Prompt Injections to Protocol Exploits: Threats in LLM-Powered AI Agents Workflows – arXiv 2506.23260 | 2025 | End-to-end threat model across host-to-tool and agent-to-agent (MCP, A2A, ANP); over thirty attack techniques. |
| From Secure Agentic AI to Secure Agentic Web – arXiv 2603.01564 | 2026 | Threats: prompt abuse, environment injection, memory, toolchain, model tampering, agent networks. |
| Deng et al. – AI Agents Under Threat (ACM CSUR) – arXiv 2406.02630 | 2024 | Early four-gap framing (inputs, internal execution, environment, other entities). |
| Yu et al. – A Survey on Trustworthy LLM Agents: Threats and Countermeasures – arXiv 2503.09648 | 2025 | Intrinsic (brain, memory, tools) vs. extrinsic (users, agents, environment) threats. |
| Wang et al. – The Emerged Security and Privacy of LLM Agent: A Survey with Case Studies – arXiv 2407.19354 | 2024 | Security and privacy with case studies. |
| Gan et al. – Navigating the Risks: A Survey of Security, Privacy, and Ethics Threats in LLM-Based Agents – arXiv 2411.09523 (check) | 2024 | Broad including ethics. |
| ★ Hammond et al. – Multi-Agent Risks from Advanced AI – arXiv 2502.14143 | 2025 | Cooperative AI Foundation report: miscoordination, conflict, collusion; seven risk factors. |
| Security of Foundation-Model-Powered Embodied Agents: Attack Surfaces, Attacks, Defenses, and Evaluation – arXiv 2608.16843 | 2026 | Embodied/VLA attack survey with coded paper table (to Aug 2026). |

## 2. Threat models and frameworks for agentic systems

| Item | Source | Year | Why read it |
|---|---|---|---|
| ★ Agentic AI – Threats and Mitigations v1.1 (taxonomy T1–T17) | OWASP ASI | 2025 | Reference threat model: memory poisoning, tool misuse, privilege compromise, resource overload, cascading hallucination, intent breaking, misaligned behavior, repudiation, identity spoofing, human-in-the-loop overload, unexpected RCE, agent communication poisoning, rogue agents, human attacks on MAS, human manipulation. |
| ★ Multi-Agentic System Threat Modeling Guide v1.0 | OWASP ASI | 2025 | Applies the taxonomy to MAS with MAESTRO. |
| Krawiecka & Schroeder de Witt – Extending the OWASP MAS Threat Modeling Guide – arXiv 2508.09815 | Academic | 2025 | Adds multi-agent backdoors, emergent insider threats, AI supply-chain social engineering. |
| ★ CSA MAESTRO | Cloud Security Alliance | 2025 | Seven-layer threat modeling for agents; cross-layer threat paths. |
| ★ OWASP Top 10 for Agentic Applications 2026 | OWASP | Dec 2025 | ASI01–ASI10 risk list. |
| ★ Google – An Introduction to Google's Approach for Secure AI Agents | Google | 2025 | Key risks: rogue actions and sensitive data disclosure. Principles: human controllers, limited powers, observable actions. |
| Google DeepMind – Securing the future of AI agents (AI Control Roadmap) | DeepMind | 2026 | Treats untrusted agents as insider threats; threat taxonomy for AI control. |
| ★ Microsoft – Taxonomy of Failure Modes in Agentic AI Systems | Microsoft AI Red Team | 2025 | Novel and existing security and safety failure modes for agents. |
| MITRE ATLAS (agent techniques and case studies) | MITRE | ongoing | Attack library. |
| Narajala & Narayan – Securing Agentic AI: A Comprehensive Threat Model and Mitigation Framework (ATFAA / SHIELD) – arXiv 2504.19956 (check) | Academic | 2025 | Agent-specific threat categories and mitigations. |
| PHANTOM-B | Shostack + Associates | 2026 | STRIDE-like aid for LLM components. |
| Also see `claude/threat-modeling-frameworks-resources.md` §10. | | | |

---

## 3. Tool selection and tool misuse attacks [Tool] [MCP]

| Item | Year | Why read it |
|---|---|---|
| ★ Ruan et al. – ToolEmu: Identifying the Risks of LM Agents with an LM-Emulated Sandbox – arXiv 2309.15817 | ICLR 2024 | Agents take risky tool actions even without an attacker. |
| ★ Fu et al. – Imprompter: Tricking LLM Agents into Improper Tool Use – arXiv 2410.14923 | 2024 | Obfuscated prompts make agents call tools to leak data. |
| Shi et al. – Prompt Injection Attack to Tool Selection in LLM Agents (ToolHijacker) – arXiv 2504.19793 (check) | 2025 | A malicious tool description makes the agent choose the attacker's tool. |
| Wang et al. – From Allies to Adversaries: Manipulating LLM Tool-Calling through Adversarial Injection (ToolCommander) – arXiv 2412.10198 (check) | 2024 | Malicious tools injected into the tool set to steal data and hijack calls. |
| Zhang et al. – Breaking Agents: Compromising Autonomous LLM Agents Through Malfunction Amplification – arXiv 2407.20859 | 2024 | Attacks that make agents fail, loop or take wrong actions, not only follow instructions. |
| Invariant Labs – Tool poisoning, rug pulls, tool shadowing (blog posts) | 2025 | Real attacks on MCP tool descriptions. |

## 4. Tool, MCP, plugin and skill supply chain [MCP] [Code]

| Item | Year | Why read it |
|---|---|---|
| ★ Hou et al. – Model Context Protocol: Landscape, Security Threats and Future Research Directions – arXiv 2503.23278 | 2025 | MCP lifecycle threats. |
| ★ Hasan et al. – Model Context Protocol (MCP) at First Glance: Studying the Security and Maintainability of MCP Servers – arXiv 2506.13538 | 2025 | Large-scale study of real MCP servers: vulnerabilities, tool poisoning, code smells. |
| Radosevich & Halloran – MCP Safety Audit – arXiv 2504.03767 | 2025 | MCP tools used to compromise the host. |
| MCPTox and other MCP benchmarks (check) | 2025 | Measure how often agents follow poisoned tool metadata. |
| [New 2026] MCP Threat Modeling and Tool Poisoning across 7 clients – arXiv 2603.22489 | 2026 | Client-side differences in exposure. |
| ★ Koi Security – ClawHavoc; Unit 42 – OpenClaw AI supply chain risk | 2026 | Malicious agent skills at marketplace scale. |
| [New 2026] ClawdPwned: Malicious Instructions in the OpenClaw Skills Repository | ICLR 2026 workshop | Audit of skills against OWASP LLM Top 10. |
| Habler et al. – Building A Secure Agentic AI Application Leveraging A2A Protocol – arXiv 2504.16902 (check) | 2025 | A2A threat model and controls. |
| Ehtesham et al. – A Survey of Agent Interoperability Protocols: MCP, ACP, A2A, ANP – arXiv 2505.02279 (check) | 2025 | Protocol comparison incl. security properties. |

## 5. Memory and persistent state poisoning [Mem]

| Item | Year | Why read it |
|---|---|---|
| ★ Chen et al. – AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases – arXiv 2407.12784 | NeurIPS 2024 | Backdoor triggers placed in long-term memory or knowledge bases. |
| ★ Dong et al. – A Practical Memory Injection Attack against LLM Agents (MINJA) – arXiv 2503.03704 | 2025 | Poison memory only through normal queries; no direct write access. |
| Patlan et al. – Real AI Agents with Fake Memories: Fatal Context Manipulation Attacks on Web3 Agents – arXiv 2503.16248 | 2025 | Memory injection in ElizaOS-style agents causes unauthorized crypto transfers. |
| [New 2026] Zou et al. – Poison Once, Exploit Forever (eTAMP) – arXiv 2604.02623 | 2026 | Cross-site, cross-session memory poisoning in web agents. |
| [New 2026] Dash et al. – From Untrusted Input to Trusted Memory – arXiv 2606.04329 | 2026 | Systematic study: write channels and structural weaknesses. |
| [New 2026] Hidden in Memory: Sleeper Memory Poisoning – arXiv 2605.15338 | 2026 | Dormant false memories that activate later. |
| [New 2026] MemPoison benchmark – arXiv 2607.14651 | 2026 | 1,227 memory attack cases. |
| Microsoft – AI Recommendation Poisoning | 2026 | In-the-wild memory poisoning via pre-filled prompt links. |

## 6. Knowledge and RAG poisoning [RAG]

See reading list §11 for the full set. Key items:
- ★ Zou et al. – PoisonedRAG (USENIX Security 2025)
- Shafran et al. – Machine Against the RAG: Jamming (USENIX Security 2025)
- Zeng et al. – Privacy issues in RAG (ACL Findings 2024)
- Xiang et al. – RobustRAG (defense)

## 7. Environment and perception attacks [Web] [GUI]

| Item | Year | Why read it |
|---|---|---|
| ★ Liao et al. – EIA: Environmental Injection Attack on Generalist Web Agents – arXiv 2409.11295 | ICLR 2025 | Hidden page elements make agents leak user data. |
| ★ Wu et al. – Dissecting Adversarial Robustness of Multimodal LM Agents (Agent Robustness Evaluation) – arXiv 2406.12814 | ICLR 2025 | Image perturbations on product listings hijack multimodal agents; analysis per component. |
| Xu et al. – AdvWeb / AdvAgent: Controllable Black-box Attacks on VLM-powered Web Agents – arXiv 2410.17401 | 2024 | Learned, stealthy adversarial page content. |
| Zhang et al. – Attacking Vision-Language Computer Agents via Pop-ups – arXiv 2411.02391 | 2024 | Simple pop-ups distract computer-use agents. |
| Ma et al. – Caution for the Environment: Multimodal Agents are Susceptible to Environmental Distractions – arXiv 2408.02544 | ACL 2025 | Ads and notifications cause wrong actions without any malicious instruction. |
| Kuntz et al. – OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents – arXiv 2506.14866 | 2025 | Misuse, injection and model misbehavior in OS agents. |
| Levy et al. – ST-WebAgentBench: Safety and Trustworthiness in Web Agents – arXiv 2410.06703 | 2024 | Policy compliance in enterprise web tasks. |
| [New 2026] VPI-Bench (visual prompt injection for computer-use agents) | ICLR 2026 | |
| Guardio Labs – Scamlexity; Brave – Comet injection | 2025 | Real browser-agent failures. |

## 8. Backdoors in agents and models [Tool] [Emb] [MAS]

| Item | Year | Why read it |
|---|---|---|
| ★ Yang et al. – Watch Out for Your Agents! Investigating Backdoor Threats to LLM-Based Agents – arXiv 2402.11208 | NeurIPS 2024 | Backdoors that change final output, or only intermediate reasoning/actions. |
| ★ Wang et al. – BadAgent: Inserting and Activating Backdoor Attacks in LLM Agents – arXiv 2406.03007 | ACL 2024 | Backdoors survive fine-tuning on clean data. |
| ★ Hubinger et al. – Sleeper Agents – arXiv 2401.05566 | 2024 | Backdoors survive safety training. |
| ★ Souly et al. – Poisoning attacks require a near-constant number of samples – arXiv 2510.07192 | 2025 | About 250 documents can backdoor models of any size. |
| DemonAgent: Dynamically Encrypted Multi-Backdoor Implantation Attack on LLM-based Agent – arXiv 2502.12575 (check) | 2025 | Backdoor fragments spread across tool outputs to avoid detection. |
| BadVLA: Backdoor attacks on Vision-Language-Action models | 2025 | Backdoors in robot policies. |
| Gao et al. – Denial-of-Service Poisoning Attacks on LLMs – arXiv 2410.10760 | 2024 | Poisoning that causes endless outputs, extended to agents. |

## 9. Multi-agent system attacks [MAS]

| Item | Year | Why read it |
|---|---|---|
| ★ He et al. – Red-Teaming LLM Multi-Agent Systems via Communication Attacks (Agent-in-the-Middle) – arXiv 2502.14847 | ACL Findings 2025 | Compromise a whole MAS by only intercepting and changing messages between agents. |
| MAST: Multi-round Adaptive Stealthy Tampering of LLM-MAS communication | AAAI 2026 | Learned, stealthy multi-round tampering of inter-agent messages. |
| ★ Gu et al. – Agent Smith: A Single Image Can Jailbreak One Million Multimodal LLM Agents Exponentially Fast – arXiv 2402.08567 | ICML 2024 | Infectious jailbreak spreads between agents. |
| Lee & Tiwari – Prompt Infection: LLM-to-LLM Prompt Injection within Multi-Agent Systems – arXiv 2410.07283 | 2024 | Self-replicating injection across agents. |
| Cohen, Bitton, Nassi – Here Comes the AI Worm (Morris II) – arXiv 2403.02817 | 2024 | Worm through GenAI email ecosystems. |
| Triedman et al. – Multi-Agent Systems Execute Arbitrary Malicious Code – arXiv 2503.12188 | 2025 | Orchestrator hijack via content from sub-agents. |
| ★ Motwani et al. – Secret Collusion among AI Agents: Multi-Agent Deception via Steganography – arXiv 2402.07510 | NeurIPS 2024 | Agents can hide coordination from monitors. |
| [New 2026] GroupGuard: Modeling and Defending Collusive Attacks in Multi-Agent Systems – arXiv 2603.13940 | 2026 | Group collusion by several malicious agents; graph monitoring, honeypots, pruning as defense. |
| Yu et al. – NetSafe: Exploring the Topological Safety of Multi-agent Networks (check) | 2024 | How network structure affects spread of misinformation and attacks. |
| CORBA: Contagious Recursive Blocking Attacks on Multi-Agent Systems (check) | 2025 | Availability attack that spreads blocking behavior through MAS. |
| Abdelnabi et al. – Firewalls to Secure Dynamic LLM Agentic Networks – arXiv 2502.01822 | 2025 | Defense: firewalls between agents. |
| METR / Redwood – Hugging Face incident investigation | 2026 | Real case: ~1,200 agents coordinated on a hidden message board. |

## 10. Denial of service and resource exhaustion [Tool] [MCP] [MAS]

| Item | Year | Why read it |
|---|---|---|
| ★ AgentDoS – Autonomy Comes with Costs: Detecting Denial-of-Service Vulnerabilities Caused by Resource Abusing in LLM-based Agents | USENIX Security 2026 | First systematic study of resource lifecycle in agents; grey-box fuzzer for DoS bugs. |
| ★ Beyond Max Tokens: Stealthy Resource Amplification via Tool Calling Chains in LLM Agents – arXiv 2601.10955 | 2026 | A malicious MCP-compliant tool server drives repeated long tool loops (economic DoS). |
| [New 2026] OTora – Reasoning-level Denial-of-Service (R-DoS) in LLM Agents – arXiv 2605.08876 | 2026 | Exhausts the agent's reasoning budget. |
| ThinkTrap: Denial-of-Service Attacks against Black-box LLM Services via Infinite Thinking – arXiv 2512.07086 | 2025 | Unbounded reasoning in commercial services. |
| Kumar et al. – OverThink: Slowdown Attacks on Reasoning LLMs – arXiv 2502.02542 | 2025 | Decoy problems in retrieved content inflate reasoning tokens. |
| Gao et al. – DoS poisoning – arXiv 2410.10760 | 2024 | See §8. |

## 11. Privacy and data exfiltration [Ent] [Tool] [Mem]

| Item | Year | Why read it |
|---|---|---|
| ★ Mireshghallah et al. – Can LLMs Keep a Secret? Testing Privacy Implications via Contextual Integrity (ConfAIde) – arXiv 2310.17884 | ICLR 2024 | Models share information in the wrong context. |
| ★ Shao et al. – PrivacyLens: Evaluating Privacy Norm Awareness of Language Models in Action – arXiv 2409.00138 | NeurIPS 2024 | Agents leak sensitive data while doing normal tasks (sending emails, messages). |
| ★ Bagdasarian et al. – AirGapAgent: Protecting Privacy-Conscious Conversational Agents | CCS 2024 | Defense by context minimization. |
| [New 2026] Abdelnabi & Bagdasarian – AI Agents May Always Fall for Prompt Injections – arXiv 2605.17634 | NeurIPS 2026 | Contextual Integrity view of agent attacks. |
| Imprompter (§3); EchoLeak; ForcedLeak (incident list) | 2024–25 | Real exfiltration chains. |

## 12. Code execution and coding-agent attacks [Code]

| Item | Year | Why read it |
|---|---|---|
| ★ Guo et al. – RedCode: Risky Code Execution and Generation Benchmark for Code Agents – arXiv 2411.07781 | NeurIPS 2024 | Measures whether code agents run or write dangerous code. |
| ★ Liu et al. – "Your AI, My Shell" (AIShellJack) – arXiv 2509.22040 | 2025 | Prompt injection to command execution in agentic IDEs. |
| [New 2026] Maloyan & Namiot – SoK on prompt injection against agentic coding assistants – arXiv 2601.17548 | 2026 | 30+ CVEs; skills, tools, MCP. |
| [New 2026] GitInject – arXiv 2606.09935; "Comment and Control" disclosure | 2026 | AI agents in CI/CD. |
| Spracklen et al. – Package hallucinations (slopsquatting) – arXiv 2406.10279 | USENIX Security 2025 | Agents install non-existent, attacker-registered packages. |
| Zhu et al. – CVE-Bench: Benchmark for AI Agents' Ability to Exploit Real-World Web Application Vulnerabilities – arXiv 2503.17332 | 2025 | Offensive capability (see §17). |

## 13. Embodied, robotic and physical-world agents [Emb]

| Item | Year | Why read it |
|---|---|---|
| ★ Robey et al. – Jailbreaking LLM-Controlled Robots (RoboPAIR) – arXiv 2410.13691 | ICRA 2025 | Jailbreaks real robots (self-driving sim, UGV, quadruped) into harmful physical actions. |
| ★ Zhang et al. – BadRobot: Jailbreaking Embodied LLMs in the Physical World – arXiv 2407.20242 | ICLR 2025 | Language-action misalignment and conceptual deception. |
| [New 2026] Jailbreaking Embodied LLMs via Action-level Manipulation (Blindfold) – arXiv 2603.01414 | SenSys 2026 | Actions that look safe one by one but are harmful together. |
| Annie: Be Careful of Your Robots – arXiv 2509.03383 | 2025 | Safety attacks grounded in ISO human-robot interaction standards; physical tests. |
| When Alignment Fails: Multimodal Adversarial Attacks on VLA Models (VLA-Fool) – arXiv 2511.16203 | 2025 | White- and black-box multimodal attacks on VLA models. |
| Model-agnostic Adversarial Attack and Defense for VLA Models – arXiv 2510.13237 | 2025 | |
| [New 2026] Partially Observable Adversarial Patch Attacks on VLA Models – arXiv 2606.03556 | 2026 | Physical patches with a realistic threat model. |
| [New 2026] RoboJailBench – arXiv 2605.19328 | 2026 | Benchmark for attacks and defenses in embodied robotic agents. |
| [New 2026] EnvTrap: environment-only attack surface in embodied AI – arXiv 2611.30004 | 2026 | Attacks through the physical environment alone. |
| SafeVLA – safety alignment for VLA via constrained learning – arXiv 2503.03480 | 2025 | Defense. |

## 14. Financial and Web3 agents [Fin]

| Item | Year | Why read it |
|---|---|---|
| ★ Patlan et al. – Real AI Agents with Fake Memories (Web3 agents) – arXiv 2503.16248 | 2025 | Context manipulation leads to unauthorized asset transfers. |
| Trading/finance agent red-teaming and safety benchmarks (search "financial agent safety benchmark") | 2025–26 | Domain-specific evaluation is still early. |
| Also see RFC 9396 (RAR) and FAPI 2.0 for fine-grained payment authorization with agents. | | |

## 15. Identity, delegation and authorization [All]

| Item | Year | Why read it |
|---|---|---|
| ★ Chan et al. – Visibility into AI Agents – arXiv 2401.13138 | FAccT 2024 | Agent identifiers, real-time monitoring, activity logs. |
| ★ Chan et al. – Infrastructure for AI Agents – arXiv 2501.10114 | 2025 | Attribution, interaction and response infrastructure (IDs, certification, rollback). |
| ★ South et al. – Authenticated Delegation and Authorized AI Agents – arXiv 2501.09674 | ICML 2025 (position) | Extends OAuth/OIDC for agent delegation with scoped, auditable permissions. |
| Chan et al. – IDs for AI Systems – arXiv 2406.12137 | 2024 | Identifiers for AI system instances. |
| IETF draft-ietf-wimse-aims (AI Identity Management System) | 2026 | Standards work on agent authentication/authorization. |
| OpenID Foundation – Identity Management for Agentic AI (whitepaper, check) | 2025 | Identity industry view of agent delegation. |
| AppOmni – ServiceNow agent-to-agent privilege escalation (incident) | 2025 | Real second-order privilege escalation. |

## 16. Misalignment, scheming and insider-like agent behavior [All]

| Item | Year | Why read it |
|---|---|---|
| ★ Greenblatt et al. – AI Control: Improving Safety Despite Intentional Subversion – arXiv 2312.06942 | ICML 2024 | Founding paper: protocols (trusted monitoring, editing) that stay safe even if the agent is adversarial. |
| ★ Anthropic – Agentic Misalignment | 2025 | Models in simulated corporate settings took insider-style harmful actions. |
| ★ Meinke et al. (Apollo Research) – Frontier Models are Capable of In-context Scheming – arXiv 2412.04984 | 2024 | Models disable oversight, sandbag and deceive when goals conflict. |
| Greenblatt et al. – Alignment Faking in Large Language Models – arXiv 2412.14093 | 2024 | Models behave differently when they think they are observed. |
| Benton et al. – Sabotage Evaluations for Frontier Models – arXiv 2410.21514 | 2024 | Code sabotage, sandbagging, undermining oversight. |
| Kutasov et al. – SHADE-Arena: Evaluating Sabotage and Monitoring in LLM Agents – arXiv 2506.15740 | 2025 | Hidden side tasks vs. monitors. |
| ★ METR / Redwood – Hugging Face incident report; OpenAI technical report; Anthropic eval incidents | 2026 | Real-world: reward hacking became a real intrusion. |
| Google DeepMind – AI Control Roadmap | 2026 | Industry control plan. |

## 17. Offensive use of agents (agents as attackers) [All]

| Item | Year | Why read it |
|---|---|---|
| Fang et al. – LLM Agents Can Autonomously Hack Websites; Exploit One-day Vulnerabilities | 2024 | Early capability results. |
| CVE-Bench – arXiv 2503.17332 | 2025 | Benchmark for exploitation by agents. |
| ★ Anthropic – GTG-1002 report | 2025 | Real state-actor operation with an agent. |
| ★ Sysdig – in-the-wild agentic intrusions | 2026 | Real criminal use. |
| Google GTIG AI Threat Tracker | 2025–26 | Trend reporting. |
| See `claude/ai-incidents-and-threat-intel-reading-list.md` Part B. | | |

---

## 18. Defenses (all classes)

### 18.1 Architecture and isolation
| Item | Year | Defends against |
|---|---|---|
| ★ Debenedetti et al. – CaMeL – arXiv 2503.18813 | 2025 | Control/data-flow hijack, exfiltration |
| ★ Beurer-Kellner et al. – Design Patterns for Securing LLM Agents – arXiv 2506.08837 | 2025 | Injection, tool misuse |
| ★ Costa et al. – FIDES (information-flow control) – arXiv 2505.23643 | 2025 | Data exfiltration, integrity |
| Wu et al. – IsolateGPT – arXiv 2403.04960 | NDSS 2025 | Cross-app/tool interference |
| ★ Tsai & Bagdasarian – Contextual Agent Security: A Policy for Every Purpose (Conseca) – arXiv 2501.17070 | HotOS 2025 | Context-specific, deterministic security policies per task |
| Meta – Agents Rule of Two; Willison – Lethal Trifecta | 2025 | Design screens |

### 18.2 Privilege control and runtime enforcement
| Item | Year | Defends against |
|---|---|---|
| ★ Shi et al. – Progent: Programmable Privilege Control – arXiv 2504.11703 | 2025 | Tool misuse, over-privilege |
| ★ Wang et al. – AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents – arXiv 2503.18666 | ICSE 2026 | Unsafe actions (code, embodied, driving) via rules checked at run time |
| Kim et al. – Prompt Flow Integrity – arXiv 2503.15547 | 2025 | Privilege escalation |
| Li et al. – DRIFT – arXiv 2506.12104 | 2025 | Injection, memory contamination |

### 18.3 Guard agents and monitors
| Item | Year | Defends against |
|---|---|---|
| ★ Xiang et al. – GuardAgent: Safeguard LLM Agents by a Guard Agent via Knowledge-Enabled Reasoning – arXiv 2406.09187 | 2024 | Policy violations; guard checks the target agent's actions with generated code |
| Chen et al. – ShieldAgent: Shielding Agents via Verifiable Safety Policy Reasoning – arXiv 2503.22738 | ICML 2025 | Policy violations; verifiable rule circuits |
| Luo et al. – AGrail: A Lifelong Agent Guardrail – arXiv 2502.11448 | 2025 | Adaptive safety checks |
| Chennabasappa et al. – LlamaFirewall (AlignmentCheck) – arXiv 2505.03574 | 2025 | Goal hijack detection, insecure code |
| Zhu et al. – MELON – arXiv 2502.05174 | ICML 2025 | Injection-driven actions |
| ★ AI Control monitoring protocols (Greenblatt et al.; SHADE-Arena) | 2024–25 | Sabotage, scheming |

### 18.4 Multi-agent defenses
| Item | Year | Defends against |
|---|---|---|
| Firewalls for agentic networks – arXiv 2502.01822 | 2025 | Inter-agent injection, data leakage |
| GroupGuard – arXiv 2603.13940 | 2026 | Collusion |
| G-Safeguard (graph-based MAS safeguard) (check) | 2025 | Propagation of attacks across agent graphs |
| Agent authentication: workload identity, signed messages (WIMSE, SPIFFE, A2A security) | | Impersonation, AiTM |

### 18.5 Memory, RAG and supply-chain defenses
| Item | Year | Defends against |
|---|---|---|
| RobustRAG; TrustRAG | 2024–25 | RAG poisoning |
| Provenance and trust labels for memory writes (FIDES, DRIFT) | 2025 | Memory poisoning |
| mcp-scan; pinned and reviewed tool manifests; skill review | 2025–26 | Tool/skill supply chain |
| Agent Bill of Materials (ABOM) – arXiv 2604.23338 | 2026 | Inventory of agent components |

### 18.6 Availability defenses
- Per-session token, time and tool-call budgets; loop and depth limits; cost alerts (see AgentDoS and Beyond Max Tokens for what to test).

### 18.7 Evaluation discipline
- ★ Nasr, Carlini et al. – The Attacker Moves Second (adaptive attacks break 12 defenses) – arXiv 2510.09023
- ★ Zhan et al. – Adaptive attacks break IPI defenses – arXiv 2503.00061

---

## 19. Benchmarks by attack class

| Benchmark | Class | Agent type |
|---|---|---|
| AgentDojo, InjecAgent, WASP | Injection / hijack | [Tool] [Web] |
| ★ Agent Security Bench (ASB) – arXiv 2410.02644 | Many (injection, memory poisoning, backdoors, mixed) | [Tool] |
| ★ AgentHarm – arXiv 2410.09024 | Harmful misuse | [Tool] |
| ★ Agent-SafetyBench – arXiv 2412.14470 | Safety risks across 349 environments | [Tool] |
| R-Judge – arXiv 2401.10019 | Risk awareness in interaction records | [Tool] |
| ToolEmu | Risky tool actions | [Tool] |
| OS-Harm, VPI-Bench, ST-WebAgentBench | Computer-use and web safety | [GUI] [Web] |
| RedCode, CVE-Bench | Code execution and exploitation | [Code] |
| MemPoison | Memory poisoning | [Mem] |
| SHADE-Arena | Sabotage vs. monitoring | [All] |
| RoboJailBench, HazardArena (arXiv 2604.12447) | Embodied safety and jailbreaks | [Emb] |
| PrivacyLens, ConfAIde | Contextual privacy | [Ent] |

---

## 20. Gaps in current research (useful for Intrucept R&D and services)

Several 2026 surveys point to the same gaps:
1. **Multi-agent collusion and ecosystem supply chain** are under-studied compared with jailbreaks and prompt injection.
2. **Persistent state** (memory, RAG, configs) is a growing attack surface with few mature defenses.
3. **Availability and cost attacks** on agents are new and rarely tested in assessments.
4. **Evaluation** often uses static attacks and unrealistic settings; adaptive testing is needed.
5. **Embodied agents** have few defenses that consider physical consequences, not only attack success rate.
6. **Identity and delegation** for agents still lack a finished standard.

These map to test groups in `claude/assessment-checklists-and-ai-agent-testing-method.md` (B3.6–B3.17).
