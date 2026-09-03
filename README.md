# Vulnerability Assessment & Penetration Testing Portfolio

Hands-on security assessments conducted in isolated lab environments to demonstrate 
practical vulnerability identification, exploitation, and remediation skills.

⚠️ **Disclaimer**: All testing was performed in isolated, self-hosted lab environments 
(VirtualBox VMs, intentionally vulnerable applications) that I own and control. 
No unauthorized systems were accessed.

## About Me
Cybersecurity Consultant with hands-on experience in vulnerability assessment, 
penetration testing, and network security. 


## Tools Used
- Kali Linux
- Nessus Essentials
- Metasploit Framework
- Wireshark

## Projects

### 01 - Vulnerability Scan: Metasploitable2
**Objective**: Identify and document vulnerabilities on a deliberately vulnerable VM
- [Scan Report (PDF/MD)](./project-01-metasploitable2/report.md)
- **Tools**: Nessus, Nmap
- **Key findings**: Identified 12 vulnerabilities including 
  outdated FTP service with anonymous login enabled"]
- **Skills demonstrated**: Vulnerability scanning, CVSS scoring, remediation planning

### 02 - Web Application Assessment: OWASP Juice Shop
**Objective**: Identify OWASP Top 10 vulnerabilities in a test web application
- [Assessment Report](./project-02-juice-shop/report.md)
- **Tools**: Burp Suite / OWASP ZAP
- **Key findings**: [Summary]
- **Skills demonstrated**: Web app security testing, SQL injection, XSS identification

### 03 - Network Traffic Analysis
**Objective**: Analyze captured network traffic to identify suspicious activity
- [Analysis Writeup](./project-03-network-analysis/report.md)
- **Tools**: Wireshark
- **Skills demonstrated**: Packet analysis, threat detection

### 04 - SOC Investigation: Failed-Login / Password-Spray Detection
**Objective**: Detect and investigate a brute-force/password-spray attack 
against SSH authentication using Splunk, from raw log ingestion through 
confirmed compromise

- [Full Writeup](./project-04-password-spray-investigation/report.md)
- **Tools**: Splunk, Hydra, SPL (Search Processing Language)
- **Key findings**: Identified 1,133 failed SSH login attempts against a 
  single account from a single source IP, followed by a successful login 
  from the same source — confirming a brute-force compromise via weak 
  default credentials
- **Skills demonstrated**: SIEM log analysis, field extraction (regex), 
  detection query writing, SOC Tier 1 triage and ticket documentation

  ### 05 - IDOR & SSRF: Vulnerable Code, Exploitation & Remediation
**Objective**: Build, exploit, and remediate two high-impact OWASP Top 10 
vulnerabilities (Broken Access Control / IDOR and Server-Side Request 
Forgery) in custom-built lab applications

- [Full Writeup](./project-05-idor-ssrf/report.md)
- **Tools**: Python, Flask, curl
- **Key findings**: Demonstrated unauthorized cross-user data access via 
  IDOR, and internal service exposure via SSRF (the same vulnerability 
  class behind the 2019 Capital One breach) — both fixed and verified
- **Skills demonstrated**: Secure code review, access control testing, 
  vulnerability remediation, secure coding practices
