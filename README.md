# BlackPearl - TCM Machine Walkthrough

<p align="center">

<img src="https://img.shields.io/badge/Platform-TCM%20Security-red">
<img src="https://img.shields.io/badge/Difficulty-Medium-orange">
<img src="https://img.shields.io/badge/OS-Linux-blue">
<img src="https://img.shields.io/badge/Status-Rooted-success">

</p>

---

# Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Target Information](#target-information)
- [Methodology and Mindset](#methodology-and-mindset)
- [Attack Path](#attack-path)
- [Reconnaissance](#reconnaissance)
- [Enumeration](#enumeration)
  - [Network Enumeration](#network-enumeration)
  - [Web Enumeration](#web-enumeration)
  - [Application Enumeration](#application-enumeration)
- [Initial Exploitation](#initial-exploitation)
- [Post Exploitation](#post-exploitation)
- [Privilege Escalation](#privilege-escalation)
- [Flag Capture](#flag-capture)
- [Vulnerability Assessment](#vulnerability-assessment)
- [Detection Opportunities](#detection-opportunities)
- [Mitigations and Recommendations](#mitigations-and-recommendations)
- [Final Observations](#final-observations)
- [References](#references)

---

# Overview

BlackPearl is a Linux-based boot-to-root machine focused on demonstrating how seemingly minor weaknesses in DNS configuration, web application exposure, and local privilege escalation can be chained together to achieve complete system compromise.

The engagement emphasizes following a structured penetration testing methodology rather than relying on predefined exploits, allowing each phase of enumeration to naturally guide the next stage of the attack.

---

# Objectives

- Identify the target host.
- Perform network reconnaissance.
- Enumerate exposed services.
- Discover hidden web resources.
- Obtain remote code execution.
- Gain an interactive shell.
- Enumerate the local system.
- Escalate privileges.
- Capture user and root flags.

---

# Target Information

| Item | Value |
|------|-------|
| Platform | TCM Security |
| Operating System | Linux |
| Difficulty | Medium |
| Goal | Root Access |

---

# Methodology and Mindset

Rather than immediately searching for exploits, the assessment follows a logical penetration testing workflow.

At every stage the following questions were asked:

- What information has been discovered?
- What assumptions can be verified?
- Which services expose additional attack surface?
- What does this discovery enable next?
- Is there a lower-risk enumeration technique before exploitation?

This methodology minimizes unnecessary exploitation attempts while maximizing information gathered during each phase.

---

# Attack Path

```text
Host Discovery
      │
      ▼
Port Scan
      │
      ▼
DNS Enumeration
      │
      ▼
Virtual Host Discovery
      │
      ▼
Web Enumeration
      │
      ▼
Hidden Files
      │
      ▼
CMS Discovery
      │
      ▼
Remote Code Execution
      │
      ▼
Reverse Shell
      │
      ▼
TTY Upgrade
      │
      ▼
LinPEAS Enumeration
      │
      ▼
Privilege Escalation
      │
      ▼
Root
```

---

# Reconnaissance

The engagement began by identifying the target host within the network.

A full TCP scan was performed to identify exposed services while DNS enumeration revealed the hostname associated with the machine.

Updating the local hosts file enabled proper virtual host resolution during later web enumeration.

## Pentester Observation

Reconnaissance is often the most valuable stage of a penetration test.

A single hostname or DNS record frequently exposes additional applications that would otherwise remain undiscovered.

---

# Enumeration

## Network Enumeration

Open services were identified using network scanning.

Enumeration focused on determining:

- Service versions
- Potential web servers
- DNS configuration
- Remote administration services

### Pentester Observation

Rather than immediately exploiting services, identifying how they interact provides a much clearer attack path.

---

## Web Enumeration

Web enumeration included:

- Directory brute forcing
- Hidden content discovery
- Downloadable resources
- Application fingerprinting

Enumeration revealed multiple hidden resources eventually leading to the target application.

### Pentester Observation

Hidden directories often expose backup files, installation pages, or development resources that significantly expand the attack surface.

---

## Application Enumeration

The discovered web application appeared to be running a content management system.

Further inspection revealed functionality capable of executing arbitrary server-side code.

This provided the primary entry point into the target system.

### Pentester Observation

Applications offering administrative functionality should always be carefully reviewed, as misconfigurations frequently lead directly to code execution.

---

# Initial Exploitation

Remote code execution was achieved through the vulnerable web application.

A reverse shell was obtained, providing interactive access to the Linux host.

The shell was stabilized using standard TTY upgrade techniques to improve usability.

## Pentester Observation

Obtaining code execution is only the beginning.

Stabilizing the shell significantly improves the efficiency of post-exploitation activities.

---

# Post Exploitation

After establishing access, system enumeration focused on identifying:

- User permissions
- Installed software
- Scheduled tasks
- Sensitive files
- Sudo permissions
- Writable directories

LinPEAS was executed to automate privilege escalation checks.

## Pentester Observation

Automated enumeration tools greatly reduce the likelihood of overlooking privilege escalation vectors, but manual verification remains essential.

---

# Privilege Escalation

System enumeration identified a privilege escalation opportunity allowing execution of commands with elevated privileges.

Using techniques consistent with GTFOBins, administrative privileges were obtained, resulting in full system compromise.

## Pentester Observation

Privilege escalation vulnerabilities are often the result of excessive permissions rather than software vulnerabilities.

Proper privilege separation remains one of the most effective security controls.

---

# Flag Capture

Both user and root level objectives were successfully completed.

The machine was considered fully compromised.

---

# Vulnerability Assessment

| Vulnerability | Severity | Business Impact |
|--------------|----------|----------------|
| Information Disclosure through Enumeration | Medium | Increased attack surface |
| Hidden Administrative Resources | High | Unauthorized application access |
| Remote Code Execution | Critical | Full server compromise |
| Weak Access Controls | High | Unauthorized privilege escalation |
| Insecure Local Permissions | Critical | Root compromise |

## Notes

- Enumeration alone exposed significant attack surface.
- Administrative functionality should never be publicly accessible without authentication.
- Remote code execution remains one of the highest-risk web vulnerabilities.
- Local privilege escalation transformed limited access into complete compromise.

---

# Detection Opportunities

Security teams could detect this attack by monitoring:

- Large-scale directory enumeration
- DNS reconnaissance
- Reverse shell traffic
- Suspicious PHP execution
- Unusual outbound network connections
- Execution of LinPEAS
- Unexpected sudo activity

---

# Mitigations and Recommendations

### High Priority

- Restrict administrative interfaces.
- Apply least privilege principles.
- Remove unnecessary sudo permissions.
- Harden web application configurations.
- Patch vulnerable CMS components.

### Medium Priority

- Enable centralized logging.
- Deploy endpoint detection solutions.
- Monitor outbound connections.
- Restrict executable upload functionality.

### Low Priority

- Perform regular vulnerability assessments.
- Conduct security awareness training.
- Implement periodic configuration reviews.

---

# Final Observations

BlackPearl demonstrates how multiple individually manageable weaknesses can combine into a complete system compromise.

Key lessons include:

- Thorough enumeration consistently uncovers the most valuable attack paths.
- DNS configuration should never be overlooked.
- Hidden web resources significantly expand the attack surface.
- Remote code execution vulnerabilities remain one of the fastest paths to initial access.
- Automated post-exploitation tools accelerate local enumeration but require analyst validation.
- Excessive local permissions frequently provide the final step to full system compromise.

The machine reinforces the importance of adopting a structured penetration testing methodology, where every discovery informs the next stage of the assessment rather than relying solely on public exploits.

---

# References

- https://gtfobins.github.io/
- https://book.hacktricks.xyz/
- https://owasp.org/www-project-top-ten/
- https://attack.mitre.org/
- https://github.com/carlospolop/PEASS-ng
- https://nmap.org/book/
- https://portswigger.net/web-security
