# Week 6 - Web Security and VAPT Basics

**Period:** 24-29 November 2026
**Target Environment:** DVWA on Metasploitable 2 (isolated VirtualBox Host-only network)
**Attacker Machine:** Kali Linux

## Folder Structure & Contents

| Folder | Contents |
|---|---|
| `Notes/` | Theory answers Q1-Q9, each in its own file, with tables and templates as required |
| `Writeups/` | 3 lab writeups: 2x PortSwigger (SQLi hidden data, SQLi login bypass), 1x TryHackMe (SQL Injection room, 100% complete) |
| `Findings/` | Screenshots of DVWA/Metasploitable setup, nmap scan, ZAP scan report, all 6 manual vulnerability tests, and CVSS scoring (Task 5) |
| `Payloads/` | `payloads.txt` - every payload used, with vulnerability type, DVWA level, and result |
| `VAPT Report/` | Full VAPT report (PDF, ~15 pages with evidence) and 8-slide summary presentation |
| `Cheat Sheet/` | Quick-reference table: Vulnerability - Payload/Technique - Tool - Fix (16 rows) |
| (root) | `Weekly_Report_Week6.pdf`, weekly presentation, and this README |

## Week at a Glance

### Theory
Covered VA/Pentest/Red Team differences, VAPT phases, Scope & RoE, OWASP Top 10 (2021), SQL Injection types,
XSS/CSRF, Command Injection/LFI/RFI/File Upload, Auth & session flaws, CVSS v3.1, and a tool comparison table.

### Lab Setup
- Kali Linux + Metasploitable 2 deployed on an isolated Host-only network (192.168.56.0/24)
- Connectivity and open ports confirmed with `nmap -sV`
- DVWA security level set to Low for testing

### Automated Scanning (OWASP ZAP)
- Spider + Active Scan run against DVWA
- 16 total alerts: 2 High, 5 Medium, 6 Low, 3 Informational
- Top 5 alerts documented with OWASP category and true/false positive justification

### Manual Exploitation (6 vulnerabilities, all confirmed)
1. SQL Injection - full user table dump via `' OR '1'='1`
2. Reflected XSS - JavaScript execution confirmed
3. Stored XSS - persistent payload confirmed
4. OS Command Injection - arbitrary command execution confirmed
5. Unrestricted File Upload - escalated to full Remote Code Execution
6. Brute Force - no account lockout, 16,000+ attempts sent via Hydra

### External Labs
- PortSwigger Web Security Academy: 2 SQL injection labs solved
- TryHackMe: SQL Injection room completed 100% (4 levels + remediation task)

### Key Finding
**Unrestricted File Upload leading to Remote Code Execution** (CVSS 8.8, High) was the most critical,
practically-exploitable finding of the assessment, alongside SQL Injection (CVSS 9.1, Critical).

### LinkedIn Activity
- Concept post: "Why a scanner alone is not enough: automated vs manual testing" (5 points)
- Weekly post: File Upload -> RCE finding, with screenshot and fix, tagging DG Interns Hub

## Rules Followed
- Testing restricted to the isolated Host-only lab network only
- Only free, open-source tools used (Kali tools, ZAP, Hydra)
- No public/production systems were tested
