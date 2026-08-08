# Vulnerability Assessment Report: Metasploitable2

## 1. Scope
- **Target**: Metasploitable2 (192.168.211.3)
- **Environment**: Isolated home lab (VirtualBox, host-only network) — 
  self-owned and self-hosted, no external/unauthorized systems accessed
- **Tester**: Peter Victory

## 2. Methodology
1. Network reconnaissance and service enumeration using **Nmap**
2. Automated vulnerability scanning using **Tenable Nessus Essentials**
3. Manual review of findings and CVE cross-referencing
4. Risk prioritization and remediation recommendations

## 3. Tools Used
- Nmap 7.99
- Tenable Nessus Essentials
- Kali Linux (attacking machine)

## 4. Nmap scan result
Bind Shell Backdoor — Unauthenticated Root Access (Port 1524)

**Severity**: Critical (CVSS v3.0: 9.8)
**Tool**: Nessus (Plugin ID #51988) — confirms Nmap finding on port 1524

**Description**:
An unauthenticated shell is listening on port 1524/tcp. No credentials or 
authentication are required to connect — any attacker who can reach this 
port can execute arbitrary commands directly on the system with root 
privileges.

**Evidence**:
Nessus connected to the service and executed the `id` command remotely 
without authentication. The output confirmed full root access:

**Impact**:
This is a complete compromise scenario. An attacker does not need to 
exploit a vulnerability or crack credentials — the backdoor grants 
immediate root-level command execution. This could lead to full system 
takeover, data exfiltration, lateral movement across the network, or use 
of the host as a pivot point for further attacks.

**Remediation**:
- Immediately identify and remove the process bound to port 1524
- Treat the host as compromised — reinstall/rebuild the system from a 
  known-clean image rather than attempting to "clean" it
- Implement network-level controls (firewall rules) to block unauthorized 
  inbound connections to non-standard high ports
- Deploy host-based intrusion detection to catch unauthorized listening 
  services in the future
  
### 5.1 Apache Tomcat AJP Connector Request Injection — Ghostcat (Port 8009)

**Severity**: Critical (CVSS v3.0: 9.8)
**CVE**: CVE-2020-1745
**Tool**: Nessus (Plugin ID #134862) — corroborates Nmap detection of AJP 
service on port 8009

**Description**:
A file read/inclusion vulnerability exists in the Apache JServ Protocol 
(AJP) connector. A remote, unauthenticated attacker can exploit this to 
read arbitrary web application files from the server. Where the server 
also allows file uploads, an attacker could chain this with a malicious 
JavaServer Pages (JSP) file upload to achieve remote code execution (RCE).

**Evidence**:
Nessus successfully exploited the vulnerability by sending a crafted AJP 
request to the target and confirmed the file read was achievable, 
demonstrating the connector accepts unauthenticated requests capable of 
reaching internal application files.

**Impact**:
An attacker could read sensitive configuration files, source code, or 
credentials stored in web application files without authentication. If 
combined with a file upload vulnerability elsewhere on the server, this 
escalates to full remote code execution — giving an attacker complete 
control of the application server.

**Remediation**:
- Upgrade Apache Tomcat to a patched version: 7.0.100, 8.5.51, 9.0.31, 
  or later
- If the AJP connector is not required, disable it entirely
- Where AJP must remain enabled, restrict access to trusted internal 
  hosts only via firewall rules, and enable the `requiredSecret` 
  authentication attribute
