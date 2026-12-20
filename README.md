## Study Roadmap and Checklist

My roadmap follows the order of a public cybersecurity career-track syllabus. I rewrote the topics in my own words. I learn the theory step by step with an AI tutor, then practise with free labs, and I write my own notes for every module.

> Free-tier details change over time. Check each platform before you start. Never test on a real target unless it is in the scope of a bug bounty program or you have permission.

**How to use:** tick `[x]` when the module is done: theory, quiz, lab, and note.

---

### Section 1: Foundations (do this first)

- [ ] **M0** Python for security automation, intro videos. *Free: YouTube, Python docs*
- [ ] **M1** CIA triad, asset / threat / vulnerability / risk, cyber law and ethics, how LLMs and AI agents work, lab setup (Kali + Docker). *Free: HTB Academy "Learning Process" and "Setting Up", Gandalf by Lakera*
- [ ] **M2** Linux and Bash: filesystem, permissions, users, network commands, first scripts. *Free: TryHackMe Linux Fundamentals (check), OverTheWire Bandit*
- [ ] **M3** Programming logic and Python basics. *Free: TryHackMe Python Basics (check), Python docs*
- [ ] **M4** Networking: OSI and TCP/IP, ports, DNS, DHCP, ARP, NAT, IPv4, subnetting, CIDR. *Free: HTB Academy "Introduction to Networking", TryHackMe networking rooms (check), a subnet calculator*
- [ ] **M5** How a network and its systems work together, packet analysis. *Free: Wireshark, tcpdump, TryHackMe Wireshark: The Basics (check)*

### Section 2: Recon, Scanning and Automation

- [ ] **M6** Recon and OSINT, social engineering. *Free: TryHackMe OSINT and Google Dorking rooms (check)*
- [ ] **M7** Nmap scanning, vulnerability assessment, CVE and CVSS. *Free: Nmap, Metasploitable 2 (local VM), Nessus Essentials (limited free version)*
- [ ] **M8** Python for security: sockets, requests, parsing Nmap output, calling an LLM. *Free: Python, Ollama with a local model*

### Section 3: Web and API Security

- [ ] **M9** Cryptography essentials, HTTP, Burp Suite. *Free: PortSwigger Academy, Burp Community, John the Ripper*
- [ ] **M10** Web recon and OWASP Top 10. *Free: OWASP Juice Shop, PortSwigger*
- [ ] **M11** File inclusion, file upload, command injection. *Free: PortSwigger, DVWA*
- [ ] **M12** SQL injection. *Free: PortSwigger, DVWA*
- [ ] **M13** XSS, CSRF, CSP. *Free: PortSwigger, DVWA, Juice Shop*
- [ ] **M14** SSRF, XXE, business logic, authentication attacks. *Free: PortSwigger*
- [ ] **M15** Misconfiguration, SSTI, secure code review. *Free: PortSwigger, Semgrep Community Edition*
- [ ] **M16** Broken access control and IDOR. *Free: PortSwigger, Juice Shop*
- [ ] **M17** API security: REST, GraphQL, JWT, OAuth. *Free: OWASP crAPI, PortSwigger API and JWT labs*
- [ ] **M18** Self-test: a mixed quiz and one written assessment covering M9 to M17

### Section 4: AI, Mobile and Cloud Security

- [ ] **M19** LLM app security, prompt injection, agents and MCP security. *Free: PortSwigger Web LLM labs, Damn Vulnerable MCP Server, Gandalf*
- [ ] **M20** Mobile app security basics and cloud security basics. *Free: MobSF, OWASP Mobile Top 10 docs*

### Section 5: Host and Active Directory

- [ ] **M21** Host pentest, Metasploit, post-exploitation. *Free: Metasploitable 2, TryHackMe Kenobi and Steel Mountain (check)*
- [ ] **M22** Privilege escalation on Windows and Linux. *Free: TryHackMe Windows and Linux PrivEsc rooms (check)*
- [ ] **M23** Active Directory part 1: structure, enumeration, credential attacks. *Free: HTB Academy "Introduction to Active Directory", TryHackMe AD rooms (check). GOAD-Light needs about 20 GB RAM, so skip it on a 16 GB PC.*
- [ ] **M24** Active Directory part 2: lateral movement and pivoting. *Free: TryHackMe pivoting rooms (check)*

### Section 6: GRC, SOC and Forensics

- [ ] **M25** GRC: policies, risk, ISO 27001, NIST CSF, AI governance, Bangladesh cyber law. *Free: framework documents, my own risk register*
- [ ] **M26** SOC and SIEM, detection rules, threat hunting. *Free: Wazuh (open source), LetsDefend free plan, MITRE ATT&CK*
- [ ] **M27** Digital forensics and incident response. *Free: CyberDefenders free labs, Blue Team Labs Online free challenges*

### Section 7: Bug Bounty and Capstone

- [ ] **M28** Bug bounty rules and scope, recon on in-scope assets only. *Free: HackerOne, Bugcrowd, Intigriti. Read the scope first.*
- [ ] **M29** Finding and validating bugs, writing a professional report
- [ ] **M30** Self-test and a capstone report for my portfolio

---

## Note format

Every note follows the same structure:

```
# Topic
## What it is
## Why it matters for security
## Key commands / tools (table)
## Example / screenshot
## Mistakes and where I got stuck
## Remember (3 to 5 points)
## Words (English term | Bangla meaning)
```
