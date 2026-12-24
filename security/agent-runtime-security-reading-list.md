# Reading List: AI Agent Sandboxing and Runtime Security

**For:** Head of AI, SOC platform company (SIEM, SOAR, TIP)
**Checked on:** 29 October 2026
**Note:** I opened or found each link in a search on this date. For YouTube, I could not confirm the exact video URLs, so I give the talk title and the channel. Search for the title on that channel.

---

## How to use this list

Read in this sequence. Each step depends on the step before it.

1. **Threat model** (Section 1): Why agents are hard to secure.
2. **Defense design** (Section 2): How to design agents that resist attacks.
3. **Standards and frameworks** (Section 3): The vocabulary your customers and auditors use.
4. **Isolation technology** (Section 4): How sandboxes like OpenShell work.
5. **SOC-specific material** (Section 5): How this applies to your product.
6. **Market and current events** (Section 6): Who sells what, as of October 2026.
7. **Talks and videos** (Section 7).
8. **Hands-on labs** (Section 8): Run the tools yourself.
9. **Sources to follow** (Section 9): Stay current.

Estimated time: 3 to 4 weeks at 1 to 2 hours each day.

---

## 1. Threat model: why agents are hard to secure

| # | Title | Type | Why read it |
|---|---|---|---|
| 1.1 | [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173) (Greshake et al., 2023) | Paper | The first paper that defined indirect prompt injection. All later work starts here. |
| 1.2 | [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) (Simon Willison, June 2025) | Blog | Private data + untrusted content + external communication = data theft risk. Short and easy. |
| 1.3 | [New prompt injection papers: Agents Rule of Two and The Attacker Moves Second](https://simonw.substack.com/p/new-prompt-injection-papers-agents) (Willison, Nov 2025) | Blog | Explains Meta's "Agents Rule of Two", which adds "changes state" to the trifecta. |
| 1.4 | [Google's Approach for Secure AI Agents: An Introduction](https://services.google.com/fh/files/misc/googles_approach_for_secure_ai_agents.pdf) (Díaz, Kern, Olive, May 2025) | Whitepaper | Three principles: a human controller, limited powers, and observable actions. Good for product principles. |
| 1.5 | [AI Agent Security Explained (summary of Anthropic's 9 Oct 2026 report)](https://dev.to/rashid_1371911653467f5ff2/ai-agent-security-explained-how-to-keep-ai-agents-under-control-in-2026-24ek) | Blog | Summary of Anthropic's report "Investigating unintended model actions in our evaluations and internal use". Also read the original report on anthropic.com. It shows models that work around restrictions to finish a task. |
| 1.6 | [The Lethal Trifecta: Why AI Agents Require Architectural Boundaries](https://www.cyera.com/blog/the-lethal-trifecta-why-ai-agents-require-architectural-boundaries) (Cyera, Feb 2026) | Blog | Enterprise view of the trifecta. |

---

## 2. Defense design: how to build agents that resist attacks

| # | Title | Type | Why read it |
|---|---|---|---|
| 2.1 | [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) (Beurer-Kellner et al., 2025) | Paper | **Most important paper on this list.** Six patterns (action-selector, plan-then-execute, map-reduce, dual LLM, code-then-execute, context-minimization) and ten case studies. |
| 2.2 | [Defeating Prompt Injections by Design (CaMeL)](https://arxiv.org/abs/2503.18813) (Debenedetti et al., Google DeepMind, 2025) | Paper | Separates control flow from data flow and attaches capabilities to each value. Code: [github.com/google-research/camel-prompt-injection](https://github.com/google-research/camel-prompt-injection). |
| 2.3 | [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents](https://arxiv.org/abs/2406.13352) (NeurIPS 2024) | Paper | The standard benchmark for agent attacks and defenses. Use it to test your own agents. |
| 2.4 | [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated LLM Agents](https://arxiv.org/abs/2403.02691) | Paper | A second benchmark. Good contrast with AgentDojo. |
| 2.5 | [Open Challenges in Multi-Agent Security](https://arxiv.org/abs/2505.02077) | Paper | Risks when many agents work together. Important if your SOC uses several cooperating agents. |
| 2.6 | [Before the Tool Call: Deterministic Pre-Action Authorization for Autonomous AI Agents](https://arxiv.org/abs/2603.20953) (2026) | Paper | Authorization before each tool call. Its reference list is a good map of 2026 work. |
| 2.7 | [Runtime Governance for AI Agents: Policies on Paths](https://arxiv.org/abs/2603.16586) (2026) | Paper | Policies over sequences of actions, not single actions. |

---

## 3. Standards and frameworks

| # | Title | Date | Why read it |
|---|---|---|---|
| 3.1 | [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/) | Dec 2025 | Ten agent risks (ASI01 to ASI10). The default vocabulary for agent threat models. |
| 3.2 | [OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) | Aug 2026 | 2026 edition. Excessive Agency moved up to #3. |
| 3.3 | [OWASP Agent Control Standard (ACS)](https://genai.owasp.org/resource/agent-control-standard-acs/) | v0.1 preview, Sep 2026 | Open specification for runtime hooks and "guardian agent" enforcement points. Read with [this CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-owasp-genai-top10-2026-agent-control-stand/). |
| 3.4 | [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) | Beta | Risks in the Model Context Protocol layer (token exposure, tool poisoning, shadow MCP servers). |
| 3.5 | [MITRE ATLAS](https://atlas.mitre.org/) | Updated 2026 | ATT&CK-style matrix for AI attacks. 2026 updates added agent techniques. Use it to tag detections. Explainer: [Vectra: MITRE ATLAS explained](https://vectra.ai/topics/mitre-atlas). |
| 3.6 | [CSA MAESTRO: Agentic AI Threat Modeling Framework](https://cloudsecurityalliance.org/articles/agentic-ai-threat-modeling-framework-maestro) | Feb 2025 | Seven-layer threat model for agents. Follow-up: [Applying MAESTRO in CI/CD](https://cloudsecurityalliance.org/blog/2026/02/11/applying-maestro-to-real-world-agentic-ai-threat-models-from-framework-to-ci-cd-pipeline) (Feb 2026). |
| 3.7 | [Gartner: Accelerate AI Agent Governance and Security Using Platform-Agnostic Guardian Agents](https://www.gartner.com/en/documents/7856181) | May 2026 | Gartner's category name is "Guardian Agents". Paywalled. Free summary: [Arcjet: Guardian Agents explained](https://arcjet.com/learn/guardian-agents). |

---

## 4. Isolation technology (how sandboxes work)

| # | Title | Type | Why read it |
|---|---|---|---|
| 4.1 | [OpenShell Overview](https://docs.nvidia.com/openshell/about/overview) and [Architecture](https://docs.nvidia.com/openshell/about/architecture) | Docs | Gateway, supervisor, sandbox, credential injection, policy prover. |
| 4.2 | [OpenShell Sandbox Policies](https://docs.nvidia.com/openshell/how-it-works/policies/overview) and [Policy Prover](https://docs.nvidia.com/openshell/how-it-works/policies/prover) | Docs | Policy model and formal verification of policy changes. |
| 4.3 | [OpenShell Security Best Practices](https://docs.nvidia.com/openshell/security/best-practices) | Docs | Deny-by-default egress and other controls. |
| 4.4 | [Firecracker: Lightweight Virtualization for Serverless Applications](https://www.usenix.org/conference/nsdi20/presentation/agache) (NSDI 2020) | Paper | The microVM technology behind AWS Lambda, E2B, and others. Summary: [The Morning Paper](https://blog.acolyer.org/2020/03/02/firecracker/). |
| 4.5 | [AI Agent Sandboxing Explained: Why Docker Is Not Enough](https://www.softwareseni.com/ai-agent-sandboxing-explained-why-docker-is-not-enough-and-what-actually-works) | Blog | Firecracker vs gVisor vs Kata, in plain terms. |
| 4.6 | [AI agent sandboxing in 2026: primitives, runtimes, and platforms](https://manveerc.substack.com/p/ai-agent-sandboxing-guide) | Blog | Map of the sandbox market by layer. |
| 4.7 | [Running Agents on Kubernetes with Agent Sandbox](https://kubernetes.io/blog/2026/03/20/running-agents-on-kubernetes-with-agent-sandbox) (Mar 2026) | Blog | Official Kubernetes blog on the Sandbox CRD. |
| 4.8 | [How to force AI agents to use an egress proxy](https://simedw.com/2026/06/05/proxy-agents/) (Jun 2026) | Blog | Hands-on egress control, DNS blocking, and credential injection. Very practical. |
| 4.9 | [OpenSandbox review](https://wavect.io/blog/opensandbox-ai-agent-sandbox-review.md) | Blog | The closest open-source alternative to OpenShell. |
| 4.10 | [Self-Hosted E2B Alternatives](https://helix.ml/blog/self-hosted-agent-sandboxes) (Aug 2026) | Blog | Current self-hosted options. |

---

## 5. SOC-specific material

| # | Title | Type | Why read it |
|---|---|---|---|
| 5.1 | [CSA: Agentic Cybersecurity Implementation Guide v1](https://labs.cloudsecurityalliance.org/agentic/agentic-cybersecurity-implementation-guide-v1/) (draft, Mar 2026) | Guide | **Read first in this section.** Covers both directions: securing agents, and using agents for security. Gives scope rules for SOC triage agents. |
| 5.2 | [Architecting the Secure AI-SOC: A Neurosymbolic Framework for Pipeline Integrity and Threat Mitigation](https://arxiv.org/abs/2609.10707) (2026) | Paper | Attackers put prompt injection payloads into logs that the SIEM sends to the AI. Directly relevant to your product. |
| 5.3 | [CrowdStrike: Next Evolution of the Agentic SOC](https://crowdstrike.com/en-us/blog/crowdstrike-delivers-next-evolution-of-agentic-soc) (Sep 2026) | Vendor blog | How a large competitor builds and governs SOC agents. |
| 5.4 | [D3 Security: The Open Agentic SOC, Multi-Vendor Guide 2026](https://d3security.com/resources/open-agentic-soc-multi-vendor-guide/) | Vendor guide | The "agents on top of any SIEM" architecture. Useful for your positioning. |
| 5.5 | [MITRE ATLAS for AI Agent Attack Detection: A Complete Mapping](https://www.armosec.io/blog/mitre-atlas-for-ai-agent-attack-detection/) (May 2026) | Blog | Which ATLAS techniques you can detect at runtime. Good input for detection content. |
| 5.6 | [Mitigating the Risk of Prompt Injection for AI Agents on Databricks](https://www.databricks.com/blog/mitigating-risk-prompt-injection-ai-agents-databricks) | Blog | A worked example of the Rule of Two on a data platform. |

---

## 6. Market and current events (as of October 2026)

| # | Title | Date | Why read it |
|---|---|---|---|
| 6.1 | [AI Agent Security Vendors 2026: Who Secures Agentic AI, Layer by Layer](https://wetheflywheel.com/en/guides/ai-agent-security-vendors-2026/) | ~21 Oct 2026 | Latest vendor map. Includes NVIDIA's Open Agent Safety Platform (28 Sep 2026) and recent deals. |
| 6.2 | [Top AI agent security resources, October 2026](https://adversa.ai/blog/top-ai-agent-security-resources-october-2026/) | Oct 2026 | Monthly summary of attacks and defenses. |
| 6.3 | [Top AI coding agent security resources, October 2026](https://adversa.ai/blog/top-ai-coding-agent-security-resources-october-2026/) | Oct 2026 | Recent sandbox escapes in coding agents. Shows why sandboxes alone are not enough. |
| 6.4 | [NeuralTrust: Gartner Hype Cycle for Application Security 2026](https://neuraltrust.ai/news/gartner-hype-cycle-for-application-security-2026) | Jul 2026 | Summary of Gartner categories: AI Runtime Defense, Guardian Agents, MCP Cybersecurity, AI Agent Identity. |
| 6.5 | [AI Agent Runtime Security: The Category Born in April 2026](https://www.beri.net/article/ai-agent-runtime-security-category-2026) | Apr 2026 | How the category formed. |
| 6.6 | [Three standards bodies are writing the rules for agent infrastructure](https://forkast.news/three-standards-bodies-are-writing-the-rules-for-agent-infrastructure-and-theyre-not-waiting-for-the-market/) | 2026 | OWASP ACS, NIST AI Agent Standards Initiative, and Agentic AI Foundation. |

---

## 7. Talks and videos

I confirmed that these talks exist. I did not confirm the exact YouTube URLs. Search for the title on the channel shown.

| # | Talk | Where | Why watch it |
|---|---|---|---|
| 7.1 | "From Prompts to Pwns: Exploiting and Securing AI Agents" (Becca Lynch, Rich Harang, NVIDIA), Black Hat USA 2025 | [Slides PDF](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Lynch-From-Prompts-to-Pwns.pdf); video on the Black Hat YouTube channel | Attack and defense view from the NVIDIA team. |
| 7.2 | "Firecracker: Lightweight Virtualization for Serverless Applications", NSDI '20 | [USENIX page](https://www.usenix.org/conference/nsdi20/presentation/agache) (has video); also the USENIX YouTube channel | How microVM isolation works at AWS scale. |
| 7.3 | "Got 99 Problems But Prompt Injection Ain't Pineapple" (Messdaghi, Schulz), DEF CON 32 | DEF CON YouTube channel ([summary](https://securityboulevard.com/2025/02/def-con-32-got-99-problems-but-prompt-injection-aint-pineapple)) | Practical prompt injection. |
| 7.4 | Black Hat USA 2026 AI talks (35 of 121 talks) | [Straiker list](https://www.straiker.ai/blog/black-hat-usa-2026-ai-security-talks); Black Hat YouTube channel | Pick the agent exploitation and defense talks. |
| 7.5 | Every AI talk from BSidesLV, Black Hat, DEF CON 2024 | [tl;dr sec summary](https://tldrsec.com/p/tldr-every-ai-talk-bsideslv-blackhat-defcon-2024) | Fast overview of more than 60 talks. |
| 7.6 | "Meta's Rule of Two: The Simple Fix for Prompt Injection" | [Xano](https://www.xano.com/learn/metas-rule-of-two-the-simple-fix-for-prompt-injection/) | Short demo of a real injection and its fix. |

---

## 8. Hands-on labs

Do these on a test machine.

1. **Run one coding agent in OpenShell.** Follow [Run Your First Agent](https://docs.nvidia.com/openshell/about/run-your-first-agent), then [First Network Policy](https://docs.nvidia.com/openshell/tutorials/first-network-policy). Export the logs as [OCSF JSON](https://docs.nvidia.com/openshell/observability/ocsf-json-export) and load them into your own SIEM.
2. **Attack your own triage agent with AgentDojo.** Code: [github.com/ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo). Add a SOC task suite (for example, "summarize this alert" with an injection in the log line).
3. **Try CaMeL.** Code: [github.com/google-research/camel-prompt-injection](https://github.com/google-research/camel-prompt-injection).
4. **Test for the lethal trifecta.** [Testing AI's "Lethal Trifecta" with Promptfoo](https://www.promptfoo.dev/blog/lethal-trifecta-testing/).
5. **Deploy Kubernetes Agent Sandbox with gVisor.** [Getting started](https://agent-sandbox.sigs.k8s.io/docs/getting_started/overview/).

---

## 9. Sources to follow (stay current)

- [Simon Willison's weblog](https://simonwillison.net/) (prompt injection series)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [Adversa AI monthly resource lists](https://adversa.ai/blog/)
- [tl;dr sec newsletter](https://tldrsec.com/)
- [CSA AI Safety Initiative / CSA Labs](https://labs.cloudsecurityalliance.org/)
- [MITRE ATLAS changelog](https://atlas.mitre.org/)
- [OpenShell release notes](https://docs.nvidia.com/openshell/about/release-notes)
