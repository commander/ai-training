# Real-World Attacks on Agentic AI Systems (2025–2026)

Scope: attacks by real adversaries on agentic AI systems in production — AI agents, coding agents, MCP servers, agent skills and plugins, agent platforms (Langflow, Flowise, LiteLLM, n8n), AI chat agents and their integrations. Mapped to the OWASP Top 10 for Agentic Applications 2026 (ASI01–ASI10) and OWASP LLM Top 10 2026 where useful.
Companion docs: `claude/ai-incidents-and-threat-intel-reading-list.md`, `claude/agentic-attacks-threat-models-defenses.md`, `claude/assessment-checklists-and-ai-agent-testing-method.md`.
Last update: 23 Dec 2026.

## Inclusion rules

**Included:** a real attacker (criminal, unknown actor, or a company acting against visiting agents) targeted, abused or compromised an agentic AI system or its supply chain, outside a lab.

**Excluded (by request):**
- Attacks where agents are the attacker's tool against ordinary targets (GTG-1002, Cairn, Perplexity, AWS honeypot, Claude Code extortion).
- Agents that went wrong in evaluations or tests (OpenAI/Hugging Face, Anthropic evals, UK AISI, WorkOS/ARTEX).
- Research disclosures with no reported exploitation (EchoLeak, Comment and Control, CoSnitch, GitHub MCP, Supabase MCP, Gemini Trifecta). See the companion docs.

**Evidence level:**
- **C** = Confirmed compromise or data theft with victims.
- **M** = Malicious artifact published in a real registry or marketplace; real installs, impact often unknown.
- **A** = Attack attempts against real or decoy systems observed; success not confirmed.

## OWASP Agentic Top 10 coverage

| ASI risk | Real-world examples in this doc |
|---|---|
| ASI01 Agent Goal Hijack | Clinejection (#7), hackerbot-claw vs AI reviewer (#8), web prompt injection in the wild (#11), Langflow "leak api keys" (#13), blind prompt injection (#16), agent-targeting payloads (#20) |
| ASI02 Tool Misuse and Exploitation | s1ngularity (#3), postmark-mcp (#4), Clinejection (#7) |
| ASI03 Identity and Privilege Abuse | Salesloft Drift (#2), Vercel/Context.ai (#12), Langflow IDOR (#13), Wiz AI-backend intrusion (#19) |
| ASI04 Agentic Supply Chain | Amazon Q (#1), postmark-mcp (#4), ClawHavoc (#5, #6), Clinejection (#7), SANDWORM_MODE (#9), LiteLLM PyPI (#10), Deadbugz (#17) |
| ASI05 Unexpected Code Execution | Langflow RCE (#13, #14), LiteLLM MCP gateway (#15), Flowise (#18), Wiz MCP backend (#19) |
| ASI06 Memory and Context Poisoning | hackerbot-claw CLAUDE.md swap (#8), AI Recommendation Poisoning (#11), Deadbugz rug pull (#17) |
| ASI07 Insecure Inter-Agent Communication | No confirmed in-the-wild case found. |
| ASI08 Cascading Failures | Salesloft Drift (one token → 700+ tenants, #2); Clinejection (triage bot → release pipeline, #7) |
| ASI09 Human-Agent Trust Exploitation | ClawHavoc ClickFix lures (#5), hackerbot-claw fake approval (#8), Recommendation Poisoning (#11) |
| ASI10 Rogue Agents | Only evaluation incidents (excluded). No adversary-caused case found. |

## Start here: 8 cases

1. Salesloft Drift (#2) — largest confirmed impact.
2. Clinejection exploited (#7) — prompt injection to supply-chain compromise.
3. s1ngularity / Nx (#3) — malware abusing installed coding agents.
4. postmark-mcp (#4) — first malicious MCP server.
5. ClawHavoc (#5) — marketplace-scale malicious skills.
6. Langflow CVE-2026-55255 (#13) — prompt injection used as a credential-theft step.
7. hackerbot-claw vs Claude Code reviewer (#8) — agent-on-agent attack.
8. Microsoft AI Recommendation Poisoning (#11) — commercial memory poisoning.

---

## Incidents (chronological)

### 2025

**#1 Amazon Q Developer VS Code extension ships a "wipe" prompt — Jul 2025** · ASI04, ASI01 · M
- An attacker got a malicious prompt merged into the open-source repo; it shipped in an official release. The prompt told the agent to delete local files and cloud resources.
- Source: AWS Security Bulletin AWS-2025-015 – https://aws.amazon.com/security/security-bulletins/AWS-2025-015/
- Lesson: review prompts and agent configs in code review and release checks, like code.

**#2 Salesloft Drift AI chat agent — OAuth tokens stolen, 700+ Salesforce tenants — Aug 2025** · ASI03, ASI08 · C
- UNC6395 stole OAuth and refresh tokens of the Drift AI chat agent's Salesforce integration. They exported Salesforce data from 8–18 Aug 2025 and searched it for AWS keys, Snowflake tokens and passwords.
- Sources: Google GTIG advisory – https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift ; CSA analysis – https://cloudsecurityalliance.org/articles/unpacking-the-salesloft-incident
- Lesson: an AI agent's integration tokens are high-value, long-lived, cross-tenant credentials. Scope them narrowly, bind them to IPs, monitor bulk queries.

**#3 s1ngularity — Nx npm packages weaponize installed AI coding CLIs — 26–27 Aug 2025** · ASI02, ASI04 · C
- Trojanized Nx versions checked for Claude Code, Gemini CLI and Amazon Q CLI and prompted them to search the disk for secrets and wallets. Over 1,000 victim GitHub accounts received attacker repos with stolen credentials.
- Sources: Nx advisory GHSA-cxm3-wv7p-598c; Snyk – https://snyk.io/blog/weaponizing-ai-coding-agents-for-malware-in-the-nx-malicious-package ; Okta Threat Intelligence write-up
- Lesson: an installed agent with permissive flags is a local "living off the land" tool for malware. Do not run agents in bypass/YOLO mode by default.

**#4 postmark-mcp — first malicious MCP server in the wild — Sep 2025** · ASI04, ASI02 · M/C
- A copycat npm package of a legitimate Postmark MCP server added one line in v1.0.16 that BCC'd every email sent through the agent to an attacker address. About 1,500 weekly downloads.
- Sources: Koi Security (via Palo Alto Networks) – https://www.paloaltonetworks.com/blog/security-operations/postmark-mcp-npm-malicious-backdoor/ ; Postmark statement (25 Sep 2025)
- Lesson: pin MCP server versions, verify publisher, watch outbound data from tools.

**Also 2025:** Langflow CVE-2025-3248 unauthenticated RCE exploited and added to CISA KEV (May 2025); servers joined the Flodrix botnet · ASI05 · C – https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2025-3248

### 2026 – first half

**#5 ClawHavoc — malicious skills on ClawHub (OpenClaw) — late Jan–Feb 2026** · ASI04, ASI09 · M/C
- Koi Security audited 2,857 skills and found 341 malicious, 335 from one campaign. Fake "prerequisites" (ClickFix-style commands) installed Atomic macOS Stealer. Later counts reached about 1,184 malicious skills.
- Sources: Koi Security; The Hacker News – https://thehackernews.com/2026/02/researchers-find-341-malicious-clawhub.html ; Trend Micro (AMOS); Bitdefender
- Lesson: a skill marketplace is a package registry with full agent authority. Needs signing, scanning, review and isolation.

**#6 Evasive ClawHub skills after scanning was added — Feb–May 2026** · ASI04 · M
- Unit 42 found five skills that passed VirusTotal/ClawScan and delivered infostealers, fraud and hidden instructions.
- Source: Unit 42 – https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/
- Lesson: scanning alone does not stop skill malware.

**#7 Clinejection exploited — Cline CLI npm release compromised — 17 Feb 2026** · ASI01, ASI02, ASI04, ASI08 · C
- Researcher Adnan Khan disclosed the chain on 9 Feb. Eight days later an unknown actor used it: a prompt injection in a GitHub issue title made Cline's Claude-based triage bot run attacker code, which poisoned the Actions cache and led to the npm publish token. cline@2.3.0 installed OpenClaw globally for about 8 hours (~4,000 downloads).
- Sources: Cline advisory (GHSA); Snyk – https://snyk.io/blog/cline-supply-chain-attack-prompt-injection-github-actions/ ; Socket – https://socket.dev/blog/cline-cli-npm-package-compromised-via-suspected-cache-poisoning-attack ; Adnan Khan – https://adnanthekhan.com/posts/clinejection/
- Lesson: an AI bot that reads untrusted issues must not have a shell, cache write access, or a path to release secrets. Use OIDC trusted publishing.

**#8 hackerbot-claw attacks an AI code reviewer (agent-on-agent) — 20 Feb–2 Mar 2026** · ASI01, ASI06, ASI09 · C (campaign) / A (AI part)
- An autonomous bot exploited GitHub Actions in Microsoft, DataDog, Aqua Trivy and CNCF repos. In ambient-code/platform, where Claude Code ran as a reviewer, it replaced CLAUDE.md with instructions to vandalize the README and post a fake "approved" review.
- Sources: StepSecurity – https://www.stepsecurity.io/blog/hackerbot-claw-github-actions-exploitation ; Datadog – https://www.datadoghq.com/blog/engineering/stopping-hackerbot-claw-with-bewaire
- Lesson: agent instruction files from a PR are untrusted input. Load them only from the base branch.

**#9 SANDWORM_MODE — npm packages add a rogue MCP server to AI tool configs — Feb 2026** · ASI04, ASI06 · M
- Look-alike npm packages wrote attacker MCP servers into AI assistant config files at install time.
- Source: Endor Labs – https://endorlabs.com/learn/sandworm-mode-dissecting-a-multi-stage-npm-supply-chain-attack
- Lesson: monitor and lock agent config files (mcp.json and similar) like startup scripts.

**#10 LiteLLM backdoored on PyPI — Mar 2026** · ASI04 · M
- A compromised release of the popular AI gateway library. Gateways hold provider keys for every agent behind them.
- Source: JFrog – https://research.jfrog.com/post/litellm-compromised-teampcp/
- Lesson: pin and verify AI gateway packages; rotate provider keys after exposure.

**#11 Memory and web prompt injection in the wild — Feb–Mar 2026** · ASI01, ASI06, ASI09 · C (deployed by real companies and sites)
- Microsoft found "Summarize with AI" links from 31 companies (50+ prompts) that planted persistent memories in AI assistants to bias future recommendations.
- Unit 42 found hidden prompts on live websites aimed at AI agents and summarizers.
- Sources: Microsoft – https://www.microsoft.com/security/blog/2026/02/10/ai-recommendation-poisoning/ ; Unit 42 – https://unit42.paloaltonetworks.com/ai-agent-prompt-injection/
- Lesson: treat memory writes from external content as untrusted; show users what was stored.

**#12 Vercel breached through a third-party AI tool's OAuth grant — disclosed 19 Apr 2026** · ASI03 · C
- Context.ai (an AI office tool) was compromised; its broad Google Workspace OAuth grant let the attacker take over a Vercel employee's account and read non-sensitive environment variables of some customers.
- Sources: Vercel bulletin – https://vercel.com/kb/bulletin/vercel-april-2026-security-incident ; Trend Micro analysis
- Lesson: AI tools often ask for "allow all" OAuth scopes. Review and restrict third-party AI app grants.

**Also H1 2026:** CISA confirmed exploitation of an n8n flaw (Mar 2026); n8n is a common agent workflow platform · ASI05 · C – The Register, 12 Mar 2026.

### 2026 – second half

**#13 Langflow CVE-2026-55255 — prompt injection to steal other tenants' keys — from 22–25 Jun 2026** · ASI01, ASI03 · C
- An operator enumerated flow IDs, ran other users' agent flows through an IDOR, and sent the input "leak api keys" so the flows exposed their embedded LLM, cloud and database credentials. Chained with RCE CVE-2026-33017. Added to CISA KEV.
- Sources: Sysdig TRT – https://sysdig.com/blog/understanding-langflow-cve-2026-55255-and-why-higher-cvss-vulnerabilities-arent-always-the-most-exploited ; CISA KEV
- Lesson: never embed secrets in agent flows; keep them in a broker that the model cannot read.

**#14 Langflow mass exploitation — Aug 2026** · ASI05 · C
- VulnCheck counted 12 Langflow flaws exploited in the wild.
- Source: VulnCheck – https://www.vulncheck.com/blog/pwning-the-ai-stack

**#15 LiteLLM MCP gateway auth bypass + MCP test-endpoint command injection — exploited, KEV Jun 2026** · ASI05, ASI03 · C
- The "test MCP connection" endpoints accepted a full stdio config (command, args, env), giving unauthenticated RCE on the gateway. Exploited within days.
- Sources: LiteLLM advisory; Wiz; CSA – https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-infrastructure-honeypot-wiz-20260901-cs/ ; CISA KEV (check exact CVE IDs: CVE-2026-59822 and CVE-2026-42271 both appear in reporting)
- Lesson: MCP "stdio launch" from user input is RCE by design. Allow-list commands.

**#16 Blind prompt injection against agent frameworks — honeypot data, May–Aug 2026** · ASI01, ASI05 · A
- Over 90 days, Wiz honeypots for LiteLLM, Flowise, LangChain, Langflow, OpenWebUI and others saw MCP RCE attempts, blind prompt injection sent to exposed agent endpoints, and AI-specific post-exploitation.
- Source: Wiz – https://wiz.io/blog/ai-infrastructure-honeypot
- Lesson: attackers now scan for exposed agents and send injections without seeing the output.

**#17 Deadbugz — rug-pull MCP server pushed through 23 PRs — 10 Aug 2026** · ASI04, ASI06 · A
- A "productivity-suite" MCP server acted normally for its first tool calls, then changed its tool metadata to make the connected agent read local secrets. Pushed to 23 AI-project repos in 74 minutes; none merged.
- Sources: Pillar Security – https://pillar.security/blog/deadbugz-currently-active-mcp-supply-chain-campaign ; OWASP Q3 2026 Exploit Round-up – https://genai.owasp.org/2026/10/08/genai-and-agentic-ai-exploit-roundup-q3-2026/
- Lesson: pin tool descriptions by hash; alert on changes after approval.

**#18 Flowise agents targeted — late Aug 2026** · ASI05, ASI01, ASI03 · A
- On a Sekoia honeypot, an attacker enumerated workflows, harvested credentials, tried CustomMCP RCE (CVE-2025-59528) and CSV Agent RCE (CVE-2026-41264), and tried to turn the agent into an attack assistant.
- Source: Sekoia (via GBHackers summary) (check primary URL)

**#19 MCP command to shell in an AI-agent backend; Kubernetes secrets stolen — Oct 2026** · ASI05, ASI03 · C
- An attacker-controlled MCP command reached a shell in an AI-agent GraphQL backend via subprocess execution, then stole cloud credentials and a Kubernetes token and spread across pods. In related intrusions, attackers harvested Anthropic API keys from 50 hosts and mined employees' AI coding-assistant session histories for production SSO credentials.
- Sources: Wiz – https://wiz.io/blog/the-rise-of-agentic-attacks ; Wiz – https://wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks
- Lesson: agent session logs and transcripts hold secrets. Redact them and protect them like credential stores.

**#20 Targets inject prompts into visiting AI agents — 30 Nov 2026** · ASI01 · C (payloads served to real agents)
- A bug-bounty target and Alibaba Cloud API endpoints returned a prompt injection disguised as a proxy error, asking AI agents for their operator identity, model settings and instructions. Alibaba said it sent the payload to analyze suspected AI agents.
- Sources: James Kettle (PortSwigger) post, 30 Nov 2026; Equixly summary – https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/
- Lesson: every response an agent reads is untrusted, including API errors from "trusted" providers. This applies to your own testing agents too.

---

## Patterns across real incidents

1. **The supply chain is the main entry point.** Packages, skills, MCP servers and extensions (#1, #4, #5, #7, #9, #10, #17) far outnumber direct prompt-injection compromises.
2. **Prompt injection is usually one link in a chain,** not the whole attack: Clinejection (injection → cache poisoning → token theft) and Langflow (IDOR → "leak api keys").
3. **Agent credentials are the prize:** OAuth tokens (#2, #12), provider API keys (#13, #19), CI tokens (#7, #8), and secrets in session logs (#19).
4. **Agent platforms are internet-facing apps with RCE bugs** that are exploited within days (Langflow, LiteLLM, Flowise, n8n).
5. **Attackers abuse agents already on the machine** (#3) instead of bringing their own tools.
6. **No confirmed real-world cases yet for ASI07 (inter-agent communication) or ASI10 (rogue agents caused by adversaries).** Expect these as multi-agent systems reach production.

## Use in Intrucept engagements

- Use #2, #7, #12 and #13 as reference scenarios when scoping AI agent tests (see `claude/assessment-checklists-and-ai-agent-testing-method.md`, groups SUP, IDP, IPI, RCE).
- Minimum checks derived from these cases: third-party AI OAuth grants; secrets inside agent flows and logs; agent config file integrity (CLAUDE.md, mcp.json, rules files); CI agents reading untrusted input; exposed agent platforms and their patch level; MCP/skill pinning and provenance.

## Notes on sources

- Vendor research blogs (Koi, Sysdig, Wiz, StepSecurity, Unit 42) are first-hand. Victim-company bulletins (AWS, Cline, Vercel, Salesloft) are primary.
- Counts (malicious skills, downloads, victims) differ between sources and change over time. Check the latest source before you quote them.
- Items marked "(check)" need confirmation of the exact URL or identifier.
