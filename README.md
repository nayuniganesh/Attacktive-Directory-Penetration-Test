# Attacktive Directory Penetration Test

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Active%20Directory-blue)
![Focus](https://img.shields.io/badge/Focus-Penetration%20Testing-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Overview

This repository documents a professional penetration testing assessment performed against the **Attacktive Directory** lab from TryHackMe.

The objective of this assessment was to simulate an internal Active Directory penetration test by identifying exposed services, enumerating valid domain users, exploiting Kerberos misconfigurations, recovering credentials, enumerating SMB shares, and validating authenticated remote access to the target system.

The assessment follows a structured penetration testing methodology and demonstrates practical Active Directory attack techniques within an authorised lab environment.

---

# Assessment Objectives

- Perform network reconnaissance.
- Enumerate Active Directory users.
- Identify Kerberos authentication weaknesses.
- Perform AS-REP Roasting.
- Recover user credentials using offline password cracking.
- Enumerate SMB shares.
- Identify exposed credentials.
- Validate authenticated remote access.
- Document findings and provide security recommendations.

---

# Target Environment

| Item | Details |
|------|---------|
| Platform | TryHackMe |
| Lab | Attacktive Directory |
| Target Type | Windows Active Directory Domain Controller |
| Environment | Authorised Lab |

---

# Tools Used

- Nmap
- Kerbrute
- Impacket
- Hashcat
- SMBClient
- Evil-WinRM

---

# Assessment Methodology

The assessment followed the sequence below:

1. Network Reconnaissance
2. Service Enumeration
3. Kerberos User Enumeration
4. AS-REP Roasting
5. Offline Password Cracking
6. SMB Share Enumeration
7. Credential Discovery
8. Remote Access Validation

---

# Attack Chain

```text
Reconnaissance
        │
        ▼
Service Enumeration
        │
        ▼
User Enumeration
        │
        ▼
AS-REP Roasting
        │
        ▼
Password Recovery
        │
        ▼
SMB Enumeration
        │
        ▼
Credential Discovery
        │
        ▼
Remote Access Validation
```

---
## Network Reconnaissance

![Nmap Scan](screenshots/01-nmap-scan.png)

## User Enumeration

![User Enumeration](screenshots/02-valid-user-enumeration.png)

## AS-REP Roasting

![AS-REP Roasting](screenshots/03-asrep-roasting.png)

## Password Recovery

![Password Recovery](screenshots/04-password-recovery.png)

## SMB Share Enumeration

![SMB Share Enumeration](screenshots/05-smb-share-enumeration.png)

## SYSVOL Enumeration

![SYSVOL Enumeration](screenshots/06-sysvol-enumeration.png)

## Backup Share Enumeration

![Backup Share Enumeration](screenshots/07-backup-share-enumeration.png)

## Credential Discovery

![Decoded Backup Credentials](screenshots/08-decoded-backup-credentials.png)

## Remote Shell Access

![Evil-WinRM](screenshots/09-evil-winrm-remote-shell-access.png)
# Key Findings

- Multiple network services were identified during reconnaissance.
- Valid Active Directory users were successfully enumerated.
- Kerberos configuration permitted AS-REP Roasting.
- Weak credentials were recovered through offline password cracking.
- SMB shares exposed sensitive information.
- Credentials stored within shared resources enabled authenticated access.
- Remote administrative access was successfully validated.

---

# Security Recommendations

- Disable AS-REP authentication for privileged accounts.
- Enforce strong password policies.
- Implement Least Privilege access controls.
- Restrict SMB share permissions.
- Remove plaintext or encoded credentials from shared folders.
- Enable continuous security monitoring.
- Regularly audit Active Directory configurations.

---

# Skills Demonstrated

- Active Directory Enumeration
- Kerberos Attacks
- Password Cracking
- SMB Enumeration
- Windows Remote Management
- Post-Exploitation Validation
- Penetration Testing Methodology
- Technical Documentation

---

# Disclaimer

This project was conducted within the **TryHackMe Attacktive Directory** laboratory environment for educational purposes only.

All activities were performed against an authorised target in a controlled environment. This repository is intended solely to demonstrate penetration testing methodology and technical skills.

---

## Author

**VAMSHI KUMAR ADAPA**

Cybersecurity Student | Penetration Testing Enthusiast

GitHub: https://github.com/vamshikumaradapa