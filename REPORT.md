# 📋 Penetration Testing Report

**Project:** Kioptrix Level 2 Assessment
**Author:** Zain Sial
**Assessment Type:** Black Box Penetration Test (Lab Environment)
**Environment:** Controlled Virtual Lab
**Status:** ✅ Completed

---

## 📌 Executive Summary

A security assessment was conducted against the Kioptrix Level 2 vulnerable machine within an isolated laboratory environment. The objective was to identify security weaknesses across both the web application and network layers, and to evaluate the overall attack surface.

The assessment identified a custom web application vulnerable to SQL injection-based authentication bypass and OS command injection. Chaining these two flaws produced a reverse shell as a low-privileged service account. Further analysis of the underlying operating system revealed a legacy kernel vulnerability that was successfully leveraged to obtain full administrative access.

This assessment demonstrates how web application input validation failures, combined with an unpatched legacy operating system, can result in complete system compromise.

---

## 🎯 Scope

**Target**
- Kioptrix Level 2 Virtual Machine

**Objectives**
- Identify exposed services
- Assess the custom web application
- Validate authentication controls
- Identify command injection vectors
- Obtain a working shell
- Evaluate privilege management
- Document findings

---

## 🗺️ Methodology

```text
┌────────────────┐   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
│  Reconnaissance │──▶│  Web Application │──▶│ Exploitation    │──▶│ Privilege Esc.  │──▶│ Documentation   │
│                  │   │  Assessment      │   │                 │   │                  │   │                 │
└────────────────┘   └────────────────┘   └────────────────┘   └────────────────┘   └────────────────┘
```

1. Reconnaissance
2. Web Application Assessment
3. Exploitation
4. Privilege Escalation Assessment
5. Documentation

---

## 🔍 Reconnaissance

Network discovery confirmed the target was reachable and running six exposed services.

**Identified Services**

| Port | Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 111 | RPC |
| 443 | HTTPS |
| 631 | IPP (CUPS) |
| 3306 | MySQL |

OS fingerprinting indicated a Linux 2.6.x kernel, subsequently confirmed as CentOS 4.5 (kernel 2.6.9), a build with several publicly documented privilege escalation vulnerabilities.

---

## 🧩 Web Application Assessment

The web service hosted a custom login application rather than static content, making it the highest-value target.

Testing identified:

- **SQL injection in the authentication form**, allowing a full login bypass without valid credentials.
- **OS command injection in a post-authentication network diagnostic ("ping") utility**, allowing arbitrary command execution on the underlying host.

Both issues stemmed from the same root cause: user-supplied input passed directly into a backend query or shell command without sanitization or parameterization.

---

## 🚪 Exploitation

The command injection vulnerability was used to trigger a reverse shell back to the attacker machine via Netcat, granted at the privilege level of the web server's service account (`apache`) — successful exploitation, but with restricted privileges.

---

## 🔑 Privilege Escalation Assessment

Enumeration from the shell confirmed the legacy kernel version. A local kernel exploit affecting this kernel branch (`sock_sendpage`, CVE-2009-2692) was compiled directly on the target and executed, resulting in a root shell.

---

## 🚨 Findings

### Finding 1 — SQL Injection (Authentication Bypass)
**Severity:** 🔴 Critical

**Description**
The web application's login form was vulnerable to SQL injection, allowing authentication to be bypassed entirely with a crafted input.

**Risk**
Attackers can gain unauthorized access to the application without valid credentials.

**Recommendation**
Use parameterized queries or an ORM; never concatenate user input directly into SQL statements.

---

### Finding 2 — OS Command Injection
**Severity:** 🔴 Critical

**Description**
A post-authentication diagnostic utility passed user input directly into a system shell command without sanitization.

**Risk**
Attackers can execute arbitrary operating system commands with the privileges of the web server process.

**Recommendation**
Avoid invoking shell commands with user-controlled input; use language-native networking libraries instead, and if shelling out is unavoidable, strictly allowlist and sanitize input.

---

### Finding 3 — Legacy Linux Kernel
**Severity:** 🔴 Critical

**Description**
The operating system contained known privilege management weaknesses in the kernel.

**Risk**
An attacker obtaining limited access may be able to elevate privileges to full administrative control.

**Recommendation**
Upgrade the operating system and apply current kernel security patches.

---

### Finding 4 — Exposed Database Service
**Severity:** 🟡 Medium

**Description**
MySQL was directly reachable from the network.

**Risk**
Increases the attack surface and the potential impact if application-layer credentials are compromised.

**Recommendation**
Restrict database access to localhost or an internal application network only.

---

## 📊 Overall Risk Assessment

| Category | Rating |
|---|---|
| Web Application | 🔴 Critical |
| Network Exposure | 🟡 Moderate |
| Authentication | 🔴 Critical |
| Privilege Management | 🔴 Critical |
| **Overall Risk** | **🔴 Critical** |

---

## 📚 Lessons Learned

- Web applications deserve the same methodical testing as network services, even on hosts with obviously outdated infrastructure.
- Recurring unsanitized-input patterns within the same application are worth actively searching for once one is found.
- Legacy kernels remain a reliable escalation path independent of the initial foothold.
- Structured methodology produces more reliable results than relying solely on automated tools.

---

## ✅ Recommendations

- Rewrite database queries using parameterized statements.
- Remove or rebuild any feature that shells out with user-controlled input.
- Upgrade all unsupported software and the underlying OS.
- Restrict direct network access to backend services like MySQL.
- Conduct routine vulnerability assessments.

---

## 💭 Conclusion

The assessment successfully demonstrated how a vulnerable custom web application, combined with an unpatched legacy operating system, can result in complete system compromise even when the initial entry point has nothing to do with the network services an attacker might expect to target first.

This exercise reinforced the value of testing every layer of the attack surface methodically, rather than assuming the most obviously outdated component is the only way in.

---

## 👤 Author

**Zain Sial**
Cybersecurity Student
🔗 GitHub: [github.com/zainsial866](https://github.com/zainsial866)
🌐 Portfolio: [zainsial.com](https://zainsial.com)