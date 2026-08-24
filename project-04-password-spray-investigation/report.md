# SOC Investigation: Failed-Login / Password-Spray Attack Detection

## 1. Scope
- **Environment**: Isolated home lab — Metasploitable2 (target), Kali Linux (log source of attack)
- **Log Source**: /var/log/auth.log (SSH authentication log), ingested into Splunk
- **Analyst**: Peter Victory Obioha
- **Objective**: Detect and investigate a suspected brute-force/password-spray 
  attack against SSH authentication logs using Splunk

## 2. Methodology
1. I Generated authentic attack traffic against a lab SSH service using Hydra
2. I Collected the resulting authentication log (auth.log) from the target host
3. Ingested the log into Splunk for analysis
4. Manually extracted key fields (user, source IP) using Splunk's `rex` command, 
   since the raw syslog format lacked built-in field extraction
5. Ran aggregation queries to identify the attack pattern, source, and outcome
6. Documented findings in both technical report and SOC ticket format

## 3. Detection Queries Used

**Count failed attempts by user and source IP:**
```spl
index="soc_lab1" sourcetype="syslog" "Failed password" 
| rex "Failed password for (?<user>\S+) from (?<src_ip>\S+) port (?<src_port>\d+)" 
| stats count by user, src_ip
```

**Successful logins:**
```spl
index="soc_lab1" sourcetype="syslog" "Accepted password" 
| rex "Accepted password for (?<user>\S+) from (?<src_ip>\S+)"
```

## 4. Findings

### 4.1 Failed Login Volume by Source

| User | Source IP | Failed Attempts |
|------|-----------|-----------------|
| msfadmin | 192.168.211.5 | 1,133 |
| msfadmin | 192.168.211.3 | 1 |

A single source IP (192.168.211.5) generated 1,133 failed login attempts 
against a single username — a volume and pattern strongly indicative of 
automated brute-force / password-spray activity rather than legitimate 
user error.

### 4.2 Successful Authentications

| Time | User | Source IP | Notes |
|------|------|-----------|-------|
| 2026-08-23 16:58:51 | msfadmin | 192.168.211.3 | Isolated single attempt, likely legitimate |
| 2026-08-24 06:49:40 | msfadmin | 192.168.211.5 | Immediately follows brute-force burst — likely compromise |
| 2026-08-24 06:53:21 | msfadmin | 192.168.211.5 | Follow-up login from same source |

The successful login at 06:49:40 from the same source IP (192.168.211.5) 
that generated the 1,133 failed attempts confirms the attack ultimately 
succeeded — the weak, default credential (msfadmin/msfadmin) was 
compromised.

## 5. Analysis
The evidence shows a classic brute-force compromise pattern:
1. High-volume automated login attempts against a single account from a 
   single source
2. A successful authentication immediately following the failed attempts, 
   from the same source
3. A follow-up successful login shortly after, consistent with an 
   attacker verifying access

This is precisely the kind of activity a SOC detection rule should alert 
on — a threshold-based correlation search (e.g. "more than 10 failed SSH 
logins from a single source within 5 minutes") would have flagged this 
attack well before the credential was compromised.

## 6. Remediation Recommendations
- Enforce account lockout after a defined number of failed login attempts 
  (e.g. 5 attempts within 5 minutes)
- Disable password-based SSH authentication in favor of key-based 
  authentication
- Change default/weak credentials immediately on any system 
  (msfadmin/msfadmin is a textbook example of a credential that should 
  never exist in production)
- Implement rate-limiting or fail2ban-style tooling to automatically 
  block source IPs generating excessive failed authentication attempts
- Create a SIEM correlation search/alert for high-volume failed logins 
  followed by a success from the same source — this pattern should 
  trigger immediate investigation

## 7. Conclusion
This investigation successfully identified and validated a brute-force 
SSH attack using Splunk log analysis, from initial detection (high-volume 
failed logins) through confirmed compromise (matching successful login). 
The methodology and detection queries used here reflect standard SOC 
Tier 1 triage practices for authentication-based attacks.
