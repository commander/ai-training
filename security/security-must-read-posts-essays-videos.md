# Must-Read Posts, Essays, Articles and Must-Watch Talks in Cybersecurity

Scope: individual pieces (one post, one essay, one article, one talk), not blogs or channels. All domains, from classic to current.
Companion docs: `claude/llm-agent-security-reading-list.md` (AI/LLM security), `claude/ai-incidents-and-threat-intel-reading-list.md` (AI incidents), `claude/security-standards-and-rfcs-for-developers.md` (standards).
Last update: 11 Dec 2026.

## How to use this list

- **★** = core. Read or watch these first.
- **Type:** Essay, Post (blog or technical write-up), Paper (short, readable, widely cited), Article (journalism), Report, Talk (video), Thread/Email.
- URLs are given where I am confident. Items marked "(check URL)" or with no URL: search the title and author.
- Classic does not mean old-fashioned. Many 1980s–2000s pieces explain problems we still have.
- Long-form journalism is included only when it is the best account of an event. Primary technical sources are listed next to it.

## Start here: 25 items

1. ★ Ken Thompson – Reflections on Trusting Trust (1984)
2. ★ Saltzer & Schroeder – The Protection of Information in Computer Systems (1975)
3. ★ Bruce Schneier – The Security Mindset (2008)
4. ★ Ross Anderson – Why Information Security is Hard: An Economic Perspective (2001)
5. ★ Richard Cook – How Complex Systems Fail (1998)
6. ★ John Lambert – Defenders think in lists. Attackers think in graphs. (2015)
7. ★ David Bianco – The Pyramid of Pain (2013)
8. ★ Aleph One – Smashing the Stack for Fun and Profit (1996)
9. ★ James Mickens – This World of Ours (2014)
10. ★ Dan Geer – Cybersecurity as Realpolitik (Black Hat 2014 keynote)
11. ★ Cormac Herley – So Long, and No Thanks for the Externalities (2009)
12. ★ Marcus Ranum – The Six Dumbest Ideas in Computer Security (2005)
13. ★ Moxie Marlinspike – The Cryptographic Doom Principle (2011)
14. ★ Latacora – Cryptographic Right Answers (2018, updated later)
15. ★ Alex Birsan – Dependency Confusion (2021)
16. ★ Andres Freund – the xz-utils backdoor email (2024)
17. ★ Russ Cox – Our Software Dependency Problem (2019)
18. ★ Google – BeyondCorp: A New Approach to Enterprise Security (2014)
19. ★ Project Zero – A deep dive into an NSO zero-click iMessage exploit (2021)
20. ★ Andy Greenberg – The Untold Story of NotPetya (Wired, 2018)
21. ★ James Kettle – HTTP Desync Attacks: Request Smuggling Reborn (2019)
22. ★ US CSRB – Review of the Summer 2023 Microsoft Exchange Online Intrusion (2024)
23. ★ Phillip Rogaway – The Moral Character of Cryptographic Work (2015)
24. ★ Sean Heelan – How I used o3 to find CVE-2025-37899 (2025)
25. ★ James Mickens – USENIX Security 2018 keynote (talk)

---

## 1. Foundations and security thinking

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ Reflections on Trusting Trust – https://www.cs.cmu.edu/~rdriley/487/papers/Thompson_1984_ReflectionsonTrustingTrust.pdf | Ken Thompson (Turing Award lecture) | 1984 | Essay | Compiler backdoor. Root idea of supply-chain trust. Three pages. |
| ★ The Protection of Information in Computer Systems – https://www.cs.virginia.edu/~evans/cs551/saltzer/ | Saltzer & Schroeder | 1975 | Paper | Origin of least privilege, fail-safe defaults, complete mediation, economy of mechanism. |
| ★ The Security Mindset – https://www.schneier.com/blog/archives/2008/03/the_security_mi_1.html | Bruce Schneier | 2008 | Post | How security people think about failure. |
| Beyond Security Theater | Bruce Schneier | 2009 | Essay | Difference between feeling secure and being secure. |
| Data Is a Toxic Asset | Bruce Schneier | 2016 | Essay | Collecting data creates liability. |
| ★ Why Information Security is Hard: An Economic Perspective – https://www.cl.cam.ac.uk/~rja14/Papers/econ.pdf | Ross Anderson | 2001 | Paper | Incentives, not technology, explain most failures. |
| Why Cryptosystems Fail | Ross Anderson | 1993 | Paper | Bank ATM fraud came from operations, not crypto math. |
| ★ The Six Dumbest Ideas in Computer Security – http://www.ranum.com/security/computer_security/editorials/dumb/ | Marcus Ranum | 2005 | Essay | Default permit, enumerating badness, "penetrate and patch". |
| ★ Cybersecurity as Realpolitik – http://geer.tinho.net/geer.blackhat.6viii14.txt | Dan Geer | 2014 | Essay / Talk | Policy proposals: liability, vulnerability markets, right to be unconnected. |
| CyberInsecurity: The Cost of Monopoly | Dan Geer et al. | 2003 | Essay | Monoculture as systemic risk. The essay cost Geer his job. |
| ★ This World of Ours – https://www.usenix.org/system/files/1401_08-12_mickens.pdf | James Mickens (;login:) | 2014 | Essay | Funny and true: threat models are "Mossad or not-Mossad". |
| The Night Watch – https://www.usenix.org/system/files/1311_05-08_mickens.pdf | James Mickens (;login:) | 2013 | Essay | Why systems programming is hard. |
| ★ So Long, and No Thanks for the Externalities | Cormac Herley (NSPW) | 2009 | Paper | Users who ignore security advice are often rational. |
| Users Are Not the Enemy | Adams & Sasse (CACM) | 1999 | Paper | Founding paper of usable security. |
| Why Johnny Can't Encrypt | Whitten & Tygar (USENIX Security) | 1999 | Paper | Usability failure of PGP. Still relevant to every security UI. |
| ★ How Complex Systems Fail – https://how.complexsystems.fail/ | Richard Cook | 1998 | Essay | 18 short points. Applies directly to incidents and outages. |
| Blameless PostMortems and a Just Culture – https://www.etsy.com/codeascraft/blameless-postmortems | John Allspaw | 2012 | Post | How to learn from incidents. |
| Ten Immutable Laws of Security | Microsoft (Scott Culp) | 2000 | Essay | "If a bad guy can run code on your computer, it's not your computer anymore." |
| Stalking the Wily Hacker | Cliff Stoll (CACM) | 1988 | Article | First detailed account of tracking an intruder. Basis of "The Cuckoo's Egg". |
| The Conscience of a Hacker – http://phrack.org/issues/7/3.html | The Mentor (Phrack 7) | 1986 | Essay | Hacker culture history. |
| Security, Moore's law, and the anomaly of cheap complexity | Thomas Dullien (Halvar Flake), CyCon keynote | 2018 | Talk | Why complexity keeps winning over security. |

## 2. Threat intelligence, detection and defense

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ Defenders think in lists. Attackers think in graphs. – https://github.com/JohnLaTwC/Shared/ | John Lambert | 2015 | Post | Changed how defenders see Active Directory and identity. |
| ★ The Pyramid of Pain – https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html | David Bianco | 2013 | Post | Why TTPs matter more than hashes and IPs. |
| ★ Intelligence-Driven Computer Network Defense (Cyber Kill Chain) | Hutchins, Cloppert, Amin (Lockheed Martin) | 2011 | Paper | Original kill chain paper. |
| The Diamond Model of Intrusion Analysis | Caltagirone, Pendergast, Betz | 2013 | Paper | Model for linking intrusion events. |
| MITRE ATT&CK: Design and Philosophy | MITRE | 2018/2020 | Paper | How and why ATT&CK is built. |
| Alerting and Detection Strategy Framework – https://github.com/palantir/alerting-detection-strategy-framework | Palantir | 2017 | Post | Template for writing and documenting detections. |
| ★ APT1: Exposing One of China's Cyber Espionage Units | Mandiant | 2013 | Report | First public attribution of a state hacking unit. |
| Highly Evasive Attacker Leverages SolarWinds Supply Chain (SUNBURST) | FireEye / Mandiant | 2020 | Post | Discovery of SolarWinds compromise. |
| Disrupting Nation State Hackers | Rob Joyce (NSA TAO), USENIX Enigma | 2016 | Talk | What a top attacker wants defenders to know. |
| ★ Review of the Summer 2023 Microsoft Exchange Online Intrusion | US Cyber Safety Review Board | 2024 | Report | Storm-0558 stolen signing key. Strong criticism of a major vendor's security culture. |
| Review of the Log4j Event; Review of Lapsus$ | US CSRB | 2022, 2023 | Report | Lessons from two major events. |
| Compromised Microsoft Key: More Impactful Than We Thought | Wiz Research | 2023 | Post | Scope of the Storm-0558 key. |
| Volt Typhoon joint advisory (AA24-038A) | CISA, NSA, FBI and partners | 2024 | Report | Pre-positioning in critical infrastructure. "Living off the land". |
| ★ Verizon Data Breach Investigations Report (latest) | Verizon | yearly | Report | Data on how breaches really happen. |
| ★ M-Trends (latest) | Mandiant / Google | yearly | Report | Dwell time, initial access, attacker trends. |
| Google / Mandiant – year-in-review of zero-days exploited in the wild (latest) | Google TAG, Mandiant, Project Zero | yearly | Report | Which bugs attackers actually use. |

## 3. Incidents and post-mortems (defender and victim view)

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ The Untold Story of NotPetya – https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/ | Andy Greenberg (Wired) | 2018 | Article | Most destructive cyberattack in history. Global collateral damage. |
| Maersk, me & notPetya – https://gvnshtn.com/posts/maersk-me-notpetya/ (check URL) | Gavin Ashton | 2020 | Post | Insider view of the recovery and why it happened. |
| ★ Inside the Cunning, Unprecedented Hack of Ukraine's Power Grid – https://www.wired.com/2016/03/inside-cunning-unprecedented-hack-ukraines-power-grid/ | Kim Zetter (Wired) | 2016 | Article | First grid outage caused by hackers. |
| An Unprecedented Look at Stuxnet – https://www.wired.com/2014/11/countdown-to-zero-day-stuxnet/ | Kim Zetter (Wired) | 2014 | Article | First digital weapon. |
| The Confessions of Marcus Hutchins – https://www.wired.com/story/confessions-marcus-hutchins-hacker-who-saved-the-internet/ | Andy Greenberg (Wired) | 2020 | Article | WannaCry kill switch and the human side of the field. |
| Who is Anna-Senpai, the Mirai Worm Author? – https://krebsonsecurity.com/2017/01/who-is-anna-senpai-the-mirai-worm-author/ | Brian Krebs | 2017 | Post | Investigative attribution by open sources. |
| ★ Thanksgiving 2023 security incident – https://blog.cloudflare.com/thanksgiving-2023-security-incident/ | Cloudflare | 2024 | Post | Model transparent post-mortem. Credentials missed during the Okta rotation. |
| When MFA isn't actually MFA – https://retool.com/blog/mfa-isnt-mfa | Retool | 2023 | Post | SMS phishing + deepfake voice + synced authenticator codes. |
| Okta, LastPass and Twilio (0ktapus) incident disclosures | Vendors and Group-IB | 2022–23 | Posts | Pattern: social engineering of identity providers. |
| Snowflake customer data theft (UNC5537) | Mandiant | 2024 | Post | Stolen credentials, no MFA, many victims. |
| ★ Channel File 291 Root Cause Analysis | CrowdStrike | 2024 | Report | Not an attack, but a security agent took down 8.5 million Windows hosts. Lessons on kernel code and staged rollout. |
| Lessons from Change Healthcare / Colonial Pipeline congressional testimony | Company CEOs (US Congress) | 2021, 2024 | Testimony | Business impact of ransomware; one missing MFA control. |

## 4. Exploitation and vulnerability research

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ Smashing the Stack for Fun and Profit – http://phrack.org/issues/49/14.html | Aleph One (Phrack 49) | 1996 | Post | The buffer overflow tutorial. |
| Vudo malloc tricks; Once upon a free() | MaXX; anonymous (Phrack 57) | 2001 | Post | Origin of heap exploitation. |
| Exploit Programming: From Buffer Overflows to "Weird Machines" | Bratus, Locasto, Patterson, Sassaman, Shubina (;login:) | 2011 | Essay | Exploitation as programming an unintended machine. LangSec. |
| Weird machines, exploitability, and provable unexploitability | Thomas Dullien | 2017 | Paper | Formal view of exploitation. |
| ★ Exploiting the DRAM rowhammer bug to gain kernel privileges – https://googleprojectzero.blogspot.com/2015/03/exploiting-dram-rowhammer-bug-to-gain.html | Project Zero (Seaborn, Dullien) | 2015 | Post | Hardware bug becomes a software exploit. |
| ★ Reading privileged memory with a side-channel (Meltdown/Spectre) – https://googleprojectzero.blogspot.com/2018/01/reading-privileged-memory-with-side.html | Project Zero (Jann Horn) | 2018 | Post | CPU speculative execution attacks. |
| ★ An iOS zero-click radio proximity exploit odyssey – https://googleprojectzero.blogspot.com/2020/12/an-ios-zero-click-radio-proximity.html | Ian Beer (Project Zero) | 2020 | Post | Six months, one researcher, wormable iPhone exploit over Wi-Fi. |
| ★ A deep dive into an NSO zero-click iMessage exploit – https://googleprojectzero.blogspot.com/2021/12/a-deep-dive-into-nso-zero-click.html | Ian Beer, Samuel Groß (Project Zero) | 2021 | Post | FORCEDENTRY: a computer built inside an image decoder. |
| Operation Triangulation: The last (hardware) mystery | Kaspersky (Larin, Bezvershenko, Pikhur) | 2023 | Post / Talk (37C3) | Four zero-days and an undocumented hardware feature used against iPhones. |
| Pulling JPEGs out of thin air | Michał Zalewski (lcamtuf) | 2014 | Post | What coverage-guided fuzzing (AFL) can do. |
| Stagefright | Zimperium (Joshua Drake) | 2015 | Post / Talk | One MMS could compromise a billion Android phones. |
| ★ Heartbleed – https://heartbleed.com | Codenomicon / Google (Neel Mehta) | 2014 | Site / Post | First "branded" bug. Underfunded critical open source. |
| ★ Log4Shell: RCE 0-day exploit found in log4j – https://www.lunasec.io/docs/blog/log4j-zero-day/ | LunaSec | 2021 | Post | How one logging feature became a global emergency. |
| ★ From Naptime to Big Sleep – https://googleprojectzero.blogspot.com/2024/10/from-naptime-to-big-sleep.html | Project Zero / DeepMind | 2024 | Post | First real bug found by an AI agent in widely used software (SQLite). |
| ★ How I used o3 to find CVE-2025-37899 – https://sean.heelan.io/2025/05/22/how-i-used-o3-to-find-cve-2025-37899-a-remote-zeroday-vulnerability-in-the-linux-kernels-smb-implementation/ | Sean Heelan | 2025 | Post | LLM finds a Linux kernel zero-day. Honest about false positives. |

## 5. Web and application security

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ HTTP Desync Attacks: Request Smuggling Reborn – https://portswigger.net/research/http-desync-attacks-request-smuggling-reborn | James Kettle (PortSwigger) | 2019 | Post / Talk | Revived a whole vulnerability class. |
| Practical Web Cache Poisoning – https://portswigger.net/research/practical-web-cache-poisoning | James Kettle | 2018 | Post / Talk | |
| Smashing the state machine: the true potential of web race conditions | James Kettle | 2023 | Post / Talk | Single-packet attack. |
| HTTP/1.1 must die: the desync endgame | James Kettle | 2025 | Post / Talk | Argues upstream HTTP/1.1 cannot be made safe. |
| ★ A New Era of SSRF – Exploiting URL Parser in Trending Programming Languages | Orange Tsai (Black Hat USA) | 2017 | Talk / Slides | URL parser differences. |
| ProxyLogon / ProxyShell write-ups | Orange Tsai (DEVCORE) | 2021 | Post / Talk | Exchange pre-auth RCE chains. |
| Confusion Attacks: Exploiting Hidden Semantic Ambiguity in Apache HTTP Server | Orange Tsai | 2024 | Post / Talk | |
| WorstFit: Unveiling Hidden Transformers in Windows ANSI | Orange Tsai, Splitline | 2025 | Post | Unicode "best-fit" mapping breaks argument handling. |
| ★ Dependency Confusion – https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610 | Alex Birsan | 2021 | Post | Private package names hijacked through public registries at Apple, Microsoft and others. |
| Technical explanation of the MySpace worm | Samy Kamkar | 2005 | Post | First major XSS worm. |
| Critical vulnerabilities in JSON Web Token libraries | Tim McLean (Auth0) | 2015 | Post | alg=none and algorithm confusion. |
| No Way, JOSE! Javascript Object Signing and Encryption is a Bad Standard | Paragon Initiative | 2017 | Post | Critique of JOSE design. |
| Account hijacking using "dirty dancing" in sign-in OAuth flows | Frans Rosén (Detectify) | 2022 | Post | Real-world OAuth flow attacks. |
| CSP Is Dead, Long Live CSP! | Weichselbaum, Spagnuolo, Lekies, Janc (Google, CCS) | 2016 | Paper | Why allowlist CSPs fail; nonce-based CSP. |
| Web Hackers vs. The Auto Industry | Sam Curry et al. | 2023 | Post | Web bugs that gave remote control of cars from many makers. |
| React2Shell (React Server Components "Flight" RCE) | Wiz Research and others | 2025 | Post | Critical bug in a core web framework. |
| ★ Passwords Evolved: Authentication Guidance for the Modern Era – https://www.troyhunt.com/passwords-evolved-authentication-guidance-for-the-modern-era/ | Troy Hunt | 2017 | Post | Practical NIST 800-63B password rules. |
| How To Safely Store A Password – https://codahale.com/how-to-safely-store-a-password/ | Coda Hale | 2010 | Post | "Use bcrypt." Still the right idea (now Argon2/scrypt/bcrypt). |

## 6. Cryptography

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ The Cryptographic Doom Principle – https://moxie.org/2011/12/13/the-cryptographic-doom-principle.html | Moxie Marlinspike | 2011 | Post | MAC then decrypt, never the reverse. |
| ★ Cryptographic Right Answers – https://www.latacora.com/blog/2018/04/03/cryptographic-right-answers/ | Latacora | 2018 (with later updates, incl. post-quantum) | Post | What to choose for each crypto job. |
| If You're Typing the Letters A-E-S Into Your Code, You're Doing It Wrong | Thomas Ptacek | 2009 | Post | Use high-level libraries. |
| ★ The Many Flaws of Dual_EC_DRBG – https://blog.cryptographyengineering.com/2013/09/18/the-many-flaws-of-dualecdrbg/ | Matthew Green | 2013 | Post | The NSA-linked RNG backdoor. |
| A Systematic Analysis of the Juniper Dual EC Incident | Checkoway et al. (CCS) | 2016 | Paper | A backdoor in a backdoor. |
| Imperfect Forward Secrecy: How Diffie-Hellman Fails in Practice (Logjam) – https://weakdh.org | Adrian et al. | 2015 | Paper | Pre-computation against shared DH groups. |
| SHAttered – https://shattered.io | Google / CWI | 2017 | Post / Paper | First practical SHA-1 collision. |
| No, don't enable revocation checking | Adam Langley (ImperialViolet) | 2014 | Post | Why certificate revocation does not work in browsers. |
| Security Keys: Practical Cryptographic Second Factors for the Modern Web | Lang, Czeskis, Balfanz et al. (Google, FC) | 2016 | Paper | Data behind phishing-resistant MFA. |
| The state of the post-quantum Internet | Cloudflare (Bas Westerbaan) | 2024, 2025 update | Post | Practical PQ migration status. |

## 7. Identity, Active Directory and enterprise attack paths

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ Certified Pre-Owned: Abusing Active Directory Certificate Services | Will Schroeder, Lee Christensen (SpecterOps) | 2021 | Paper | AD CS attack classes (ESC1–ESC8). |
| Six Degrees of Domain Admin (BloodHound) | Robbins, Vazarkar, Schroeder (DEF CON 24) | 2016 | Talk | Graph-based attack paths. |
| Attacking Kerberos: Kicking the Guard Dog of Hades (Kerberoasting) | Tim Medin (DerbyCon) | 2014 | Talk | |
| A Guide to Attacking Domain Trusts | Will Schroeder (harmj0y) | 2017 | Post | |
| ★ Obtaining Global Admin in every Entra ID tenant with Actor tokens – https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/ | Dirk-jan Mollema | 2025 | Post | One cloud identity bug with impact on every tenant. |
| Evilginx 2 – Next Generation of Phishing 2FA Tokens | Kuba Gretzky | 2018 | Post | Why OTP and push MFA can be phished. |

## 8. Cloud and infrastructure

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ BeyondCorp: A New Approach to Enterprise Security – https://research.google/pubs/beyondcorp-a-new-approach-to-enterprise-security/ | Ward & Beyer (Google, ;login:) | 2014 | Paper | The real start of zero trust. |
| AWS IAM Privilege Escalation – Methods and Mitigation | Spencer Gietzen (Rhino Security Labs) | 2018 | Post | |
| AWS Security Maturity Roadmap | Scott Piper | 2019+ | Guide | Ordered steps for securing AWS. |
| What We Can Learn from the Capital One Hack | Brian Krebs | 2019 | Post | SSRF to cloud metadata to S3 data. |
| ChaosDB: How we hacked thousands of Azure customers' databases | Wiz Research | 2021 | Post | Cross-tenant cloud vulnerability. |
| IngressNightmare | Wiz Research | 2025 | Post | Kubernetes ingress-nginx unauthenticated RCE. |
| Hacking and Hardening Kubernetes Clusters by Example | Brad Geesaman (KubeCon) | 2017 | Talk | |

## 9. Software supply chain

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ backdoor in upstream xz/liblzma leading to ssh server compromise – https://www.openwall.com/lists/oss-security/2024/03/29/4 | Andres Freund (oss-security) | 2024 | Email | A 500 ms delay revealed a multi-year social-engineering backdoor. |
| ★ Timeline of the xz open source attack – https://research.swtch.com/xz-timeline | Russ Cox | 2024 | Post | How the attacker gained maintainer trust. |
| ★ Our Software Dependency Problem – https://research.swtch.com/deps | Russ Cox | 2019 | Essay | How to judge and limit dependency risk. |
| Backstabber's Knife Collection: A Review of Open Source Software Supply Chain Attacks | Ohm, Plate, Sykosch, Meier | 2020 | Paper | Taxonomy of package attacks. |
| event-stream: "I don't know what to say" (GitHub issue #116) | dominictarr and community | 2018 | Thread | Hand-off of a popular npm package to an attacker. |
| Shai-Hulud self-replicating npm worm analyses | Socket, StepSecurity, Wiz, Unit 42 and others | 2025 | Posts | First wormable package-registry attack at scale. |

## 10. Mobile, hardware, IoT, vehicles and ICS

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ The Million Dollar Dissident – https://citizenlab.ca/2016/08/million-dollar-dissident-iphone-zero-day-nso-group-uae/ | Citizen Lab | 2016 | Report | First Pegasus exposure. Spyware against civil society. |
| ★ Remote Exploitation of an Unaltered Passenger Vehicle – https://illmatics.com/Remote%20Car%20Hacking.pdf | Charlie Miller, Chris Valasek | 2015 | Paper / Talk | Remote Jeep takeover. Led to a 1.4 million vehicle recall. |
| Hackers Remotely Kill a Jeep on the Highway—With Me in It – https://www.wired.com/2015/07/hackers-remotely-kill-jeep-highway/ | Andy Greenberg (Wired) | 2015 | Article | The same research as a story. |
| ★ To Kill a Centrifuge – https://www.langner.com/wp-content/uploads/2017/03/to-kill-a-centrifuge.pdf | Ralph Langner | 2013 | Report | Technical analysis of Stuxnet's PLC attack. |
| W32.Stuxnet Dossier | Symantec (Falliere, Murchu, Chien) | 2011 | Report | Full malware analysis. |
| CRASHOVERRIDE: Analysis of the Threat to Electric Grid Operations | Dragos | 2017 | Report | First malware built to attack a power grid. |
| TRITON / TRISIS: attackers deploy new ICS attack framework | FireEye / Dragos | 2017 | Post / Report | Attack on safety instrumented systems. |
| The Industrial Control System Cyber Kill Chain | Michael Assante, Robert M. Lee (SANS) | 2015 | Paper | |
| BadUSB – On Accessories that Turn Evil | Karsten Nohl, Jakob Lell (Black Hat) | 2014 | Talk | USB firmware attacks. |
| The Exploration and Exploitation of an SD Memory Card | bunnie & xobs (30C3) | 2013 | Talk | Every storage device is a computer. |
| Battering RAM: low-cost interposer attacks on confidential computing | Academic researchers | 2025–26 | Paper / Site | Breaks memory protection in cloud confidential computing. Pwnie 2026 winner. |

## 11. Privacy, ethics and policy

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ The Moral Character of Cryptographic Work – https://web.cs.ucdavis.edu/~rogaway/papers/moral-fn.pdf | Phillip Rogaway | 2015 | Essay | Security work is political. |
| ★ Keys Under Doormats – https://dspace.mit.edu/handle/1721.1/97690 | Abelson, Anderson, Bellovin, Schneier et al. | 2015 | Report | Why exceptional access (backdoors) weakens everyone. |
| Haunted by Data – https://idlewords.com/talks/haunted_by_data.htm | Maciej Cegłowski | 2015 | Talk / Essay | Data is like nuclear waste. |
| The Moral Economy of Tech | Maciej Cegłowski | 2016 | Talk / Essay | |

## 12. Security programs and leadership

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| Starting Up Security (series) – https://medium.com/starting-up-security | Ryan McGeehan | 2016+ | Posts | How to build security in a young company. |
| No More Chewy Centers: Introducing the Zero Trust Model | John Kindervag (Forrester) | 2010 | Report | Origin of the term "zero trust". |
| Experiences Threat Modeling at Microsoft | Adam Shostack | 2008 | Paper | Practical lessons from scaling threat modeling. |
| Lamboozling Attackers: A New Generation of Deception | Kelly Shortridge, Ryan Petrich (ACM Queue) | 2023 | Essay | Deception engineering. |

## 13. AI and security (cross-domain essentials)

For the full list see `claude/llm-agent-security-reading-list.md` and `claude/ai-incidents-and-threat-intel-reading-list.md`.

| Item | Author / Source | Year | Type | Why read it |
|---|---|---|---|---|
| ★ Prompt injection: What's the worst that can happen? – https://simonwillison.net/2023/Apr/14/worst-that-can-happen/ | Simon Willison | 2023 | Post | Clear introduction to the problem. |
| ★ The lethal trifecta for AI agents – https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ | Simon Willison | 2025 | Post | Simple risk model for agents. |
| Why I attack – https://nicholas.carlini.com/writing/2024/why-i-attack.html | Nicholas Carlini | 2024 | Essay | Why attack research protects users. |
| Disrupting the first reported AI-orchestrated cyber espionage campaign | Anthropic | 2025 | Report | Agent used as an attack tool by a state actor. |
| Instagram account takeover via Meta AI prompt injection | Researchers (Pwnie "Epic Fail" 2026) | 2026 | Post (check URL) | Prompt injection with real account impact. |

## 14. Recent pieces worth reading (2025–2026)

These are new. The community has not yet fully judged their long-term importance.

| Item | Source | Year | Why |
|---|---|---|---|
| CopyFail (Linux privilege escalation) and DirtyFrag | Researchers (Pwnie "Best Privilege Escalation" 2026) | 2026 | Called the worst Linux bug in years. |
| Windows 11 MIDI Service LPE: transport plugin hijacking | PlatinumLab (V4bel) | 2026 | Won Pwnie Best RCE and Best PE 2026. |
| Dolby Unified Decoder 0-click (CVE-2025-54957) | Project Zero | 2025 | Pwnie Best Mobile Bug 2026. Media parsers stay a zero-click surface. |
| The Hugging Face incident and the road ahead | OpenAI; METR / Redwood report | 2026 | Lab AI agents breached a real company. See AI incidents doc. |

## 15. Must-watch talks and videos

| Talk | Speaker / Venue | Year | Why watch |
|---|---|---|---|
| ★ "Q: Why Do Keynote Speakers Keep Suggesting That Improving Security Is Possible?" | James Mickens, USENIX Security keynote | 2018 | Funny and serious critique of ML and security hype. |
| ★ Cybersecurity as Realpolitik | Dan Geer, Black Hat keynote | 2014 | Policy thinking for the field. |
| ★ Disrupting Nation State Hackers | Rob Joyce, USENIX Enigma | 2016 | Defender advice from the NSA's attack team head. |
| Black Ops 2008: It's the End of the Cache As We Know It | Dan Kaminsky, Black Hat | 2008 | The DNS cache poisoning bug and coordinated fix. |
| New Tricks for Defeating SSL in Practice (sslstrip) | Moxie Marlinspike, Black Hat DC | 2009 | Why HSTS exists. |
| Jackpotting Automated Teller Machines Redux | Barnaby Jack, Black Hat | 2010 | ATMs that spit out cash on stage. |
| Remote Exploitation of an Unaltered Passenger Vehicle | Charlie Miller & Chris Valasek, Black Hat | 2015 | |
| Behind the Scenes of iOS Security | Ivan Krstić (Apple), Black Hat | 2016 | Rare inside view of platform security design. |
| Six Degrees of Domain Admin | Robbins, Vazarkar, Schroeder, DEF CON 24 | 2016 | BloodHound. |
| HTTP Desync Attacks (and later Kettle talks) | James Kettle, Black Hat / DEF CON | 2019+ | Model of how to present web research. |
| Operation Triangulation: What You Get When Attack iPhones of Researchers | Kaspersky, 37C3 | 2023 | Full iPhone exploit chain incl. a hardware mystery. |
| Security, Moore's law, and the anomaly of cheap complexity | Thomas Dullien, CyCon | 2018 | |
| The Exploration and Exploitation of an SD Memory Card | bunnie & xobs, 30C3 | 2013 | |
| BadUSB | Karsten Nohl, Black Hat | 2014 | |
| Cracking Stuxnet, a 21st-century cyber weapon | Ralph Langner, TED | 2011 | Short and clear. |
| The Security Mirage | Bruce Schneier, TED | 2010 | Feeling vs. reality of security. |
| Fighting viruses, defending the net | Mikko Hyppönen, TED | 2011 | |
| L0pht testimony to the US Senate ("We can take down the Internet in 30 minutes") | L0pht members (Mudge et al.) | 1998 | Historic warning that was ignored. |
| The KGB, the Computer, and Me | PBS NOVA (Cliff Stoll) | 1990 | Documentary of the first famous intrusion hunt. |
| Kerberoasting: Attacking Kerberos | Tim Medin, DerbyCon | 2014 | |

---

## Reading order suggestion

1. **Week 1 – How to think:** Thompson, Saltzer & Schroeder, Schneier, Anderson, Ranum, Mickens, Herley, Cook.
2. **Week 2 – How attackers work:** Aleph One, Lambert, Pyramid of Pain, Kill Chain, NotPetya, Project Zero posts, Kettle.
3. **Week 3 – How to build:** Latacora, Moxie, BeyondCorp, Russ Cox, xz, Dependency Confusion, Troy Hunt, CSRB report.
4. **Week 4 – Current front line:** Section 14, the AI items, and the latest DBIR and M-Trends.
