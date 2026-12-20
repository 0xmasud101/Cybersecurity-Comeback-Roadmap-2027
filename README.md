# Cybersecurity Comeback Roadmap 2027

A free-first roadmap for people who studied cybersecurity before, took a long break, and want to come back in a structured way. It also works for beginners who want a clear order of what to learn and practise, from the foundations to penetration testing and certification preparation.

Last verified: December 2026. Platforms change their plans, prices and free rooms often. Check each item before you start.

> Legal and ethical rule: practise only on your own lab, on training platforms, or on bug bounty targets that are in scope. Never test a system you do not have permission to test.

---

## How to use this roadmap

1. **Test yourself first.** Before each stage, take a short quiz on the topic (you can use any AI tutor). Skim what you still know. Study what you got wrong.
2. **Follow the loop:** Learn, Practice, Document, Review.
3. **Write your own notes.** Short, in your own words, with commands, screenshots of your own output, and the mistakes you made. Keep them in a Git repository.
4. **Keep it small and steady.** 25 to 60 minutes every day is better than one long session a month.
5. **Move on only when you can explain it** without looking at the notes.

Status tags used below: `[Free]`, `[Paid]`, `[Free tier]` (limited), `[Verify]` (check before you rely on it).

Rough timeline for part-time study: 6 to 9 months from foundations to a first practical certification. Your pace will differ.

---

## Stage 0: Setup and habits

- Accounts: GitHub, TryHackMe, PortSwigger Web Security Academy, Hack The Box Academy.
- Lab: a hypervisor (VirtualBox or VMware), a Kali Linux VM, snapshots before every lab.
- Hardware tip: 16 GB RAM is enough for Kali and one or two small VMs. Big Active Directory labs need 20 GB RAM or more, so use browser or cloud labs for AD if you have less.
- Notes: one repository, one folder per topic, one template for every note.
- Done when: your lab boots, you have snapshots, and your first note is on GitHub.

## Stage 1: Foundations

Topics:
- Security concepts: CIA triad, risk, threat, vulnerability, defense in depth, least privilege.
- Linux and Bash: filesystem, permissions, users and sudo, processes, network commands, pipes, first scripts.
- Networking: OSI and TCP/IP, TCP vs UDP, ports, DNS, DHCP, ARP, NAT, IPv4, subnetting and CIDR.
- Windows basics and the command line.
- Web basics: HTTP requests and responses, cookies and sessions.
- Python basics for automation.

Practice:
- HTB Academy: Information Security Foundations path `[Free]` `[Verify]`.
- TryHackMe: Linux, networking and web fundamentals rooms `[Free tier]` `[Verify which are free]`.
- OverTheWire Bandit `[Free]` for Linux command-line practice.
- Wireshark and tcpdump on your own traffic `[Free]`.

Done when: you can explain what happens from typing a URL to seeing the page, and you can solve a subnetting problem on paper.

## Stage 2: Tools and methodology

Topics:
- The 5 stages of an engagement: recon, scanning, gaining access, escalation, reporting.
- Passive recon: OSINT, Google dorking, subdomain discovery, identifying web technologies.
- Burp Suite: proxy, repeater, intruder, target.
- Nmap: host discovery, scan types, service and version detection, NSE scripts.
- Enumeration: HTTP and HTTPS, SMB, SSH.
- Vulnerability analysis: researching versions and CVEs, Nessus.
- Exploitation basics: reverse vs bind shells, staged vs non-staged payloads, Metasploit, manual exploitation, brute-force and credential attacks.

Practice:
- Your own VMs: Metasploitable 2, Kioptrix Level 1 (VulnHub) `[Free]`.
- TCM Security PEH capstone VMs (Academy, Dev, BlackPearl) `[Verify availability]`.
- Nessus Essentials `[Free tier]`.

Done when: you can scan a lab host, enumerate its services, find a vulnerability, exploit it, and write a one-page report.

## Stage 3: Web application security

Topics:
- OWASP Top 10 (latest edition).
- Injection (SQL, command), XSS, CSRF, SSRF, XXE, SSTI, file inclusion and upload, path traversal.
- Authentication and session flaws, business logic, access control and IDOR.
- API security: REST, GraphQL, JWT, OAuth.
- Secure code review basics.

Practice:
- PortSwigger Web Security Academy `[Free]` (main resource).
- OWASP Juice Shop, DVWA, crAPI `[Free]`, run locally.
- Semgrep Community Edition `[Free]` for code review.

Done when: you have solved the apprentice and practitioner labs for the main vulnerability classes and written a note for each.

## Stage 4: Practice machines (beginner)

CTF-style rooms and boxes. Do them in order of difficulty and write a short write-up for each, without spoilers.

- TryHackMe web and CMS rooms: Bolt, Blog, ColddBox: Easy, Ignite, SQHell, Basic Pentesting, Kenobi, Easy Peasy, Agent Sudo, RootMe, Brooklyn Nine-Nine, Skynet, Startup, GamingServer. `[Verify free status of each]`
- TryHackMe Windows rooms: Blue, Ice, Blaster, Steel Mountain, Relevant. `[Verify]`
- VulnHub boxes: ICA 1, DC-1, Hack Me Please 1, Symfonos 1. `[Free]`

Done when: you can finish an easy machine without a walkthrough, using your own methodology checklist.

## Stage 5: Privilege escalation and pivoting

Topics:
- Linux: SUID, sudo rights, cron, capabilities, writable files, enumeration scripts.
- Windows: service misconfigurations, token privileges, saved credentials, scheduled tasks.
- Pivoting and tunneling basics.

Practice:
- TryHackMe Linux PrivEsc and Linux Privilege Escalation rooms, Windows PrivEsc room `[Verify]`.
- TryHackMe Wreath (a small network to pivot through) and VulnNet: Internal `[Verify]`.
- HTB Academy privilege escalation modules `[Verify tier and cost]`.

Done when: you can go from a low-privilege shell to admin or root on a lab machine and explain why it worked.

## Stage 6: Active Directory (labs only)

Many certifications beyond the entry level test Active Directory. For every attack below, also learn the detection and the hardening.

Topics:
- AD components, physical and logical.
- Building a small lab (only if your hardware allows), or using hosted labs.
- Initial attacks: LLMNR and NBT-NS poisoning, SMB relay, IPv6 DNS attacks with mitm6, passback attacks.
- Post-compromise enumeration: PowerView, BloodHound.
- Credential attacks: pass-the-hash, pass-the-password, secretsdump, cracking NTLM hashes.
- Token impersonation, Kerberoasting, GPP and URL-file attacks.
- Mimikatz and golden ticket concepts.

Practice:
- HTB Academy: Introduction to Active Directory `[Verify]`.
- TryHackMe Active Directory rooms `[Verify]`.
- GOAD (Game of Active Directory) `[Free]`, but GOAD-Light needs about 20 GB RAM.

Done when: you can map a lab domain with BloodHound and explain two attack paths and how to defend against them.

## Stage 7: Blue Team basics for CTFs

Many CTFs and national contests include defensive challenges. Learn the basics:
- Windows event logs and Linux logs; reading and filtering them.
- Packet analysis with Wireshark.
- SIEM basics (Wazuh), alert triage, MITRE ATT&CK, Sigma rules.
- Digital forensics basics: disk and memory, timelines.

Practice:
- CyberDefenders `[Free tier]`, Blue Team Labs Online `[Free tier]`, LetsDefend Basic plan `[Free tier]`. `[Verify]`
- HTB Academy: Intro to Network Traffic Analysis, Windows Event Logs and Finding Evil `[Verify]`.

## Stage 8: Bug bounty

- Read program scope, rules, safe harbor and prohibited actions before you touch anything.
- Recon only on in-scope assets; keep an attack-surface inventory.
- Validate findings, remove false positives, assess impact with CVSS.
- Write a clear report: title, summary, affected asset, steps to reproduce, proof of concept, impact, remediation.

Practice first on PortSwigger labs and crAPI. Then start with a vulnerability disclosure program. Platforms: HackerOne, Bugcrowd, Intigriti `[Free]`.

---

## Certification preparation map

This is a guide, not a promise. Always read the current syllabus, exam format and price on the vendor's page.

| Certification | Provider | Main focus | Prepare with |
|---|---|---|---|
| eJPT | INE | Entry-level practical pentesting | Stages 1, 2, 4 |
| PT1 | TryHackMe | Junior penetration testing | Stages 1 to 5, TryHackMe Jr Penetration Tester path |
| PNPT | TCM Security | Network, web, Active Directory, report | Stages 2, 4 to 6, reporting practice |
| CPTS | Hack The Box | Penetration testing, web, AD, report | HTB Academy Penetration Tester path, Stages 3 to 6 |
| OSCP | OffSec | Advanced practical pentesting, AD | Stages 2 to 6 and many machines |
| CAPen X, CNSP | The SecOps Group | See vendor | `[Verify]` read the vendor syllabus and map it to the stages above |

Tips:
- Practise writing reports from your first lab. Reports are part of most professional exams.
- Do timed practice before an exam. Take notes during the practice as you would in the exam.
- Look for discounts (student, seasonal sales) before buying.

---

## Weekly routine template

- Mon to Thu: learn one topic, do the lab, write the note (45 to 90 minutes).
- Fri or Sat: a longer practice session (a machine or a PortSwigger lab set) and a write-up.
- Sun: review. Take a quiz on the week, update your error log, update your progress table.

## Progress tracker

Copy this table into your own repository and tick items as you finish them.

| Stage | Topic | Quiz score | Lab done | Note written |
|---|---|---|---|---|
| 0 | Setup | | | |
| 1 | Foundations | | | |
| 2 | Tools and methodology | | | |
| 3 | Web security | | | |
| 4 | Practice machines | | | |
| 5 | PrivEsc and pivoting | | | |
| 6 | Active Directory | | | |
| 7 | Blue Team basics | | | |
| 8 | Bug bounty | | | |

## Note template

```
# Topic
## What it is
## Why it matters for security
## Key commands / tools (table)
## Example / screenshot of my own output
## Mistakes and where I got stuck
## Remember (3 to 5 points)
## Words (English term | meaning in my language)
```

---

## Credits and notes

- This roadmap combines my own plan with ideas from a public Bangla beginner roadmap: [Community name and link: add here]. Their roadmap is theirs, please credit them if you use it.
- Platform names belong to their owners. This repository does not contain any paid course content.
- All write-ups here avoid spoilers for active machines.
- Found an error or an outdated link? Open an issue.
