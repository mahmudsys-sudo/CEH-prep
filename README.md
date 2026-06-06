# CEH-prep
The master-level curriculum is structured to blend offensive "Red Team" tactics (hacking and penetration testing) with defensive "Blue Team" mechanics (SOC operations and monitoring).

**Part 1: Cyber Security & Ethical Hacking (Offensive/Red Team)**
This segment aligns heavily with the industry-standard Certified Ethical Hacker (CEH) methodology, focusing on discovering vulnerabilities before malicious attackers do.
**•	Module 1: Information Gathering & Reconnaissance**
o	Footprinting, OSINT (Open Source Intelligence), and Google Dorking 
o	Network Scanning techniques using Nmap and Angry IP Scanner
o	System Enumeration (SMB, SMTP, DNS mapping)
o	Vulnerability Analysis and Threat Modeling
**•	Module 2: System Hacking & Exploitation**
o	Gaining access and bypassing Windows/Linux authentication
o	Privilege Escalation techniques
o	Maintaining access using backdoors and rootkits
o	Clearing logs and hiding tracks
**•	Module 3: Network & Infrastructure Attacks**
o	Packet Sniffing and Man-in-the-Middle (MITM) attacks via Ettercap 
o	Network poisoning and MAC spoofing
o	Denial of Service (DoS) and DDoS attack simulation
o	Evading IDSs (Intrusion Detection Systems), Firewalls, and Honeypots 
**•	Module 4: Web Application & Database Hacking **
o	Understanding the OWASP Top 10 vulnerabilities
o	Cross-Site Scripting (XSS) and Broken Authentication
o	SQL Injection (SQLi): Manual and automated database penetration testing
o	Interacting and intercepting web traffic using Burp Suite
**•	Module 5: Social Engineering & Malware Studies **
o	Phishing framework setups (GoPhish, Social Engineering Toolkit)
o	Malware concepts: Trojans, Worms, and Ransomware behavior 
o	Basic reverse engineering and malware analysis

**Part 2: Advanced Cyber Security & SOC Operations (Defensive/Blue Team)**
This advanced segment shifts the focus toward continuous monitoring, enterprise administration, and immediate incident response inside a modern Security Operations Center (SOC). 
**•	Module 6: Enterprise Infrastructure & Automation**
o	Linux Process Management and command-line mastery 
o	Python Scripting for security automation and log parsing 
o	API Testing and deployment security
o	Enterprise Firewall configuration, rule-mapping, and routing architecture
**•	Module 7: SIEM Deployment & Threat Detection**
o	Introduction to SIEM (Security Information and Event Management) platforms 
o	Hands-on analytics using Splunk, Elastic, or Microsoft Sentinel
o	Log ingestion and normalization from Active Directory, EDR tools, and firewalls
o	Building real-time tracking dashboards for security events
**•	Module 8: Incident Response & Digital Forensics **
o	Executing defensive playbooks for active ransomware outbreaks and data breaches
o	Threat Intelligence analysis and indicator of compromise (IoC) mapping
o	Memory and network forensics: Investigating active volatile memory dumps
o	Containment, eradication, and post-incident reporting workflows

Practical Industrial Projects & Lab Deliverables
To complete the master-level curriculum, students are expected to construct and execute several hands-on deployment labs:
1.	Corporate Network Architecture: Designing a multi-layered secure network with segmented DMZs and managed bandwidth policies. 
2.	Web Application Penetration Test: Conducting a full black-box or gray-box penetration test against a hosted web server and writing a professional remediation report. 
3.	SOC Implementation & Playbook Execution: Spinning up a local SIEM infrastructure, generating synthetic attacks (such as brute-force or SQLi), and successfully detecting, containing, and alerting the incident through an automated pipeline.

Course Tools Mastered
•	Operating Systems: Kali Linux, Parrot OS, Linux Ubuntu Server
•	Penetration Testing: Nmap, Burp Suite, Hydra, Metasploit, Ettercap
•	Defensive & Analysis: Splunk / Elastic Stack, Wireshark, Enterprise Firewalls (pfSense/Fortinet environments)

