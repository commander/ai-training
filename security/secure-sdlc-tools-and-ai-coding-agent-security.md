# Security Tools, Libraries and Repos for the Software Lifecycle (and for AI Coding Agents)

Scope: security-focused open-source tools, libraries, frameworks and GitHub projects that developers should know, organized by lifecycle phase: idea and requirements → design → development → build → test → deploy → operate → maintain.
Part 2 covers the same lifecycle for teams that develop with AI coding agents.
Related docs: `claude/security-standards-and-rfcs-for-developers.md`, `claude/threat-modeling-frameworks-resources.md`, `claude/assessment-checklists-and-ai-agent-testing-method.md`.
Last update: 14 Dec 2026.

## How to use this document

- **★** = core. Start with these.
- **OSS** = open source. **Free tier** = commercial with a usable free plan. Commercial-only tools are named only where there is no good open alternative.
- "(check status)" = the project is new, changed owner or license, or may be less active. Check before you adopt it.
- One good tool per job is better than five overlapping ones. The "minimum stack" tables at the end of each part give a starting set.
- AI coding tools change every few months. Part 2 is accurate as of Dec 2026. Review it every quarter.

---

# Part 1 – Secure lifecycle toolchain for all developers

## 1. Idea, requirements and design

| Tool / project | Type | Use |
|---|---|---|
| ★ OWASP ASVS 5.0 – https://github.com/OWASP/ASVS | Requirements | Security requirements list. Pick a level (L1–L3) at the requirements stage. |
| OWASP MASVS – https://github.com/OWASP/masvs | Requirements | Mobile security requirements. |
| OpenCRE – https://opencre.org | Requirements mapping | Links ASVS, NIST, ISO, CWE, CAPEC and others. |
| OWASP SecurityRAT | Requirements tool | Turns ASVS into per-project requirement tickets (check status). |
| ★ OWASP Threat Dragon – https://github.com/OWASP/threat-dragon | Threat modeling (OSS) | DFDs with STRIDE / LINDDUN. |
| pytm – https://github.com/OWASP/pytm | Threat model as code | Python model → diagrams and threats. |
| Threagile – https://github.com/Threagile/threagile | Threat model as code | YAML model, risk rules, runs in CI. |
| STRIDE GPT – https://github.com/mrwadams/stride-gpt | LLM-assisted threat modeling | Drafts threats; review every result by hand. |
| Microsoft Threat Modeling Tool | Threat modeling (free) | Windows only. |

## 2. Development environment and pre-commit

| Tool | Type | Use |
|---|---|---|
| ★ pre-commit – https://github.com/pre-commit/pre-commit | Hook framework | Runs secret scanners, linters and SAST before each commit. |
| ★ gitleaks – https://github.com/gitleaks/gitleaks | Secret scanning (OSS) | Fast; use in pre-commit and CI. |
| ★ TruffleHog – https://github.com/trufflesecurity/trufflehog | Secret scanning (OSS) | Verifies if found secrets are live. Good for history and org-wide scans. |
| detect-secrets (Yelp) – https://github.com/Yelp/detect-secrets | Secret scanning (OSS) | Baseline file approach for existing repos. |
| GitHub secret scanning + push protection | Platform | Blocks pushes with known token formats. |
| gitsign (Sigstore) – https://github.com/sigstore/gitsign | Commit signing | Keyless signed commits. SSH commit signing is a simpler option. |
| Dev Containers – https://containers.dev | Isolated dev environment | Reproducible, isolated environment. Also a base for sandboxing AI agents (Part 2). |
| IDE plugins: Semgrep, SonarQube for IDE (was SonarLint), CodeQL for VS Code | IDE SAST | Find issues while you type. |

## 3. Secure libraries (use these instead of writing your own)

### 3.1 Cryptography
| Library | Language | Notes |
|---|---|---|
| ★ libsodium – https://github.com/jedisct1/libsodium | C (bindings for most languages) | Easy, hard-to-misuse API. |
| ★ Google Tink – https://github.com/tink-crypto | Java, Go, C++, Python, Obj-C | Safe high-level crypto; key management integration. |
| ★ pyca/cryptography – https://github.com/pyca/cryptography | Python | Use the "recipes" layer (Fernet) where possible. |
| Go standard library `crypto/*` and `golang.org/x/crypto` | Go | Includes ML-KEM (`crypto/mlkem`) in recent Go versions. |
| rustls – https://github.com/rustls/rustls | Rust | Memory-safe TLS. |
| RustCrypto – https://github.com/RustCrypto | Rust | Pure-Rust algorithms. |
| OpenSSL 3.x / BoringSSL / AWS-LC | C | Use through high-level wrappers; AWS-LC has FIPS-validated builds. |
| Bouncy Castle – https://www.bouncycastle.org | Java, C# | Wide algorithm coverage incl. post-quantum. |
| ★ Open Quantum Safe (liboqs, oqs-provider) – https://github.com/open-quantum-safe | C, bindings | Post-quantum algorithms for testing and migration. |
| age – https://github.com/FiloSottile/age | CLI + Go library | Simple file encryption. |

### 3.2 Password hashing
- **Argon2id**: `argon2-cffi` (Python), `golang.org/x/crypto/argon2`, `argon2` crate (Rust), Spring Security `Argon2PasswordEncoder`, `node-argon2`.
- **bcrypt / scrypt** where Argon2 is not available.
- Follow the OWASP Password Storage Cheat Sheet for parameters.

### 3.3 Authentication and identity
| Project | Type | Notes |
|---|---|---|
| ★ Keycloak – https://github.com/keycloak/keycloak | Identity provider (OSS, CNCF) | OIDC, SAML, MFA, passkeys. |
| Ory (Kratos, Hydra, Keto, Oathkeeper) – https://github.com/ory | Identity components (OSS) | Hydra is an OpenID-certified OAuth2/OIDC server. |
| ZITADEL – https://github.com/zitadel/zitadel | Identity platform (OSS) | Multi-tenant. |
| authentik – https://github.com/goauthentik/authentik | IdP (OSS) | Self-hosted SSO. |
| ★ panva/jose and panva/openid-client – https://github.com/panva | JS/TS | Well-maintained JOSE and OIDC client libraries. |
| Nimbus JOSE+JWT; Spring Security / Spring Authorization Server | Java | |
| Authlib – https://github.com/lepture/authlib | Python | OAuth/OIDC/JOSE. |
| go-jose; coreos/go-oidc | Go | |
| SimpleWebAuthn – https://github.com/MasterKale/SimpleWebAuthn; py_webauthn; go-webauthn | WebAuthn / passkeys | Server-side WebAuthn libraries. |

### 3.4 Authorization (policy engines)
| Project | Model | Notes |
|---|---|---|
| ★ Open Policy Agent (OPA) – https://github.com/open-policy-agent/opa | General policy (Rego) | CNCF graduated. Kubernetes, APIs, CI. |
| ★ OpenFGA – https://github.com/openfga/openfga | ReBAC (Zanzibar) | CNCF. Fine-grained app authorization. |
| SpiceDB – https://github.com/authzed/spicedb | ReBAC (Zanzibar) | |
| Cedar – https://github.com/cedar-policy | ABAC/RBAC policy language | Formally verified; used by AWS Verified Permissions. |
| Cerbos – https://github.com/cerbos/cerbos | ABAC/RBAC | Stateless decision service. |
| Casbin – https://github.com/casbin | ACL/RBAC/ABAC library | Many languages. |

### 3.5 Input validation, output encoding, safe parsing
| Library | Use |
|---|---|
| ★ DOMPurify – https://github.com/cure53/DOMPurify | HTML sanitizing in the browser and Node. |
| nh3 (Python, Rust ammonia) | HTML sanitizing (replaces deprecated bleach). |
| OWASP Java Encoder | Context-aware output encoding for Java. |
| Zod (TS), Pydantic (Python), go-playground/validator (Go), Jakarta Bean Validation (Java) | Schema validation at trust boundaries. |
| defusedxml (Python) | Safe XML parsing (no XXE). |
| Framework defaults: React/Angular/Vue escaping, Django/Rails/Spring CSRF, ORM parameter binding | Use them; do not disable them. |

### 3.6 Secrets management
| Project | Notes |
|---|---|
| ★ HashiCorp Vault / OpenBao (OSS fork, Linux Foundation) – https://github.com/openbao/openbao | Dynamic secrets, PKI, encryption as a service. Vault license is BSL; OpenBao is MPL. |
| SOPS – https://github.com/getsops/sops | Encrypted secrets in Git (CNCF). |
| External Secrets Operator – https://github.com/external-secrets/external-secrets | Sync cloud secret managers into Kubernetes. |
| Infisical – https://github.com/Infisical/infisical | Open-source secrets platform. |
| Cloud secret managers (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager) | Default choice on one cloud. |

## 4. Static analysis (SAST) and code quality

| Tool | Languages | Notes |
|---|---|---|
| ★ Semgrep CE – https://github.com/semgrep/semgrep | 30+ | Fast pattern rules; easy custom rules. Rule license changed in 2024. |
| Opengrep – https://github.com/opengrep/opengrep | 30+ | Community fork of Semgrep (2025) after the license change (check status). |
| ★ CodeQL – https://github.com/github/codeql | Major languages | Deep dataflow/taint analysis. Free for public repos; paid for private (GitHub Advanced Security). |
| SonarQube Community Build | Many | Quality + security rules. |
| Bandit (Python), gosec (Go), Brakeman (Rails), SpotBugs + Find Security Bugs (Java), eslint-plugin-security (JS), PHPStan/Psalm taint (PHP), cargo clippy (Rust) | Language-specific | Fast, low setup. |
| Clang Static Analyzer, clang-tidy, Cppcheck, Infer (Meta) | C/C++ | |
| ShellCheck – https://github.com/koalaman/shellcheck | Shell | Shell scripts cause many CI bugs. |
| hadolint – https://github.com/hadolint/hadolint | Dockerfile | |
| ★ zizmor – https://github.com/zizmorcore/zizmor | GitHub Actions | Finds template injection, dangerous triggers, excessive permissions. |
| actionlint – https://github.com/rhysd/actionlint | GitHub Actions | Syntax and some security checks. |

## 5. Dependencies, SCA and SBOM

| Tool | Type | Notes |
|---|---|---|
| ★ OSV-Scanner – https://github.com/google/osv-scanner | SCA | Uses OSV.dev; supports many lock files; guided remediation. |
| ★ Trivy – https://github.com/aquasecurity/trivy | SCA + container + IaC + SBOM | One tool for many jobs. |
| Grype + Syft – https://github.com/anchore | Vulnerability scan + SBOM generation | |
| cdxgen – https://github.com/CycloneDX/cdxgen | CycloneDX SBOM | Wide language support. |
| OWASP Dependency-Check | SCA (Java focus) | |
| Language tools: `npm audit`, `pip-audit`, `cargo audit`, ★ `govulncheck` (call-graph reachability), `bundler-audit`, `dotnet list package --vulnerable` | SCA | Built into ecosystems. |
| ★ Renovate – https://github.com/renovatebot/renovate / Dependabot | Dependency updates | Supports minimum release age, grouping, auto-merge rules. |
| GuardDog (Datadog) – https://github.com/DataDog/guarddog | Malicious package detection | Heuristics for npm, PyPI, Go. |
| Aikido SafeChain – https://github.com/AikidoSec/safe-chain | Install-time malware guard | Wraps npm/pip installs. |
| Socket Firewall (`sfw`) | Install-time malware guard (free tier) | Blocks known-malicious packages. |
| ★ OpenSSF Scorecard – https://github.com/ossf/scorecard | Project health | Rate dependencies' security practices. |
| deps.dev – https://deps.dev | Dependency insight | Google's open-source dependency graph. |

Practical controls:
- Commit lock files; install with `npm ci` / `pip install --require-hashes` / `cargo --locked`.
- Use a **minimum release age** (e.g. 3–7 days) for new versions: pnpm `minimumReleaseAge`, Renovate `minimumReleaseAge`. Most malicious packages are removed within days.
- Use a private registry proxy (Artifactory, Nexus, Verdaccio) with scoped/private package rules (dependency confusion).

## 6. Build integrity and supply chain

| Tool | Use |
|---|---|
| ★ Sigstore cosign – https://github.com/sigstore/cosign | Sign and verify containers and blobs. |
| ★ SLSA GitHub generator – https://github.com/slsa-framework/slsa-github-generator / GitHub artifact attestations | SLSA build provenance. |
| in-toto – https://github.com/in-toto ; Witness – https://github.com/in-toto/witness | Supply-chain attestations and policy. |
| ★ StepSecurity harden-runner – https://github.com/step-security/harden-runner | Egress control and monitoring for GitHub Actions runners. |
| Chainguard Images / Wolfi; Google distroless | Minimal, low-CVE base images. |
| TUF (python-tuf, go-tuf) | Secure update metadata. |
| gittuf – https://github.com/gittuf/gittuf | Repository policy and key management (OpenSSF; check status). |
| Allstar (OpenSSF) | Enforces repo security settings across a GitHub org. |
| Reproducible builds tooling (diffoscope) | Verify builds match source. |

## 7. Testing

### 7.1 Dynamic testing (DAST) and API testing
| Tool | Notes |
|---|---|
| ★ ZAP – https://github.com/zaproxy/zaproxy | Open-source DAST; CI baseline and API scans. Now "ZAP by Checkmarx". |
| ★ Nuclei – https://github.com/projectdiscovery/nuclei | Template-based scanning; huge community template set. |
| Burp Suite (Community free; Pro paid), Caido | Manual testing proxies. |
| Schemathesis – https://github.com/schemathesis/schemathesis | Property-based API testing from OpenAPI/GraphQL schemas. |
| RESTler (Microsoft) | Stateful REST API fuzzing. |
| sqlmap, ffuf | Focused testing tools. |
| testssl.sh, SSLyze | TLS configuration testing. |

### 7.2 Fuzzing and memory-safety testing
| Tool | Notes |
|---|---|
| ★ OSS-Fuzz / ClusterFuzzLite – https://github.com/google/oss-fuzz | Continuous fuzzing; free for critical OSS; ClusterFuzzLite for your CI. |
| ★ libFuzzer, AFL++ – https://github.com/AFLplusplus/AFLplusplus | Coverage-guided fuzzing for C/C++/Rust. |
| Jazzer (Java), Atheris (Python), Go native fuzzing, cargo-fuzz (Rust) | Language fuzzers. |
| Sanitizers: ASan, UBSan, MSan, TSan | Run tests and fuzzers with them. |
| syzkaller | Kernel fuzzing. |
| Hypothesis (Python), fast-check (JS), proptest (Rust) | Property-based testing; finds edge cases. |

### 7.3 Mobile
| Tool | Notes |
|---|---|
| ★ MobSF – https://github.com/MobSF/Mobile-Security-Framework-MobSF | Static and dynamic mobile analysis. |
| Frida, objection | Runtime instrumentation. |
| jadx, apktool | Android reverse engineering. |
| OWASP MASTG test apps | Practice targets. |

## 8. Infrastructure as code, containers and cloud configuration

| Tool | Notes |
|---|---|
| ★ Checkov – https://github.com/bridgecrewio/checkov | Terraform, CloudFormation, Kubernetes, Helm, Dockerfile, GitHub Actions. |
| KICS – https://github.com/Checkmarx/kics | IaC scanning. |
| Trivy config (absorbed tfsec) | IaC scanning in the same tool as SCA. |
| ★ Conftest / OPA – https://github.com/open-policy-agent/conftest | Custom policies for any config. |
| ★ Kyverno – https://github.com/kyverno/kyverno; OPA Gatekeeper | Kubernetes admission policies. |
| Kubescape – https://github.com/kubescape/kubescape; kube-bench | Kubernetes posture (NSA/CISA, CIS). |
| ★ Prowler – https://github.com/prowler-cloud/prowler | AWS, Azure, GCP, Kubernetes, M365 posture checks. |
| ScoutSuite, Steampipe/Powerpipe, Cloud Custodian | Cloud audit and policy as code. |
| Dockle, Docker Bench for Security | Container image and host checks. |

## 9. Deploy and operate (runtime security and detection)

| Tool | Notes |
|---|---|
| ★ Falco – https://github.com/falcosecurity/falco | Runtime threat detection for containers and hosts (CNCF graduated). |
| Tetragon – https://github.com/cilium/tetragon; Tracee | eBPF runtime enforcement and tracing. |
| ★ SPIFFE / SPIRE – https://github.com/spiffe/spire | Workload identity; no static service secrets. |
| cert-manager; certbot / Let's Encrypt | Automated certificates. |
| ★ OWASP Coraza + Core Rule Set – https://github.com/corazawaf/coraza ; ModSecurity | Open-source WAF. |
| CrowdSec – https://github.com/crowdsecurity/crowdsec | Collaborative IP reputation and blocking. |
| osquery; Wazuh; Velociraptor | Endpoint visibility, SIEM/XDR, DFIR. |
| Zeek; Suricata | Network monitoring and IDS. |
| ★ Sigma – https://github.com/SigmaHQ/sigma | Portable detection rules. |
| OpenTelemetry | Standard telemetry; include security-relevant events. |
| Teleport / OpenBao SSH / cloud IAM Identity Center | Just-in-time, audited access to production. |

## 10. Maintenance and vulnerability management

| Tool | Notes |
|---|---|
| ★ OWASP Dependency-Track – https://github.com/DependencyTrack/dependency-track | SBOM-based continuous component risk monitoring. |
| ★ DefectDojo – https://github.com/DefectDojo/django-DefectDojo | Aggregate and de-duplicate findings from all scanners. |
| OSV.dev, CISA KEV, FIRST EPSS | Data for prioritization. |
| vexctl / OpenVEX – https://github.com/openvex | Publish "not affected" statements. |
| GitHub Security Advisories + private vulnerability reporting | Receive and publish advisories. |
| security.txt (RFC 9116) | Tell researchers how to report. |

## 11. Minimum security stack (Part 1)

| Phase | Minimum | Add when mature |
|---|---|---|
| Requirements / design | ASVS level chosen; Threat Dragon or pytm | Threagile in CI |
| Development | pre-commit + gitleaks; IDE Semgrep | Signed commits |
| Code | Semgrep (or Opengrep) + language linter | CodeQL deep scans |
| Dependencies | OSV-Scanner or Trivy; Renovate with minimum release age | GuardDog / SafeChain; private registry |
| Build | Lock files; pinned Actions by SHA; zizmor; harden-runner | cosign + SLSA provenance; SBOM (Syft/cdxgen) |
| Test | ZAP baseline in CI; unit tests for authz | Fuzzing (ClusterFuzzLite); Schemathesis |
| Deploy | Checkov/Trivy config; Kyverno | Falco; SPIRE |
| Operate | Central logs + Sigma rules; WAF for public apps | Tetragon; Wazuh/Velociraptor |
| Maintain | Dependency-Track; KEV/EPSS triage | DefectDojo; VEX |

---

# Part 2 – Secure lifecycle for AI coding agent users

Core principle: **treat a coding agent as a fast, helpful, but untrusted contractor.** It can be fooled by any text it reads (repo files, issues, web pages, tool output, package READMEs). Limit what it can reach, review what it produces, and never give it more credentials than the task needs.

## 12. Open standards for agent context and tools

| Standard / project | What | Security notes |
|---|---|---|
| ★ AGENTS.md – https://agents.md | Standard file with project instructions for coding agents (Linux Foundation AAIF) | Put security rules here. Protect it with CODEOWNERS; it is an injection target. |
| ★ Model Context Protocol (MCP) – https://modelcontextprotocol.io | Standard for connecting agents to tools and data (Linux Foundation AAIF) | Follow the MCP authorization spec; review every server (see §16). |
| Agent Skills (SKILL.md folders) | Packaged instructions and scripts for agents | Skills can contain scripts. Treat third-party skills as code to review (ClawHavoc showed malicious skills at scale). |
| Agent Client Protocol (ACP) | Standard between editors and coding agents | Lets one editor run several agents. |
| Agent2Agent (A2A) | Agent-to-agent protocol | Authenticate agents; treat messages as untrusted. |

## 13. Coding agents and harnesses (Dec 2026)

Choose based on: sandbox by default, permission model, audit logs, enterprise controls, and model choice.

### 13.1 Vendor agents
| Agent | Notes |
|---|---|
| Claude Code (Anthropic) | CLI, IDE and cloud. Permission rules, hooks, built-in sandboxing (open-source sandbox runtime). |
| OpenAI Codex (CLI open source, Apache-2.0) – https://github.com/openai/codex | Sandboxed by default (Seatbelt on macOS, Landlock/seccomp on Linux); approval modes. |
| GitHub Copilot (agent mode, coding agent, CLI) | Runs coding agent in GitHub Actions environments; firewall for agent egress. |
| Cursor | IDE agent; background agents. Several CVEs in 2025–26 on trust and config handling; keep updated. |
| Google Antigravity / Antigravity CLI | Google's agent tools. Reports say Antigravity CLI replaced the open-source Gemini CLI in mid-2026 (check status). |
| Amazon Kiro | Spec-driven agent IDE. |
| JetBrains Junie; Amp; Devin; Factory | Other commercial agents. |

### 13.2 Open-source agents
| Agent | Notes |
|---|---|
| ★ OpenHands – https://github.com/OpenHands/OpenHands | Autonomous agent platform; runs in Docker sandboxes; can host other agents over ACP. |
| ★ Cline – https://github.com/cline/cline | VS Code/JetBrains/CLI; human approval per step; any model. |
| OpenCode – https://github.com/sst/opencode | Terminal agent; MIT. |
| Goose – https://github.com/block/goose | Local-first agent framework; now under Linux Foundation AAIF. |
| Kilo Code, Roo Code, Continue, Qwen Code, Crush, Pi | Other active OSS agents. |
| Aider – https://github.com/Aider-AI/aider | Git-native pioneer. Reports of little development activity since mid-2026 (check status). |

## 14. Requirements and specification phase (with agents)

| Tool / practice | Use |
|---|---|
| ★ Spec-driven development: GitHub Spec Kit – https://github.com/github/spec-kit ; Kiro specs | Write requirements, design and tasks before code. Add ASVS requirements and threat model output to the spec. |
| Security rules for agents: Project CodeGuard (Cisco, open-sourced 2025, check status); OpenSSF guidance on security-focused instructions for AI code assistants (check status) | Ready-made secure coding rules to include in AGENTS.md or rules files. |
| STRIDE GPT, Threat Dragon | Threat model the feature before the agent builds it. |
| Rule of thumb | Give the agent the security requirement explicitly ("use parameterized queries", "check object ownership"). Agents follow explicit rules much better than implied ones. |

## 15. Isolation and sandboxing (development phase)

**Default: never run an autonomous agent directly on a laptop that holds SSH keys, cloud credentials and production access.**

| Option | Isolation level | Notes |
|---|---|---|
| Built-in agent sandboxes (Claude Code, Codex) | OS-level (Seatbelt, Landlock, bubblewrap) | Turn on; restrict writable paths and network hosts. |
| ★ Dev Containers – https://containers.dev | Container | Familiar; mount only the project; no host secrets. |
| Docker Sandboxes / Docker MCP Toolkit | Container (Docker) | Purpose-built for agents (check status). |
| container-use (Dagger) – https://github.com/dagger/container-use | Container per agent task | Each agent gets its own container and git branch. |
| ★ gVisor, Kata Containers, Firecracker microVMs | Strong isolation | For untrusted or long-running autonomous agents. |
| E2B, Daytona, Modal sandboxes | Hosted sandboxes | Ephemeral cloud environments for agent code execution. |
| Eclipse Foundation agent sandbox (new, 2026) | Vendor-neutral sandbox | Explicit file, credential and network access per task (check status). |

Sandbox checklist:
- [ ] Only the project directory is writable.
- [ ] No access to `~/.ssh`, `~/.aws`, `~/.config/gcloud`, browser profiles, password stores.
- [ ] Network egress limited to package registries (through a proxy) and required APIs.
- [ ] No production credentials anywhere in the environment.
- [ ] Ephemeral: destroy after the task.

## 16. Permissions, hooks and MCP control

| Tool / control | Use |
|---|---|
| Agent permission settings (allow/deny lists, approval modes) | Deny destructive commands (`rm -rf`, `git push --force`, `curl \| sh`, cloud CLI write actions). Never use "skip all permissions" modes outside a disposable sandbox. |
| Agent hooks (pre-tool-use / post-tool-use) | Run gitleaks, block edits to protected files, log every command. |
| ★ mcp-scan / Snyk agent-scan – https://github.com/invariantlabs-ai/mcp-scan | Scan MCP servers and skills for tool poisoning, rug pulls and toxic flows. |
| MCP Inspector – https://github.com/modelcontextprotocol/inspector | Inspect what an MCP server exposes. |
| MCP gateways / registries (Docker MCP Gateway, ToolHive, enterprise MCP registries) | Central allowlist, isolation and logging for MCP servers (check status of each). |
| LlamaFirewall (Meta) – https://github.com/meta-llama/PurpleLlama | Guardrails incl. agent alignment checks and CodeShield for insecure code. |
| NVIDIA NeMo Guardrails | Programmable guardrails for LLM apps. |
| Rules | Pin MCP server versions; allow only reviewed servers; give each server its own least-privilege token; no token passthrough. |

## 17. Secrets and credentials with agents

- [ ] Keep `.env` files and secrets out of the agent's readable paths; add them to agent ignore settings.
- [ ] Inject secrets at run time from a secret manager (Vault/OpenBao, 1Password CLI, cloud secret managers), not into the agent context.
- [ ] Give agents separate, short-lived, scoped tokens (fine-grained GitHub tokens, OIDC to cloud) — never a developer's personal admin token.
- [ ] Run gitleaks in agent hooks and pre-commit; AI agents often copy secrets into tests, logs and docs.
- [ ] Rotate any secret that an agent has seen in its context, if that session also read untrusted content.

## 18. Dependency safety with agents (slopsquatting)

| Tool / control | Use |
|---|---|
| ★ Lock files + "agent must not add dependencies without approval" rule | Main control. |
| ★ Aikido SafeChain; Socket Firewall (`sfw`) | Block known-malicious packages at install time. |
| GuardDog | Check new packages for malicious behavior. |
| SlopGuard (new, check status) and similar | Detect hallucinated or typo-like package names. |
| Private registry proxy + minimum release age | Agents can only install vetted, aged packages. |
| deps.dev / OpenSSF Scorecard | Check that a suggested package is real, maintained and popular. |

## 19. Quality and review of AI-written code (build and test phase)

| Tool / practice | Use |
|---|---|
| ★ SAST in every PR: Semgrep/Opengrep, CodeQL | AI code has the same bug classes as human code, at higher volume. |
| Semgrep MCP server; CodeQL in agent loop | Let the agent scan and fix its own output before the PR. |
| GitHub Copilot Autofix; other AI fix tools | Suggested fixes for SAST findings; review them. |
| AI code review bots (e.g. CodeRabbit, Claude Code security review action, Copilot code review) | Second opinion. **Do not** give review bots secrets or write tokens when they read untrusted PRs ("Comment and Control" pattern). |
| ★ Mutation testing: Stryker (JS/.NET), PIT (Java), mutmut (Python), cargo-mutants (Rust) | Checks whether AI-written tests really test anything. |
| Property-based testing (Hypothesis, fast-check) | Finds edge cases that example tests miss. |
| Coverage + required reviewers + CODEOWNERS | A human owns every merge. |
| Authorization tests | Write explicit tests for access control; agents often miss object-level checks. |

## 20. CI/CD with agents (deploy phase)

- [ ] Agents that process untrusted input (issues, PR titles, comments, fork PRs) run with **read-only** tokens and **no secrets**.
- [ ] Never run agents on `pull_request_target` or `issue_comment` triggers with secrets.
- [ ] Set `permissions:` to minimum in every workflow; pin Actions by SHA; check with **zizmor**.
- [ ] Use **harden-runner** to restrict and log egress from runners.
- [ ] Agent-created PRs go through the same SAST, SCA, tests and human review as human PRs.
- [ ] Agents cannot change CI config, CODEOWNERS, branch protection or their own instruction files without human review.

## 21. Operations and maintenance with agents

| Tool / practice | Use |
|---|---|
| Agent audit logs (prompts, commands, file edits, tool calls) | Investigate incidents; required for regulated work. |
| OpenTelemetry GenAI semantic conventions; Langfuse – https://github.com/langfuse/langfuse | Tracing and observability for agent and LLM calls. |
| ★ garak – https://github.com/NVIDIA/garak ; PyRIT – https://github.com/Azure/PyRIT ; promptfoo – https://github.com/promptfoo/promptfoo | Red-team AI features you build (see assessment doc, Part B). |
| Renovate + agent | Agents can do dependency upgrades well; keep tests and review gates. |
| Quarterly review | Re-check agent versions, permissions, MCP servers, skills and sandbox settings. |

## 22. Minimum stack for teams using AI coding agents

| Phase | Minimum |
|---|---|
| Requirements | Spec (Spec Kit/Kiro or a plain spec file) with explicit security requirements; AGENTS.md with security rules, protected by CODEOWNERS |
| Development | Agent sandbox on (built-in or dev container); no host secrets; deny-list for destructive commands; gitleaks in hooks |
| Tools | Only reviewed, pinned MCP servers and skills; mcp-scan before adding any |
| Dependencies | Lock files; approval for new dependencies; SafeChain or Socket Firewall; minimum release age |
| Build / test | Semgrep + CodeQL on every PR; mutation testing on critical modules; human review required |
| CI/CD | Read-only, secret-free agents for untrusted input; zizmor; harden-runner |
| Operate | Agent audit logs; quarterly permission review; red-team AI features with garak/PyRIT/promptfoo |

---

## Sources and further reading
- Thoughtworks Technology Radar – Sandboxed execution for coding agents (Apr 2026)
- Linux Foundation – Agentic AI Foundation (AAIF) announcement (Dec 2025): MCP, goose, AGENTS.md
- OWASP – Securing Agentic Applications Guide v2 (Nov 2026); OWASP Top 10 for Agentic Applications 2026
- Project docs: `claude/llm-agent-security-reading-list.md` §13 (coding agent attacks), `claude/ai-incidents-and-threat-intel-reading-list.md` Part D4 (coding agent incidents)
