# 🛡️ Kioptrix Level 2

> A complete penetration testing walkthrough of the Kioptrix Level 2 vulnerable machine — covering reconnaissance, web application exploitation, command injection, reverse shells, and Linux kernel privilege escalation in a controlled lab environment.

---

## 📖 Overview

Kioptrix Level 2 builds on Level 1 by shifting the primary attack surface from network services to a vulnerable web application, before finishing with the same class of legacy-kernel privilege escalation.

This directory documents my approach to solving the lab — with an emphasis on methodology, evidence-driven exploitation, and reporting, rather than just listing commands that worked.

> **⚠️ Disclaimer**
> This content is intended for educational purposes only. All activities were performed in an isolated, controlled lab environment against an intentionally vulnerable machine. None of this content targets live or production systems.

---

## 🗺️ Attack Flow

```text
┌────────────────┐     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│  Reconnaissance │ ──▶ │  Web App Testing │ ──▶ │  Command Inject │ ──▶ │ Reverse Shell   │ ──▶ │ Privilege Esc.  │
│  (nmap)          │     │  (auth bypass)   │     │  (pingit.php)   │     │  (netcat)       │     │  (kernel exploit)│
└────────────────┘     └────────────────┘     └────────────────┘     └────────────────┘     └────────────────┘
```

---

## 🎯 Objectives

- Perform network reconnaissance
- Identify and test the exposed web application
- Bypass authentication through SQL injection
- Escalate a web-layer flaw into OS command execution
- Obtain a reverse shell as a low-privileged user
- Escalate privileges to root via a kernel exploit
- Document findings professionally

---

## 🛠️ Tools Used

| Category | Tools |
|---|---|
| Recon | Nmap |
| Web Testing | Browser, manual SQL injection |
| Exploitation | Netcat, GCC, local kernel exploit (`sendpage`/CVE-2009-2692 family) |
| Environment | Kali Linux, VMware Workstation |

---

## 📂 Directory Structure

```text
level-2/
├── README.md
├── BLOG.md
├── REFERENCES.md
└── docs/
    ├── report.md
    ├── findings.md
    ├── nmap-scan.txt
    └── screenshots/
```

---

## 🧠 Skills Practiced

- Network Reconnaissance
- Web Application Testing
- SQL Injection (Authentication Bypass)
- OS Command Injection
- Reverse Shell Handling
- Linux Kernel Privilege Escalation
- Troubleshooting Legacy Exploit Code
- Technical Documentation

---

## 📚 Documentation

| File | Description |
|---|---|
| `BLOG.md` | Long-form technical walkthrough |
| `docs/report.md` | Formal penetration testing report |
| `docs/findings.md` | Summary of findings and observations |
| `docs/nmap-scan.txt` | Raw Nmap scan output |
| `REFERENCES.md` | External resources used during the assessment |

---

## ⭐ Key Takeaways

- Input validation failures in web applications can be just as damaging as unpatched network services.
- A single unsanitized form field can chain into full command execution.
- Legacy kernels remain a reliable path to root long after the initial foothold.
- Clear documentation is just as important as technical execution.

---

## 👤 Author

**Zain Sial**
Cybersecurity Student
🔗 GitHub: [github.com/zainsial866](https://github.com/zainsial866)
🌐 Portfolio: [zainsial.com](https://zainsial.com)

---

## 📜 License

This project is licensed under the [MIT License](../LICENSE).