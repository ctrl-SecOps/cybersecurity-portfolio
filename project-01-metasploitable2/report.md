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
