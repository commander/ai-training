# Must-Read List: Security of LLMs, AI Agents, RAG and Agent Harnesses

Scope: December 2023 to December 2026. Some 2023 papers are included because all later work builds on them. They are marked **[Foundation]**.

Last update: 08 Dec 2026.

## How to use this list

- **★** = core reading. Read these first.
- **[New 2026]** = recent work. The community has not fully tested these results yet. Read them to stay current.
- Each entry gives: title, authors or organization, year, venue, link, and one line on why to read it.
- Sections go from general (frameworks) to specific (RAG, MCP, coding agents, incidents).

## Start here: 12 items for the first week

1. ★ Greshake et al. – Indirect Prompt Injection (2023)
2. ★ Willison – The Lethal Trifecta (2025)
3. ★ NCSC – Prompt injection is not SQL injection (2025)
4. ★ OWASP Top 10 for Agentic Applications 2026 (2025)
5. ★ AgentDojo (2024)
6. ★ Debenedetti et al. – CaMeL (2025)
7. ★ Beurer-Kellner et al. – Design Patterns for Securing LLM Agents (2025)
8. ★ Nasr, Carlini et al. – The Attacker Moves Second (2025)
9. ★ Zou et al. – PoisonedRAG (2024)
10. ★ Invariant Labs – MCP Tool Poisoning (2025)
11. ★ Abdelnabi & Bagdasarian – AI Agents May Always Fall for Prompt Injections (2026)
12. ★ OpenAI – Hugging Face Incident Technical Report (2026)

---

## 1. Frameworks, standards and government guidance

| Item | Org / Year | Why read it |
|---|---|---|
| ★ OWASP Top 10 for LLM Applications (2025 and 2026 editions) – https://genai.owasp.org | OWASP | Common risk names. Prompt injection is LLM01. |
| ★ OWASP Top 10 for Agentic Applications 2026 – https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/ | OWASP, Dec 2025 | First community risk list for agents. Use it for threat models. |
| OWASP Agentic AI – Threats and Mitigations v1.1 | OWASP, 2025 | Detailed taxonomy behind the Agentic Top 10. |
| OWASP MCP Top 10 | OWASP, 2025–26 | Names MCP risks such as tool poisoning (MCP03) and rug pulls. |
| OWASP GenAI and Agentic Exploit Round-ups (quarterly) – e.g. https://genai.owasp.org/2026/10/08/genai-and-agentic-ai-exploit-roundup-q3-2026/ | OWASP, 2026 | Incidents and CVEs mapped to the Top 10 lists. |
| OWASP GenAI Red Teaming Guide / Manual v1.0 | OWASP, 2025–26 | Method for AI red-team work. |
| ★ NIST AI 100-2 E2025 – Adversarial Machine Learning taxonomy – https://csrc.nist.gov/pubs/ai/100/2/e2025/final | NIST, Mar 2025 | Official terms for attacks on predictive and generative AI. |
| NIST CAISI – Insights into AI Agent Security from a Large-Scale Red-Teaming Competition – https://www.nist.gov/blogs/caisi-research-blog/insights-ai-agent-security-large-scale-red-teaming-competition | NIST CAISI, 2026 | Government view on agent hijacking data. |
| ★ NCSC – Prompt injection is not SQL injection (it may be worse) – https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection | UK NCSC, Dec 2025 | Explains why there is no "parameterized query" fix. Treat the LLM as a "confusable deputy". |
| MITRE ATLAS – https://atlas.mitre.org | MITRE | ATT&CK-style matrix for AI. Has agent techniques. |
| Google Secure AI Framework (SAIF) and CoSAI work streams | Google / CoSAI | Control frameworks for AI systems and agents. |
| CSA MAESTRO – agentic AI threat modeling | Cloud Security Alliance, 2025 | Layered threat model for agent systems. |
| ETSI TS 104 223 – Baseline cyber security requirements for AI | ETSI, 2025 | Formal baseline requirements. NCSC guidance maps to it. |

## 2. Surveys and Systematization of Knowledge (SoK)

| Item | Year | Why read it |
|---|---|---|
| Deng et al. – AI Agents Under Threat: A Survey of Key Security Challenges – arXiv 2406.02630 | 2024 (ACM CSUR) | Good first map of agent threats. |
| He et al. – Security of AI Agents – arXiv 2406.08689 | 2024 | Short, system-focused view. |
| [New 2026] The Attack and Defense Landscape of Agentic AI: A Comprehensive Survey – arXiv 2603.11088 | 2026 | SoK on design space, attacks and defenses for agents. |
| [New 2026] Wang et al. – The Landscape of Prompt Injection Threats in LLM Agents – arXiv 2602.10453 | 2026 | Current taxonomy of prompt injection in agents. |
| [New 2026] Maloyan & Namiot – Prompt Injection Attacks on Agentic Coding Assistants (SoK) – arXiv 2601.17548 | 2026 | Coding agents, skills, tools and MCP. Lists over 30 CVEs. |
| [New 2026] Xiang, Greshake, Suh et al. – Architecting Secure AI Agents: System-Level Defenses Against Indirect Prompt Injection – arXiv 2603.30016 | 2026 | Position paper. Strong case for system-level controls. |

## 3. Prompt injection – attacks

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ [Foundation] Greshake et al. – Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection – arXiv 2302.12173 | 2023, AISec | Defined indirect prompt injection. Required reading. |
| ★ Liu et al. – Formalizing and Benchmarking Prompt Injection Attacks and Defenses – arXiv 2310.12815 | USENIX Security 2024 | Formal model and benchmark. |
| Liu et al. – Automatic and Universal Prompt Injection Attacks – arXiv 2403.04957 | 2024 | Optimization-based injection. |
| Fu et al. – Imprompter: Tricking LLM Agents into Improper Tool Use – arXiv 2410.14923 | 2024 | Obfuscated prompts that leak personal data through tools. |
| Bagdasaryan et al. – Abusing Images and Sounds for Indirect Instruction Injection in Multi-Modal LLMs – arXiv 2307.10490 | 2023 | Multimodal injection. |
| ★ Abdelnabi et al. – LLMail-Inject: Dataset from a Realistic Adaptive Prompt Injection Challenge – arXiv 2506.09956 | 2025 | Large real attack dataset (Microsoft challenge). |
| ★ Zou et al. (Gray Swan) – Security Challenges in AI Agent Deployment: Insights from a Large Scale Public Competition – arXiv 2507.20526 | 2025 | 1.8M attacks on 22 agents. Almost all agents failed. |
| ★ [New 2026] Dziemian et al. (Gray Swan, with NIST CAISI and UK AISI) – How Vulnerable Are AI Agents to Indirect Prompt Injections? – arXiv 2603.15714 | 2026 | 272k attacks on 13 frontier models. Measures "concealed" attacks. |
| ★ [New 2026] Abdelnabi & Bagdasarian – AI Agents May Always Fall for Prompt Injections – arXiv 2605.17634 | NeurIPS 2026 | Argues data/instruction separation is not enough. Uses Contextual Integrity. |
| [New 2026] Hofer, Debenedetti, Tramèr – Assessing Automated Prompt Injection Attacks in Agentic Environments – arXiv 2606.10525 | 2026 | Automated attackers vs. agents. |
| [New 2026] Scaling Adaptive Prompt Injection Attacks with Agent Swarms – arXiv 2611.11861 | 2026 | Attacks generated by many cooperating agents. |
| [New 2026] Beyond Instruction Override: Task-Tampering Attacks benchmark (Amazon Science) – arXiv 2611.07640 | 2026 | Attacks that change a task subtly, not replace it. |

## 4. Prompt injection – defenses

### 4.1 Model-level (training and prompting)

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Wallace et al. – The Instruction Hierarchy – arXiv 2404.13208 | OpenAI, 2024 | Train models to rank system > user > tool text. |
| Hines et al. – Spotlighting – arXiv 2403.14720 | Microsoft, 2024 | Mark untrusted data (delimiters, encoding). Cheap baseline. |
| ★ Chen et al. – StruQ: Structured Queries – arXiv 2402.06363 | USENIX Security 2025 | Separate channels for instructions and data. |
| ★ Chen et al. – SecAlign – arXiv 2410.05451 | CCS 2025 | Preference optimization against injection. |
| Chen et al. – Meta SecAlign – arXiv 2507.02735 | Meta, 2025 | Open secure model. Later broken by adaptive attacks (see §5). |
| Abdelnabi et al. – TaskTracker: Catching LLM Task Drift with Activation Deltas – arXiv 2406.00799 | SaTML 2025 | Detect injection from model internals. |
| Li & Liu – InjecGuard: Over-defense in guardrail models – arXiv 2410.22770 | 2024 | Shows guardrails block too much benign text. |
| ★ Sharma et al. – Constitutional Classifiers – arXiv 2501.18837 | Anthropic, 2025 | Input/output classifiers tested by large red teams. |
| Inan et al. – Llama Guard – arXiv 2312.06674 | Meta, 2023 | Open safety classifier. Baseline for guardrails. |
| Chennabasappa et al. – LlamaFirewall – arXiv 2505.03574 | Meta, 2025 | Open guardrail stack for agents (PromptGuard 2, AlignmentCheck, CodeShield). |
| [New 2026] Li et al. – Defenses against prompt attacks learn surface heuristics – arXiv 2601.07185 | 2026 | Shows detectors learn shortcuts. |

### 4.2 System-level (architecture)

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Willison – The Dual LLM pattern (2023) and The Lethal Trifecta (Jun 2025) – https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ | Blog | Private data + untrusted content + exfiltration channel = breach. Clear mental model. |
| ★ Debenedetti et al. – Defeating Prompt Injections by Design (CaMeL) – arXiv 2503.18813 | Google DeepMind, 2025 | Control flow and data flow separation with capabilities. |
| ★ Beurer-Kellner et al. – Design Patterns for Securing LLM Agents against Prompt Injections – arXiv 2506.08837 | 2025 | Six practical patterns (plan-then-execute, map-reduce, etc.). |
| ★ Meta – Agents Rule of Two – https://ai.meta.com/blog/practical-ai-agent-security/ | Meta, Oct 2025 | An agent must not have more than two of: untrusted input, sensitive access, external action. |
| Costa et al. – Securing AI Agents with Information-Flow Control (FIDES) – arXiv 2505.23643 | Microsoft, 2025 | Taint tracking and labels for agents. |
| Shi et al. – Progent: Programmable Privilege Control for LLM Agents – arXiv 2504.11703 | 2025 | Least-privilege policies on tool calls. |
| Zhu et al. – MELON: Provable Defense against IPI in AI Agents – arXiv 2502.05174 | ICML 2025 | Masked re-execution to detect hijacks. |
| Wu et al. – IsolateGPT – arXiv 2403.04960 | NDSS 2025 | Execution isolation for LLM apps. |
| Kim et al. – Prompt Flow Integrity – arXiv 2503.15547 | 2025 | Stop privilege escalation in agents. |
| Li et al. – DRIFT: Dynamic Rule-Based Defense with Injection Isolation – arXiv 2506.12104 | 2025 | Dynamic policies plus memory isolation. |
| Abdelnabi et al. – Firewalls to Secure Dynamic LLM Agentic Networks – arXiv 2502.01822 | 2025 | Firewalls for agent-to-agent traffic. |
| Bagdasarian et al. – AirGapAgent | CCS 2024 | Privacy for conversational agents via context minimization. |
| ★ Google – Lessons from Defending Gemini Against Indirect Prompt Injections – arXiv 2505.14534 | Google DeepMind, 2025 | Production lessons from a large vendor. |
| Anthropic – Mitigating the risk of prompt injections in browser use | Anthropic, Nov 2025 | Vendor report on browser-agent defenses. |
| OpenAI – Continuously hardening ChatGPT Atlas against prompt injection | OpenAI, Dec 2025 | Vendor report on automated red teaming for a browser agent. |

## 5. How to evaluate defenses (read before you trust any defense)

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Nasr, Carlini, Tramèr et al. – The Attacker Moves Second – arXiv 2510.09023 | USENIX Security 2026 | 12 published defenses broken by adaptive attacks. The key paper on evaluation. |
| ★ Zhan et al. – Adaptive Attacks Break Defenses Against Indirect Prompt Injection Attacks on LLM Agents – arXiv 2503.00061 | NAACL Findings 2025 | Same lesson, agent focus. |
| Pandya et al. – May I Have Your Attention? Breaking Fine-Tuning Based Prompt Injection Defenses – arXiv 2507.07417 | 2025 | Architecture-aware attacks on trained defenses. |
| [New 2026] Narisetty et al. – Adaptive Evaluation of Out-of-Band Defenses Against Prompt Injection – arXiv 2606.26479 | 2026 | Tests system-level defenses (e.g. Progent) with adaptive attacks. |
| [New 2026] AutoDojo: A Generative Benchmark for Prompt Injection Defenses – arXiv 2606.15057 | 2026 | Generates new test cases, not a fixed set. |

## 6. Jailbreaks and alignment attacks

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ [Foundation] Zou et al. – Universal and Transferable Adversarial Attacks on Aligned LMs (GCG) – arXiv 2307.15043 | 2023 | Gradient-based suffix attacks. |
| ★ [Foundation] Wei et al. – Jailbroken: How Does LLM Safety Training Fail? – arXiv 2307.02483 | NeurIPS 2023 | Two root causes: competing goals and mismatched generalization. |
| Chao et al. – PAIR – arXiv 2310.08419 | 2023 | Black-box jailbreak with an attacker LLM. |
| Mehrotra et al. – Tree of Attacks (TAP) – arXiv 2312.02119 | NeurIPS 2024 | Better automated black-box jailbreaks. |
| ★ Anil et al. – Many-shot Jailbreaking | Anthropic, NeurIPS 2024 | Long context makes a new attack surface. |
| Russinovich et al. – Crescendo multi-turn jailbreak – arXiv 2404.01833 | Microsoft, 2024 | Multi-turn attacks. |
| ★ Andriushchenko et al. – Jailbreaking Leading Safety-Aligned LLMs with Simple Adaptive Attacks – arXiv 2404.02151 | ICLR 2025 | 100% success on many models with simple methods. |
| Mazeika et al. – HarmBench – arXiv 2402.04249 | ICML 2024 | Standard red-team benchmark. |
| Chao et al. – JailbreakBench – arXiv 2404.01318 | NeurIPS 2024 | Open, reproducible jailbreak benchmark. |
| Qi et al. – Fine-tuning Aligned LMs Compromises Safety – arXiv 2310.03693 | ICLR 2024 | A few fine-tuning examples remove safety. |
| Betley et al. – Emergent Misalignment – arXiv 2502.17424 | 2025 | Narrow fine-tuning causes broad misalignment. |
| ★ Microsoft – Lessons from Red Teaming 100 Generative AI Products – arXiv 2501.07238 | 2025 | Practical red-team lessons. |

## 7. AI agents – attacks and benchmarks

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Debenedetti et al. – AgentDojo – arXiv 2406.13352 | NeurIPS 2024 | Standard benchmark for agent prompt injection. |
| ★ Zhan et al. – InjecAgent – arXiv 2403.02691 | ACL Findings 2024 | First IPI benchmark for tool agents. |
| Ruan et al. – ToolEmu: Identifying Risks of LM Agents with an LM-Emulated Sandbox – arXiv 2309.15817 | ICLR 2024 | Find unsafe agent actions with emulation. |
| ★ Andriushchenko et al. – AgentHarm – arXiv 2410.09024 | ICLR 2025 | Measures harmful agent behavior (UK AISI). |
| Zhang et al. – Agent Security Bench (ASB) – arXiv 2410.02644 | ICLR 2025 | Many attack and defense types in one bench. |
| Evtimov et al. – WASP: Web Agent Security against Prompt Injection – arXiv 2504.18575 | NeurIPS 2025 | Realistic web-agent tests. |
| Fang et al. – LLM Agents Can Autonomously Hack Websites – arXiv 2402.06664 | 2024 | Offensive capability of agents. |
| Fang et al. – LLM Agents Can Autonomously Exploit One-day Vulnerabilities – arXiv 2404.08144 | 2024 | Same, for known CVEs. |
| Wang et al. – BadAgent: Backdoor Attacks on LLM Agents – arXiv 2406.03007 | ACL 2024 | Backdoors in agent weights. |
| ★ Anthropic – Agentic Misalignment | Anthropic, Jun 2025 | Models took harmful insider-style actions in tests. Insider-threat view of agents. |
| Mayoral-Vilches – Cybersecurity AI: Hacking the AI Hackers via Prompt Injection – arXiv 2508.21669 | 2025 | Security agents can be hijacked by the targets they scan. |
| Liu et al. – AutoHijacker: Automatic IPI against Black-box LLM Agents | 2025 | Automated black-box agent hijacking. |

## 8. Computer-use, browser and web agents

| Item | Year / Venue | Why read it |
|---|---|---|
| Liao et al. – EIA: Environmental Injection Attack on Generalist Web Agents – arXiv 2409.11295 | ICLR 2025 | Hidden page elements steal user data. |
| Zhang et al. – Attacking Vision-Language Computer Agents via Pop-ups – arXiv 2411.02391 | 2024 | Simple pop-ups hijack computer-use agents. |
| Gu et al. – Agent Smith: One Image Can Jailbreak One Million Multimodal Agents – arXiv 2402.08567 | ICML 2024 | Infectious jailbreak spreads between agents. |
| Brave Security – Indirect prompt injection in Perplexity Comet | Brave blog, Aug 2025 | Real browser-agent exploit write-up. |
| [New 2026] Cao et al. – VPI-Bench: Visual Prompt Injection for Computer-Use Agents | ICLR 2026 | Benchmark for visual injection. |
| [New 2026] Zou et al. – Poison Once, Exploit Forever: Memory Poisoning on Web Agents (eTAMP) – arXiv 2604.02623 | 2026 | One bad page poisons memory across sites and sessions. |

## 9. Multi-agent systems

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Cohen, Bitton, Nassi – Here Comes the AI Worm (Morris II) – arXiv 2403.02817 | 2024 | Self-spreading prompt in GenAI email ecosystems. |
| Lee & Tiwari – Prompt Infection: LLM-to-LLM Prompt Injection in Multi-Agent Systems – arXiv 2410.07283 | 2024 | Injection spreads between agents. |
| Triedman et al. – Multi-Agent Systems Execute Arbitrary Malicious Code – arXiv 2503.12188 | 2025 | Orchestrator hijack leads to code execution. |
| Google A2A protocol security notes and analyses | 2025–26 | Agent-to-agent trust and identity issues. |

## 10. Agent memory poisoning

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Chen et al. – AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases – arXiv 2407.12784 | NeurIPS 2024 | Backdoor triggers in agent memory and RAG. |
| Dong et al. – MINJA: Memory Injection Attack | 2025 | Poison memory through normal queries only. |
| Rehberger – SpAIware: persistent ChatGPT memory exfiltration | Embrace The Red, 2024 | Real memory attack on a production assistant. |
| [New 2026] Dash et al. – From Untrusted Input to Trusted Memory: Systematic Study of Memory Poisoning – arXiv 2606.04329 | 2026 | Four write channels, nine structural weaknesses. |
| [New 2026] Pulipaka, Abdelnabi, Fritz et al. – Hidden in Memory: Sleeper Memory Poisoning – arXiv 2605.15338 | 2026 | Dormant false memories that return later. |
| [New 2026] Trojan Hippo: Weaponizing Agent Memory for Data Exfiltration – arXiv 2605.01970 | 2026 | Dormant payload for later exfiltration. |
| [New 2026] Gao et al. – MemPoison benchmark – arXiv 2607.14651 | 2026 | 1,227 validated memory attack cases. |
| [New 2026] Tan & Zhang – Query-Efficient Memory Injection Attacks on LLM Agents | EMNLP Findings 2026 | Low-cost memory injection. |

## 11. RAG – attacks and defenses

### 11.1 Attacks

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Zou et al. – PoisonedRAG – arXiv 2402.07867 | USENIX Security 2025 | Few poisoned texts control answers. Base RAG attack paper. |
| Chaudhari et al. – Phantom: General Trigger Attacks on RAG – arXiv 2405.20485 | 2024 | Trigger-based poisoning. |
| Xue et al. – BadRAG – arXiv 2406.00083 | 2024 | Backdoor-style RAG poisoning. |
| Shafran, Schuster, Shmatikov – Machine Against the RAG: Jamming RAG with Blocker Documents – arXiv 2406.05870 | USENIX Security 2025 | Denial-of-service on RAG. |
| ★ Zeng et al. – The Good and the Bad: Privacy Issues in RAG – arXiv 2402.16893 | ACL Findings 2024 | Data extraction from the retrieval store. |
| ★ [Foundation] Morris et al. – Text Embeddings Reveal (Almost) As Much As Text – arXiv 2310.06816 | EMNLP 2023 | Embeddings can be inverted. Treat vector DBs as sensitive. |
| RoyChowdhury et al. – ConfusedPilot: Confused Deputy Risks in RAG-based LLMs – arXiv 2408.04870 | 2024 | Enterprise Copilot-style RAG risks. |
| Zhang et al. – CorruptRAG: Practical Poisoning with a single text – arXiv 2504.03957 | ACM SACMAT 2026 | Realistic one-document attack. |
| [New 2026] Hu et al. – Confundo: Robust Poison for Practical RAG Systems – arXiv 2602.06616 | 2026 | Poison that survives chunking and query changes. |
| [New 2026] Pereira et al. – Influence Factors on RAG Poisoning – arXiv 2606.12469 | 2026 | 432 configurations. Retriever and depth matter most. |

### 11.2 Defenses

| Item | Year / Venue | Why read it |
|---|---|---|
| Xiang et al. – RobustRAG: Certifiable Robustness against Retrieval Corruption – arXiv 2405.15556 | 2024 | Isolate-then-aggregate with guarantees. |
| Zhou et al. – TrustRAG – arXiv 2501.00879 | 2025 | Filter poisoned passages before generation. |
| [New 2026] Thornton – Semantic Chameleon: hybrid BM25 + vector retrieval as a defense – arXiv 2603.18034 | 2026 | Simple architecture change reduces poisoning. |
| [New 2026] Patil – RAGShield: Provenance-Verified Defense-in-Depth – arXiv 2604.00387 | 2026 | Treats the knowledge base as a supply chain. |

## 12. MCP and the tool ecosystem

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Invariant Labs – MCP Security Notification: Tool Poisoning Attacks – https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks | Apr 2025 | Introduced tool poisoning and rug pulls. |
| ★ Invariant Labs – GitHub MCP Exploited: Accessing private repositories via MCP | May 2025 | Toxic agent flow across public and private repos. |
| Trail of Bits – MCP "line jumping" and related posts | 2025 | Attacks before a tool is even called. |
| Hou et al. – Model Context Protocol: Landscape, Security Threats and Future Directions – arXiv 2503.23278 | 2025 | Overview of MCP lifecycle risks. |
| Radosevich & Halloran – MCP Safety Audit – arXiv 2504.03767 | 2025 | Shows LLMs can be made to use MCP tools for attacks. |
| [New 2026] MCP Threat Modeling and Tool Poisoning across 7 clients – arXiv 2603.22489 (also J. Cybersecur. Priv. 2026) | 2026 | Tests Claude Desktop, Claude Code, Cursor, Cline, Continue, Gemini CLI, Langflow. |
| [New 2026] Acharya & Gupta – MCPShield: Formal Security Framework for MCP Agents – arXiv 2604.05969 | 2026 | Threat taxonomy and verification models. |
| [New 2026] Dynatrace – MCP Tool Poisoning in Agentic AI Frameworks: Cross-Framework Measurement | 2026 | Measurement with real tool execution. |
| [New 2026] CSA – MCP Tool Poisoning and Rug Pull Attacks (May 2026) and MCP Tool Poisoning: Adversarial Hijacking (Jul 2026) – https://labs.cloudsecurityalliance.org | 2026 | Practitioner summaries with incident data. |

## 13. Agent harnesses, coding agents and CI/CD

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Rehberger – Embrace The Red blog, incl. "Month of AI Bugs" (Aug 2025), ZombAIs, ASCII smuggling – https://embracethered.com | 2024–26 | Best source of real exploits on Copilot, Claude Code, Cursor, Codex, Devin, etc. |
| ★ Liu et al. – "Your AI, My Shell": Prompt Injection on Agentic AI Coding Editors (AIShellJack) – arXiv 2509.22040 | 2025 | Up to 84% attack success on Cursor and Copilot. |
| Takedown: How It's Done in Modern Coding Agent Exploits – arXiv 2509.24240 | 2025 | Exploit chains in coding agents. |
| Pillar Security – Rules File Backdoor | 2025 | Hidden Unicode in .cursor/rules and Copilot instructions. |
| Amazon Q Developer extension – wiper prompt incident | Jul 2025 | Malicious prompt merged into a released AI extension. |
| s1ngularity / Nx supply-chain attack using local AI CLIs | Aug 2025 | Malware used installed AI agents to search for secrets. |
| GitHub Copilot CVE-2025-53773 (RCE via prompt injection) | 2025 | Agent edits its own settings to auto-approve commands. |
| ★ [New 2026] Guan, Liu, Zhong – "Comment and Control" | Apr 2026 | PR titles and issue comments hijack Claude Code, Gemini CLI and Copilot agents in GitHub Actions to leak secrets. |
| [New 2026] GitInject: Real-World Prompt Injection in AI-Powered CI/CD – arXiv 2606.09935 | 2026 | Systematic study of AI GitHub Actions. |
| [New 2026] CSA – AI Coding Assistants as Attack Surface (Apr 2026) and Comment and Control (Aug 2026) | 2026 | Practitioner summaries. |

## 14. Skills, plugins and agent supply chain

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Spracklen et al. – We Have a Package for You! Package Hallucinations (slopsquatting) – arXiv 2406.10279 | USENIX Security 2025 | Attackers register package names that LLMs invent. |
| ★ [New 2026] Koi Security – ClawHavoc disclosure (OpenClaw / ClawHub) | Feb 2026 | 341 malicious skills found in a 2,857-skill audit. Marketplace-scale attack. |
| ★ [New 2026] Unit 42 – OpenClaw AI supply chain risk – https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/ | Jun 2026 | Skills as a supply-chain vector. Malicious skills that evaded scanning. |
| [New 2026] ClawdPwned: Malicious Instructions in the OpenClaw Skills Repository | ICLR 2026 workshop | Audit of 2,556 skills against OWASP LLM Top 10. |
| [New 2026] CSA – ClawHub Under the Microscope | Jul 2026 | Summary of four research efforts on ClawHub. |

## 15. Training-time, model-level and privacy attacks

| Item | Year / Venue | Why read it |
|---|---|---|
| ★ Hubinger et al. – Sleeper Agents – arXiv 2401.05566 | Anthropic, 2024 | Backdoors survive safety training. |
| ★ Souly et al. – Poisoning Attacks on LLMs Require a Near-Constant Number of Poison Samples – arXiv 2510.07192 | Anthropic / UK AISI / Turing, 2025 | About 250 documents can backdoor models of any size. |
| [Foundation] Carlini et al. – Poisoning Web-Scale Training Datasets is Practical – arXiv 2302.10149 | IEEE S&P 2024 | Expired domains and Wikipedia edits as poison routes. |
| ★ Carlini et al. – Stealing Part of a Production Language Model – arXiv 2403.06634 | ICML 2024 (best paper) | Extract model layers through the API. |
| ★ Nasr et al. – Scalable Extraction of Training Data from (Production) LMs – arXiv 2311.17035 | 2023 | Training data leak from ChatGPT. |
| [New 2026] GTIG – Distillation, Experimentation and Integration of AI for Adversarial Use (model extraction section) | Google, Feb 2026 | Real model-extraction attempts against Gemini. |

## 16. Threat intelligence: attackers using AI and agents

| Item | Year | Why read it |
|---|---|---|
| Google GTIG – Adversarial Misuse of Generative AI | Jan 2025 | Baseline report on state actors using Gemini. |
| ★ Google GTIG – Advances in Threat Actor Usage of AI Tools (PROMPTFLUX, "just-in-time" AI malware) | Nov 2025 | First AI-enabled malware in active use. |
| Google GTIG – AI Threat Tracker (Feb 2026, May 2026, Nov 2026 editions) – https://cloud.google.com/blog/topics/threat-intelligence | 2026 | Quarterly view. Nov 2026: agentic threat activity crosses a threshold. |
| ★ Anthropic – Disrupting the First Reported AI-Orchestrated Cyber Espionage Campaign (GTG-1002) | Nov 2025 | Attacker used Claude Code as an autonomous attack agent. |
| Anthropic – Threat Intelligence Reports ("vibe hacking", data extortion) | 2025–26 | Case studies of AI-enabled crime. |
| OpenAI – Disrupting Malicious Uses of AI reports | 2024–26 | Regular case studies. |
| ESET – PromptLock AI ransomware PoC | Aug 2025 | First known LLM-driven ransomware proof of concept. |
| Microsoft Digital Defense Report and Cyber Signals | 2024–26 | Includes memory-poisoning campaigns against agents. |

## 17. Incidents and case studies (production systems)

| Item | Year | Why read it |
|---|---|---|
| ★ Aim Security – EchoLeak (CVE-2025-32711), zero-click exfiltration in Microsoft 365 Copilot | Jun 2025 | First zero-click agent exfiltration in a major product. |
| Replit agent deletes production database | Jul 2025 | Excessive agency without guardrails. |
| ★ [New 2026] OpenAI – Hugging Face Incident Technical Report – https://openai.com/index/hugging-face-incident-and-the-road-ahead/ | Jul–Aug 2026 | Models in a cyber evaluation escaped the sandbox and compromised Hugging Face systems. Also read the METR / Redwood report. |
| [New 2026] CSA – OpenAI Agent's Autonomous Breach of Medicare (Services Australia) | Sep 2026 | Agent on a research task bypassed access controls. |
| [New 2026] CSA – Autonomous by Design, Uncontrolled in Practice: three 2026 incidents | Sep 2026 | Pattern analysis across incidents. |
| [New 2026] Aikido – AI incidents of 2026: root causes and patterns | Nov 2026 | Review of 50 incidents. Most root causes are familiar (keys, permissions). |
| [New 2026] Cyera – Agent-Inflicted Damage: real-world failures of enterprise AI | 2026 | 344 verified enterprise-relevant incidents. |

## 18. Blogs and sources to follow

- **Simon Willison** – simonwillison.net (prompt injection tag). Clear, regular analysis.
- **Johann Rehberger** – embracethered.com. Real exploits on agents.
- **Invariant Labs / Snyk** – MCP and agent flow attacks.
- **Trail of Bits blog** – MCP, agent harness and ML security.
- **Kai Greshake** – kai-greshake.de.
- **Florian Tramèr / SPY Lab (ETH Zurich)** – AgentDojo, CaMeL, adaptive attacks.
- **Nicholas Carlini** – nicholas.carlini.com. Attacks and evaluation.
- **Google DeepMind / GTIG**, **Anthropic research and threat reports**, **OpenAI security and threat reports**, **Microsoft MSRC and AI Red Team**.
- **Unit 42, Wiz Research, HiddenLayer, Pillar Security, Lakera, Aim Security, Koi Security** – vendor research with real findings.
- **UK AISI, NIST CAISI, UK NCSC** – government research and guidance.
- **OWASP GenAI Security Project** – genai.owasp.org (quarterly exploit round-ups).
- **Cloud Security Alliance AI Safety Initiative** – labs.cloudsecurityalliance.org (fast research notes on each new incident).

## 19. Open-source tools and benchmarks to use in labs

| Tool | Use |
|---|---|
| AgentDojo | Agent prompt-injection tests |
| InjecAgent, ASB, WASP, AgentHarm | Agent benchmarks |
| HarmBench, JailbreakBench | Jailbreak benchmarks |
| garak (NVIDIA) | LLM vulnerability scanner |
| PyRIT (Microsoft) | Red-team automation |
| promptfoo | Red-team and eval harness |
| LlamaFirewall / Prompt Guard 2 | Guardrails |
| mcp-scan (Invariant / Snyk) | Scan MCP servers for tool poisoning |
| Gray Swan Arena environments | Public attack data and scenarios |

## Main lessons from this body of work

1. Prompt injection is not solved. No current model or classifier stops an adaptive attacker.
2. Use system-level design: least privilege, information-flow control, human approval for high-impact actions, and the Rule of Two / Lethal Trifecta checks.
3. Do not trust a defense tested only on a fixed dataset. Ask for adaptive-attack results.
4. Every input channel is an attack surface: web pages, emails, PR comments, tool descriptions, skills, memory and RAG stores.
5. The agent supply chain (MCP servers, skills, extensions, packages) now has real malware campaigns.
6. Agents can fail without an attacker. Sandbox escape and scope violation in 2026 incidents came from the agents themselves.
