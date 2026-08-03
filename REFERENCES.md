# 📚 References

This document lists the resources, tools, and official documentation consulted during the completion of the Kioptrix Level 2 lab.

---

# Vulnerable Machine

- Kioptrix Level 2
- Purpose: Intentionally vulnerable Linux machine used to practice web application testing chained with Linux privilege escalation.

---

# Tools

## Nmap

Used for:

- Host discovery
- Port scanning
- Service enumeration
- Version detection
- OS detection

Website:
https://nmap.org

---

## Netcat

Used to catch the reverse shell obtained via command injection.

Website:
https://nmap.org/ncat/

---

## GCC

GNU Compiler Collection used to compile the local kernel exploit directly on the target.

Website:
https://gcc.gnu.org/

---

# Vulnerability Research

## CVE-2009-2692

Linux kernel `sock_sendpage()` NULL pointer dereference local privilege escalation, affecting the 2.6.x kernel branch present on the target.

Reference:
https://nvd.nist.gov/vuln/detail/CVE-2009-2692

---

## Exploit Database

Used for researching publicly documented vulnerabilities affecting the identified kernel version.

Website:
https://www.exploit-db.com

---

# Virtualization

## VMware Workstation

Used to host the Kali Linux attacker machine and the Kioptrix virtual machine.

Website:
https://www.vmware.com/

---

# Operating System

## Kali Linux

Security-focused Linux distribution used as the attacker machine.

Website:
https://www.kali.org/

---

# Learning Resources

The following resources were consulted to better understand the technologies involved throughout the assessment:

- OWASP SQL Injection Prevention Cheat Sheet
- OWASP Command Injection reference
- Linux Kernel security advisories

---

# Disclaimer

This directory was created for educational purposes only.

All testing was conducted against an intentionally vulnerable virtual machine in an isolated lab environment.

No testing was performed against systems without authorization.