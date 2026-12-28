# Cybersecurity Fundamentals – Reading and Watch List by Level and Role

Scope: the fundamentals of cybersecurity from beginner to expert, for all main roles. Books, free texts, classic papers, talks and video series. AI security is out of scope here (see the AI docs listed below).
Companion docs: `claude/cybersecurity-study-plan.md` (5-day plan and certifications), `claude/security-must-read-posts-essays-videos.md` (essays and posts), `claude/free-courses-cybersecurity-ai-security-cti.md` (courses), `claude/security-standards-and-rfcs-for-developers.md` (standards), `claude/hardest-problems-in-cybersecurity.md` (roles and problems).
Last update: 27 Dec 2026.

## How to use this list

- **Levels:**
  - **L1 Beginner** – no security background
  - **L2 Intermediate** – working in the role 0–2 years
  - **L3 Advanced** – 3–7 years, leads work
  - **L4 Expert** – deep specialist, researcher or senior leader
- **Types:** Book · Free (free text or site) · Paper · Video · Talk · Lab
- **★** = read or watch first at that level.
- **(check)** = check for a newer edition before you buy.
- Do Part A first. Then select one or two role tracks in Part B. Use Part C (classic papers) and Part D (talks) across all levels.
- Older books are listed only when the principles are still valid. Where a book is dated, the note says so and gives a newer alternative.

---

## Part A – Common core for every role

### L1 Beginner

| Item | Type | Why |
|---|---|---|
| ★ Jason Andress – *Foundations of Cybersecurity*, 2nd ed. (No Starch, May 2026) | Book | Current, plain introduction. New edition adds AI security, SOC and governance chapters. |
| ★ CyBOK v1.1 – Introduction and knowledge-area map – https://www.cybok.org | Free | Map of the 21 knowledge areas of the field. |
| ★ Professor Messer – CompTIA Security+ (SY0-701) course – https://www.professormesser.com | Video | Free, complete vocabulary course. |
| ★ Harvard CS50 Introduction to Cybersecurity | Video | Free; accounts, data, systems, software, privacy. |
| Julia Evans – networking zines ("Networking! ACK!", "How DNS Works") | Book | Short, clear networking basics. |
| Jon Erickson's first chapters or *Linux Basics for Hackers*, 2nd ed. (No Starch, 2025) | Book | Linux and shell skills that every role needs. |
| NIST CSF 2.0 quick start guides – https://www.nist.gov/cyberframework | Free | How organizations organize security work. |
| MITRE ATT&CK "Getting Started" – https://attack.mitre.org | Free | Common language for attacker behavior. |
| OWASP Top 10:2025 – https://owasp.org/Top10/2025/ | Free | Common web application risks. |
| TryHackMe "Pre Security" and "Cyber Security 101" paths | Lab | Guided hands-on start. |
| Darknet Diaries podcast | Audio | Real incidents told as stories. |

### L2 Intermediate

| Item | Type | Why |
|---|---|---|
| ★ Berkeley CS 161 textbook – https://textbook.cs161.org | Free | Memory safety, crypto, web and network security in one clear text. |
| ★ Ross Anderson – *Security Engineering*, 3rd ed. (2020) – many chapters free – https://www.cl.cam.ac.uk/~rja14/book.html | Book | The reference text for the whole field. Read part I first. |
| ★ W. Richard Stevens / Kevin Fall – *TCP/IP Illustrated, Vol. 1*, 2nd ed. | Book | Deep protocol knowledge used by every technical role. |
| Chris Sanders – *Practical Packet Analysis*, 3rd ed. | Book | Wireshark and packet-level thinking. |
| Jean-Philippe Aumasson – *Serious Cryptography*, 2nd ed. (2024) | Book | Practical modern cryptography without heavy math. |
| Google – *Building Secure and Reliable Systems* (free) – https://sre.google/books/ | Free | Security and reliability as one engineering practice. |
| PortSwigger Web Security Academy – https://portswigger.net/web-security | Lab | Best free web security labs. |
| MIT 6.858 / 6.5660 Computer Systems Security lectures | Video | Threat model thinking: policy, threat model, mechanism. |
| Verizon DBIR (latest), executive summary | Report | How real breaches start. |

### L3 Advanced

| Item | Type | Why |
|---|---|---|
| ★ Adam Shostack – *Threat Modeling: Designing for Security* (2014; 2nd ed. due Feb 2027) | Book | Core design-review skill for every senior role. |
| ★ Loren Kohnfelder – *Designing Secure Software* (2021) | Book | Secure design patterns and anti-patterns. |
| Mark Dowd, John McDonald, Justin Schuh – *The Art of Software Security Assessment* (2006) | Book | Still the deepest book on finding bugs by code review. |
| Douglas Hubbard & Richard Seiersen – *How to Measure Anything in Cybersecurity Risk*, 2nd ed. (2023) | Book | Quantitative risk; useful for all senior staff. |
| Evan Gilman et al. – *Zero Trust Networks*, 2nd ed. (2024) | Book | Modern architecture model. |
| NIST SP 800-207, 800-61r3, 800-53r5 (skim) | Free | Standard vocabulary for architecture, IR and controls. |

### L4 Expert

| Item | Type | Why |
|---|---|---|
| ★ The classic papers in Part C | Paper | Original ideas that the field still uses. |
| CyBOK full knowledge-area documents | Free | Academic depth in each area. |
| Proceedings of IEEE S&P, USENIX Security, CCS, NDSS (best papers each year) | Paper | Where new fundamentals appear first. |
| Dan Geer – collected essays and speeches – http://geer.tinho.net | Free | Strategy and systemic risk thinking. |

---

## Part B – Role tracks

Each track lists items in level order (L1 → L4).

### B1. SOC analyst and detection engineer

| Level | Item | Type |
|---|---|---|
| L1 | ★ Professor Messer Security+ section 4 (Security Operations) | Video |
| L1 | LetsDefend / Blue Team Labs Online free tiers | Lab |
| L2 | ★ Richard Bejtlich – *The Practice of Network Security Monitoring* (2013) | Book |
| L2 | Chris Sanders & Jason Smith – *Applied Network Security Monitoring* (2013) | Book |
| L2 | Sigma rules project and documentation – https://github.com/SigmaHQ/sigma | Free |
| L2 | The DFIR Report – full intrusion case studies – https://thedfirreport.com | Free |
| L3 | ★ Palantir – Alerting and Detection Strategy (ADS) framework (blog + GitHub) | Free |
| L3 | Jared Atkinson (SpecterOps) – "Capability Abstraction" and "On Detection" blog series | Free |
| L3 | Brotherston, Bollinger, Enright – *Crafting the InfoSec Playbook* (2015) | Book |
| L3 | Elastic – Detection Engineering Behavior Maturity Model (DEBMM) | Free |
| L4 | Florian Roth – blog posts on detection quality and Sigma design | Free |
| L4 | MITRE CTID – Summiting the Pyramid project | Free |

### B2. Incident response and digital forensics (DFIR)

| Level | Item | Type |
|---|---|---|
| L1 | ★ NIST SP 800-61r3 (Incident Response, 2025) – summary | Free |
| L1 | 13Cubed YouTube channel (Richard Davis) – "Introduction to …" videos | Video |
| L2 | ★ Steve Anson – *Applied Incident Response* (2020) | Book |
| L2 | SANS DFIR posters and cheat sheets (Windows Forensic Analysis, Hunt Evil) | Free |
| L2 | Harlan Carvey – *Investigating Windows Systems* (2018) | Book |
| L3 | ★ Michael Hale Ligh et al. – *The Art of Memory Forensics* (2014) | Book |
| L3 | Brian Carrier – *File System Forensic Analysis* (2005) | Book |
| L3 | Scott Roberts & Rebekah Brown – *Intelligence-Driven Incident Response*, 2nd ed. (2023) | Book |
| L4 | Pavel Yosifovich et al. – *Windows Internals*, 7th ed., Parts 1 and 2 | Book |
| L4 | SANS DFIR Summit talks (YouTube) | Talk |

### B3. Cyber threat intelligence (CTI)

| Level | Item | Type |
|---|---|---|
| L1 | ★ MITRE ATT&CK Defender – ATT&CK for CTI | Video |
| L1 | Lockheed Martin – *Intelligence-Driven Computer Network Defense* (Hutchins, Cloppert, Amin, 2011) | Paper |
| L2 | ★ Caltagirone, Pendergast, Betz – *The Diamond Model of Intrusion Analysis* (2013) | Paper |
| L2 | ★ Richards J. Heuer Jr. – *Psychology of Intelligence Analysis* (CIA, free) | Free |
| L2 | Scott Roberts & Rebekah Brown – *Intelligence-Driven Incident Response*, 2nd ed. | Book |
| L3 | Heuer & Pherson – *Structured Analytic Techniques for Intelligence Analysis*, 3rd ed. | Book |
| L3 | Thomas Rid & Ben Buchanan – "Attributing Cyber Attacks" (J. Strategic Studies, 2015) | Paper |
| L3 | Katie Nickels – blog posts and SANS talks on CTI analysis and requirements | Free |
| L4 | Mandiant APT1 report (2013) and later landmark reports (read for method) | Report |
| L4 | FIRST CTI SIG material; MISP and STIX 2.1 specifications | Free |

### B4. Threat hunting

| Level | Item | Type |
|---|---|---|
| L2 | ★ Splunk SURGe – PEAK Threat Hunting Framework (2023) | Free |
| L2 | Sqrrl – "A Framework for Cyber Threat Hunting" (whitepaper) | Free |
| L3 | Valentina Costa-Gazcón – *Practical Threat Intelligence and Data-Driven Threat Hunting* (2021) | Book |
| L3 | David Bianco – "The Pyramid of Pain" (blog, 2013) | Free |
| L4 | ThreatHunter-Playbook (Roberto Rodriguez) – https://github.com/OTRF | Free |

### B5. Penetration tester and red team

| Level | Item | Type |
|---|---|---|
| L1 | ★ Georgia Weidman – *Penetration Testing* (2014) (check for newer alternatives; principles valid) | Book |
| L1 | TryHackMe "Jr Penetration Tester" path; Hack The Box Starting Point | Lab |
| L2 | ★ IppSec YouTube walkthroughs of HTB machines | Video |
| L2 | Justin Seitz & Tim Arnold – *Black Hat Python*, 2nd ed. (2021) | Book |
| L2 | HackTricks – https://book.hacktricks.wiki | Free |
| L2 | *Network Security Assessment*, 3rd ed. (Chris McNab, 2016) | Book |
| L3 | ★ Joe Vest & James Tubberville – *Red Team Development and Operations* (2020) | Book |
| L3 | Matt Hand – *Evading EDR* (No Starch, 2023) | Book |
| L3 | Active Directory attack material: SpecterOps blog, "BloodHound" papers, harmj0y posts | Free |
| L3 | *Adversary Emulation with MITRE ATT&CK* (O'Reilly, 2025) | Book |
| L4 | SpecterOps and Outflank research blogs | Free |
| L4 | Black Hat / DEF CON offensive talks (see Part D) | Talk |

### B6. Application security, web and API

| Level | Item | Type |
|---|---|---|
| L1 | ★ PortSwigger Web Security Academy (Apprentice labs) | Lab |
| L1 | Tanya Janca – *Alice and Bob Learn Application Security* (2020) | Book |
| L2 | ★ Andrew Hoffman – *Web Application Security*, 2nd ed. (O'Reilly, 2024) | Book |
| L2 | OWASP Cheat Sheet Series; OWASP ASVS 5.0 | Free |
| L2 | Corey Ball – *Hacking APIs* (No Starch, 2022) | Book |
| L2 | Vickie Li – *Bug Bounty Bootcamp* (2021) | Book |
| L3 | Michal Zalewski – *The Tangled Web* (2011) – browser security model; dated in details, strong in principles | Book |
| L3 | Neil Madden – *API Security in Action* (2020) | Book |
| L3 | Dan Bergh Johnsson et al. – *Secure by Design* (Manning, 2019) | Book |
| L3 | PortSwigger Research – yearly "Top 10 web hacking techniques" | Free |
| L4 | James Kettle – research papers and talks (request smuggling, cache poisoning, race conditions) | Talk |
| L4 | *The Art of Software Security Assessment* (see Part A) | Book |

Note: *The Web Application Hacker's Handbook* (2011) is dated; the authors now point to the PortSwigger Academy.

### B7. Vulnerability research and exploit development

| Level | Item | Type |
|---|---|---|
| L2 | ★ Jon Erickson – *Hacking: The Art of Exploitation*, 2nd ed. (2008) | Book |
| L2 | ★ pwn.college (ASU) dojos | Lab |
| L2 | LiveOverflow YouTube – binary exploitation series | Video |
| L3 | Chris Anley et al. – *The Shellcoder's Handbook*, 2nd ed. (2007) – older, still useful for concepts | Book |
| L3 | Corelan exploit-writing tutorials (free) | Free |
| L3 | Andreas Zeller et al. – *The Fuzzing Book* (free) – https://www.fuzzingbook.org | Free |
| L3 | Tobias Klein – *A Bug Hunter's Diary* (2011) | Book |
| L4 | Google Project Zero blog – root-cause analyses | Free |
| L4 | Enrico Perla & Massimiliano Oldani – *A Guide to Kernel Exploitation* (2010) | Book |
| L4 | OpenSecurityTraining2 – vulnerabilities and exploitation courses | Video |

### B8. Malware analysis and reverse engineering

| Level | Item | Type |
|---|---|---|
| L2 | ★ Michael Sikorski & Andrew Honig – *Practical Malware Analysis* (2012) – still the standard start | Book |
| L2 | OALabs YouTube; Malware Unicorn RE101/102 workshops | Video |
| L2 | Chris Eagle & Kara Nance – *The Ghidra Book*, 2nd ed. (2023) | Book |
| L3 | Dennis Andriesse – *Practical Binary Analysis* (2018) | Book |
| L3 | Kyle Cucci – *Evasive Malware* (No Starch, 2024) | Book |
| L3 | Patrick Wardle – *The Art of Mac Malware*, Vol. 1 (free online) | Free |
| L4 | Bruce Dang et al. – *Practical Reverse Engineering* (2014) | Book |
| L4 | *Windows Internals*, 7th ed. | Book |

### B9. Network security

| Level | Item | Type |
|---|---|---|
| L1 | Julia Evans networking zines; Professor Messer Network+ | Video |
| L2 | ★ *TCP/IP Illustrated, Vol. 1*, 2nd ed. | Book |
| L2 | *Practical Packet Analysis*, 3rd ed. | Book |
| L3 | James Forshaw – *Attacking Network Protocols* (2017) | Book |
| L3 | *The Practice of Network Security Monitoring* (see B1) | Book |
| L4 | Dan Kaminsky DNS talk (Black Hat 2008) and BGP hijacking papers | Talk |

### B10. Cloud and container security

| Level | Item | Type |
|---|---|---|
| L1 | Provider fundamentals: AWS Skill Builder security, Microsoft Learn SC-900, Google Cloud Skills Boost | Video |
| L2 | ★ Chris Dotson – *Practical Cloud Security*, 2nd ed. (2023) | Book |
| L2 | Hacking the Cloud – https://hackingthe.cloud | Free |
| L2 | Liz Rice – *Container Security* (check for 2nd ed.) | Book |
| L3 | Andrew Martin & Michael Hausenblas – *Hacking Kubernetes* (2021) | Book |
| L3 | Rhino Security Labs and Datadog Security Labs blogs (AWS privilege escalation) | Free |
| L3 | CIS Benchmarks for AWS, Azure, GCP and Kubernetes | Free |
| L4 | Scott Piper – "AWS Security Maturity Roadmap" and fwd:cloudsec talks | Talk |

### B11. Identity and access management (IAM)

| Level | Item | Type |
|---|---|---|
| L1 | NIST SP 800-63-4 overview (digital identity, 2025) | Free |
| L2 | ★ Yvonne Wilson & Abhishek Hingnikar – *Solving Identity Management in Modern Applications*, 2nd ed. (2022) | Book |
| L2 | Justin Richer & Antonio Sanso – *OAuth 2 in Action* (2017) + RFC 9700 (OAuth security BCP) | Book |
| L3 | Morey Haber & Darran Rolls – *Identity Attack Vectors*, 2nd ed. (2024) | Book |
| L3 | Active Directory tiering / Microsoft Enterprise Access Model | Free |
| L4 | Standards track: see `claude/security-standards-and-rfcs-for-developers.md` | Free |

### B12. Cryptography

| Level | Item | Type |
|---|---|---|
| L2 | ★ *Serious Cryptography*, 2nd ed. (2024) | Book |
| L2 | ★ Dan Boneh – Cryptography I (Coursera, free audit) | Video |
| L2 | David Wong – *Real-World Cryptography* (2021) | Book |
| L3 | Ferguson, Schneier, Kohno – *Cryptography Engineering* (2010) | Book |
| L3 | Cryptopals challenges – https://cryptopals.com | Lab |
| L4 | Boneh & Shoup – *A Graduate Course in Applied Cryptography* (free) | Free |
| L4 | NIST FIPS 203/204/205 (post-quantum) and migration guidance | Free |

### B13. Security architecture and engineering

| Level | Item | Type |
|---|---|---|
| L2 | ★ *Building Secure and Reliable Systems* (Google, free) | Free |
| L2 | *Designing Secure Software* (Kohnfelder) | Book |
| L3 | ★ *Security Engineering*, 3rd ed. (Anderson) – read in full | Book |
| L3 | *Threat Modeling* (Shostack) | Book |
| L3 | *Zero Trust Networks*, 2nd ed. | Book |
| L3 | SABSA white paper; Open Security Architecture patterns | Free |
| L4 | Saltzer & Schroeder (1975), Lampson (1971, 2004) – see Part C | Paper |

### B14. DevSecOps and software supply chain

| Level | Item | Type |
|---|---|---|
| L2 | ★ SLSA – https://slsa.dev ; OpenSSF Scorecard; Sigstore docs | Free |
| L2 | Julien Vehent – *Securing DevOps* (2018) | Book |
| L3 | NIST SSDF (SP 800-218) | Free |
| L3 | GitHub Security Lab – "Keeping your GitHub Actions and workflows secure" series | Free |
| L4 | Ken Thompson – "Reflections on Trusting Trust" (Part C) | Paper |
| L4 | See `claude/secure-sdlc-tools-and-ai-coding-agent-security.md` | Free |

### B15. OT / ICS security

| Level | Item | Type |
|---|---|---|
| L1 | ★ Ralph Langner – "Cracking Stuxnet" (TED, 2011) | Talk |
| L2 | ★ SANS – "The ICS Cyber Kill Chain" (Assante & Lee, 2015) | Free |
| L2 | SANS – "The Five ICS Cybersecurity Critical Controls" (Lee & Conway, 2022) | Free |
| L2 | Eric Knapp & Joel Langill – *Industrial Network Security*, 2nd ed. (2014) | Book |
| L3 | INL – *Countering Cyber Sabotage* (Consequence-driven, Cyber-informed Engineering, 2021) | Book |
| L3 | ISA/IEC 62443 overview | Standard |
| L4 | Kim Zetter – *Countdown to Zero Day* (Stuxnet, 2014) | Book |
| L4 | Dragos year-in-review reports | Report |

### B16. Mobile, embedded, IoT and hardware

| Level | Item | Type |
|---|---|---|
| L2 | ★ OWASP MASTG and MASVS (mobile) – free | Free |
| L2 | Fotios Chantzis et al. – *Practical IoT Hacking* (2021) | Book |
| L3 | Jasper van Woudenberg & Colin O'Flynn – *The Hardware Hacking Handbook* (2021) | Book |
| L3 | Craig Smith – *The Car Hacker's Handbook* (2016) | Book |
| L3 | Nikolay Elenkov – *Android Security Internals* (2014) – dated, still useful for architecture | Book |
| L4 | Charlie Miller & Chris Valasek – Jeep remote hack (Black Hat 2015) | Talk |
| L4 | OpenSecurityTraining2 firmware and UEFI courses | Video |

### B17. Governance, risk and compliance (GRC) and audit

| Level | Item | Type |
|---|---|---|
| L1 | ★ NIST CSF 2.0; CIS Controls v8.1 | Free |
| L2 | ISO/IEC 27001:2022 and 27002:2022 (overview guides) | Standard |
| L2 | Jack Freund & Jack Jones – *Measuring and Managing Information Risk: A FAIR Approach* (2014) | Book |
| L3 | ★ *How to Measure Anything in Cybersecurity Risk*, 2nd ed. | Book |
| L3 | NIST SP 800-30 (risk assessment) and 800-37 (RMF) | Free |
| L4 | Ross Anderson & Tyler Moore – "The Economics of Information Security" (Science, 2006) | Paper |

### B18. Privacy engineering

| Level | Item | Type |
|---|---|---|
| L1 | India DPDP Act 2023 and Rules; GDPR overview | Free |
| L2 | ★ LINDDUN privacy threat modeling – https://linddun.org | Free |
| L2 | Nishant Bhajaria – *Data Privacy: A Runbook for Engineers* (Manning, 2022) | Book |
| L3 | Daniel Solove – *Understanding Privacy* (2008) | Book |
| L3 | Helen Nissenbaum – "Privacy as Contextual Integrity" (2004) | Paper |
| L4 | Cynthia Dwork & Aaron Roth – *The Algorithmic Foundations of Differential Privacy* (free) | Free |

### B19. Human factors, social engineering and awareness

| Level | Item | Type |
|---|---|---|
| L1 | ★ Kevin Mitnick – *Ghost in the Wires* (2011) | Book |
| L2 | Christopher Hadnagy – *Social Engineering: The Science of Human Hacking*, 2nd ed. (2018) | Book |
| L3 | ★ Whitten & Tygar – "Why Johnny Can't Encrypt" (1999) | Paper |
| L3 | Cormac Herley – "So Long, and No Thanks for the Externalities" (2009) | Paper |
| L4 | Angela Sasse – "Users Are Not the Enemy" (Adams & Sasse, 1999) | Paper |

### B20. Security leadership (manager, CISO)

| Level | Item | Type |
|---|---|---|
| L2 | Helen Patton – *Navigating the Cybersecurity Career Path* (2021) | Book |
| L3 | ★ Rick Howard – *Cybersecurity First Principles* (2023) | Book |
| L3 | Marcus Carey & Jennifer Jin – *Tribe of Hackers: Security Leaders* (2020) | Book |
| L3 | Phil Venables – blog (philvenables.com), esp. posts on security programs and board reporting | Free |
| L4 | Dan Geer – "Cybersecurity as Realpolitik" (Black Hat 2014 keynote) | Talk |
| L4 | NIST CSF 2.0 "Govern" function; SEC and CERT-In incident reporting rules | Free |

### B21. AI security (pointer)

Covered in other docs: `claude/llm-agent-security-reading-list.md`, `claude/agentic-attacks-threat-models-defenses.md`, `claude/ai-security-must-read-posts-essays-talks.md`, `claude/real-world-attacks-on-agentic-ai-systems.md`.

---

## Part C – Classic papers (L3–L4, all roles)

| Paper | Year | Why it matters |
|---|---|---|
| ★ Saltzer & Schroeder – "The Protection of Information in Computer Systems" | 1975 | The design principles: least privilege, fail-safe defaults, complete mediation, and others. |
| Butler Lampson – "Protection" | 1971 | Access matrix model. |
| Butler Lampson – "Computer Security in the Real World" | 2004 | Gold standard: authentication, authorization, audit. |
| Bell & LaPadula; Biba; Clark & Wilson | 1973–1987 | Formal confidentiality and integrity models. |
| Diffie & Hellman – "New Directions in Cryptography" | 1976 | Public-key cryptography. |
| Rivest, Shamir, Adleman – RSA | 1978 | |
| Needham & Schroeder; Lowe's attack on Needham-Schroeder | 1978 / 1995 | Protocol design and why it is hard. |
| ★ Ken Thompson – "Reflections on Trusting Trust" | 1984 | Supply-chain trust at its root. |
| Fred Cohen – "Computer Viruses: Theory and Experiments" | 1984 | |
| Eugene Spafford – "The Internet Worm Program: An Analysis" | 1988 | First major internet incident. |
| Clifford Stoll – "Stalking the Wily Hacker" (CACM) | 1988 | First documented intrusion investigation (see also *The Cuckoo's Egg*). |
| Ross Anderson – "Why Cryptosystems Fail" | 1993 | Real failures come from implementation and operations. |
| ★ Aleph One – "Smashing the Stack for Fun and Profit" (Phrack 49) | 1996 | Memory corruption made public. |
| Kocher – "Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS…" | 1996 | Side channels. |
| Whitten & Tygar – "Why Johnny Can't Encrypt" | 1999 | Usable security. |
| Shacham – "The Geometry of Innocent Flesh on the Bone" (ROP) | 2007 | Return-oriented programming. |
| Hutchins, Cloppert, Amin – Kill Chain paper | 2011 | Intrusion analysis model. |
| Anderson & Moore – "The Economics of Information Security" | 2006 | Why incentives decide security outcomes. |
| Szekeres et al. – "SoK: Eternal War in Memory" | 2013 | Memory-safety attacks and defenses. |
| Kocher et al. – Spectre; Lipp et al. – Meltdown | 2018 | Microarchitectural attacks. |
| James Mickens – "This World of Ours" (USENIX ;login:) | 2014 | Threat models explained with humor. |

---

## Part D – Watch list

### Video series (free)

| Series | Level | Roles |
|---|---|---|
| ★ Professor Messer – Security+, Network+, A+ | L1 | All |
| Harvard CS50 Cybersecurity | L1 | All |
| ★ MIT 6.858 Computer Systems Security (OCW) | L2–L3 | Engineers, architects |
| Computerphile (security episodes) | L1–L2 | All |
| John Hammond | L1–L2 | Offense, malware |
| ★ IppSec | L2–L3 | Pentest |
| LiveOverflow | L2–L3 | Exploitation, web |
| 13Cubed | L2–L3 | DFIR |
| OALabs | L2–L4 | Malware RE |
| Black Hills InfoSec webcasts | L1–L3 | SOC, pentest |
| SANS Summit recordings (DFIR, CTI, ICS, Cloud) | L2–L4 | Role-specific |

### Landmark talks

| Talk | Year | Why |
|---|---|---|
| ★ Ralph Langner – "Cracking Stuxnet" (TED) | 2011 | Cyber-physical attacks explained simply. |
| Dan Kaminsky – DNS cache poisoning (Black Hat) | 2008 | Coordinated disclosure at internet scale. |
| Barnaby Jack – "Jackpotting Automated Teller Machines" (Black Hat) | 2010 | Hardware and embedded attack thinking. |
| ★ Dan Geer – "Cybersecurity as Realpolitik" (Black Hat keynote) | 2014 | Policy and strategy. |
| Charlie Miller & Chris Valasek – "Remote Exploitation of an Unaltered Passenger Vehicle" | 2015 | Automotive security. |
| ★ Rob Joyce (NSA TAO) – "Disrupting Nation State Hackers" (USENIX Enigma) | 2016 | What actually stops advanced attackers. |
| James Mickens – USENIX Security keynote "Q: Why Do Keynote Speakers Keep Suggesting That Improving Security Is Possible?" | 2018 | ML and security, with sharp humor. |
| James Kettle – "HTTP Desync Attacks" (Black Hat) | 2019 | Modern web research method. |
| Matt Graeber / Jared Atkinson – detection engineering talks (SpecterOps) | 2018–2024 | Detection thinking. |
| David Weston – "The End of Rare" (Black Hat keynote) | 2026 | How cheap offense changes defense. |

---

## Part E – Narrative books (context for all roles)

| Book | Topic |
|---|---|
| Clifford Stoll – *The Cuckoo's Egg* (1989) | First intrusion investigation. |
| Kim Zetter – *Countdown to Zero Day* (2014) | Stuxnet. |
| Andy Greenberg – *Sandworm* (2019) | Russian GRU attacks on Ukraine, NotPetya. |
| Andy Greenberg – *Tracers in the Dark* (2022) | Cryptocurrency tracing. |
| Nicole Perlroth – *This Is How They Tell Me the World Ends* (2021) | The zero-day market. |
| Fred Kaplan – *Dark Territory* (2016) | History of US cyber policy. |
| Scott Shapiro – *Fancy Bear Goes Phishing* (2023) | Five famous hacks explained; good on fundamentals. |
| Kevin Poulsen – *Kingpin* (2011) | Carding crime. |
| Ben Buchanan – *The Hacker and the State* (2020) | Nation-state operations. |

---

## Suggested paths

**Any new joiner (first 3 months):** Part A L1 → Part A L2 (CS 161 textbook, Anderson part I) → one role track to L2.

**Technical specialist (1–3 years):** Part A L2–L3 → two role tracks (one main, one neighbor, for example B1 + B2, B5 + B6, B10 + B11) → Part C papers for your area.

**Expert (3+ years):** role track L4 items → Part C in full → conference proceedings and the landmark talks → write and teach.

**Consultant at Intrucept:** Part A to L3 → B5 or B6 (offense) plus B17 (GRC) and B13 (architecture), because client work needs both the attack view and the risk view.

## Notes

- Editions change. Check the publisher page before you buy (marked "(check)").
- Many older books are listed on purpose: protocols, memory corruption, forensics and risk methods change slowly. Where details are dated, use the newer free resource in the same row or track.
