# InsideTheBreach — CTF Writeup (Full Walkthrough)

## Overview

**InsideTheBreach** is a Capture The Flag (CTF) lab focused on real-world penetration testing techniques, including:

- Web exploitation
- Credential discovery
- Remote command execution
- Linux enumeration
- Privilege escalation

This repository contains a complete write-up documenting the attack chain from initial access to privilege escalation attempts, including all screenshots and technical evidence.

---

## Objectives

The main goals of this lab were:

- Identify vulnerabilities in a web application
- Exploit them to gain system access
- Enumerate sensitive files and credentials
- Attempt privilege escalation to root
- Retrieve protected flags

---

## Lab Phases

### Phase 1 — Reconnaissance

Objectives:

- Discover exposed services
- Identify accessible web components
- Analyze attack surface

Techniques used:

- Service enumeration
- Directory discovery
- Web application analysis

Evidence:

See: `Screenshots/`

---

### Phase 2 — Web Exploitation

Objectives:

- Identify and exploit web vulnerabilities

Techniques used:

- SQL Injection
- File upload exploitation
- Webshell deployment

Result:

Remote command execution achieved via webshell:

```php
system($_GET['cmd']);
