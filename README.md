# AppSec Writeups & Labs

[Russian Version](README.ru.md)

This repository contains my practical writeups and solutions for web security labs, primarily from **PortSwigger Web Security Academy** and **Root-Me**.

It is part of my self-paced AppSec learning roadmap. The goal of this repository is to document my progress, demonstrate hands-on skills in identifying and exploiting web vulnerabilities, and serve as a personal knowledge base. The roadmap directly corresponds to the **AppSec Training Course Plan**.

## 🎯 Roadmap Progress

- [x] **Stage 1 & 2 (Lessons 1-4):** Python Basics & Web App Foundations - *Completed (see local Flask app)*
- [x] **Stage 3 (Lesson 3):** Client-side part (HTML + CSS + JS) - *Completed in `appsec-messenger` repo*
- [x] **Stage 4 (Lesson 4):** Flask Backend & Auth - *Completed in `appsec-messenger-flask` repo*
- [x] **Stage 5 (Lesson 5):** SQLite Database & CRUD - *Completed*
- [x] **Stage 6 (Lesson 6):** SQL Injection (In-band / UNION) - *Completed (see `sql-injection/` folder)*
- [x] **Stage 7 (Lesson 7):** Blind SQL Injection (Time, Boolean, Error) - *Completed (see `blind-sql-injection/` folder)*
- [x] **Stage 8 (Lesson 8):** Cross-Site Scripting (XSS) - Reflected & Stored - *Completed (see `xss/` folder)*
- [x] **Stage 9 (Lesson 9):** DOM-based XSS - *Completed (see `dom-xss/` folder)*
- [x] **Stage 10 (Lesson 10):** Cross-Site Request Forgery (CSRF) - *Completed (see `csrf/` folder)*
- [x] **Stage 11 (Lesson 11):** Server-Side Request Forgery (SSRF) - *Completed (see `ssrf/` folder)*
- [x] **Stage 12 (Lesson 12):** Business Logic Vulnerabilities - *Completed (see `blv/` folder)*
- [x] **Stage 13 (Lesson 13):** Path Traversal - *Completed (see `dt/` folder)*
- [x] **Stage 14 (Lesson 14):** File Inclusion (LFI) - *Completed (see `lfi/` folder)*
- [x] **Stage 15 (Lesson 15):** Clickjacking (UI Redressing) - *Completed (see `clickjacking/` folder)*
- [x] **Stage 16 (Lesson 16):** XML External Entity (XXE) - *Completed (see `xxe/` folder)*
- [x] **Stage 17 (Lesson 17):** Race Condition - *Completed (see `rc/` folder)*
- [x] **Stage 18 (Lesson 18):** Insecure Direct Object Reference (IDOR) - *Completed (see `idor/` folder)*
- [x] **Stage 19 (Lesson 45/20):** Authentication & API Security (2FA Bypass) - *Completed (see `api-sec-auth/` folder)*
- [ ] **Stage 20 (Lessons 19, 21-25):** Path Traversal variants, SQLmap, XSStrike, Git, Docker - *In progress*

## 🛠 Skills Demonstrated

- **SQL Injection (SQLi):** UNION-based attacks, Authentication Bypass, Data Exfiltration.
- **Blind SQL Injection:** Time-based, Boolean-based, and Error-based inference. Automation via Python scripts.
- **Cross-Site Scripting (XSS):** Reflected, Stored, and DOM-based. Context breaking, HTML encoding bypass, jQuery sinks.
- **Cross-Site Request Forgery (CSRF):** Bypassing missing defenses, method override tricks, session token flaws, and SameSite/Referer bypasses.
- **Server-Side Request Forgery (SSRF):** Scanning internal networks, bypassing blacklists and whitelists, exploiting open redirects.
- **Business Logic Vulnerabilities:** Price tampering, negative quantities, workflow bypass, and infinite money logic flaws.
- **Path Traversal:** Bypassing filters via absolute paths, non-recursive stripping, URL encoding, prefix validation, and null bytes.
- **Local File Inclusion (LFI):** Bypassing `open_basedir` restrictions, double URL encoding to defeat traversal filters, PHP stream wrappers (`zip://`, `php://`, `data://`) to read arbitrary files and execute arbitrary code through file upload + inclusion chains.
- **XML External Entity (XXE):** Exploiting external entity resolution to read local files (`/etc/passwd`), perform SSRF against internal services (e.g., cloud metadata at `169.254.169.254`), conduct blind OOB exfiltration via malicious external DTDs, and bypass DTD restrictions using `XInclude` in SVG uploads. Mitigation via `defusedxml`, `lxml` (`resolve_entities=False`, `no_network=True`), and disabling Apache Batik `XInclude`.
- **Clickjacking (UI Redressing):** Bypassing CSRF tokens via iframe overlays, pre-filled form manipulation, frame-buster script bypasses (`sandbox`), chaining clickjacking with DOM-based XSS, and multistep clickjacking attacks.
- **Race Condition:** Exploiting TOCTOU flaws in coupon applications, login rate limits, single-endpoint overwrites, and multi-endpoint workflows.
- **Insecure Direct Object Reference (IDOR):** Horizontal and vertical privilege escalation via client-controlled IDs, role cookies, redirect data leakage, password disclosure, and method-based access control bypasses.
- **Authentication Bypass:** Brute-forcing 2FA codes by circumventing session reset mechanisms using custom Python scripts and parallel execution.
- *More to come: File Upload, Secrets Management, CORS, JWT, SAST/DAST.*

## 📂 Repository Structure

```text
appsec-writeups/
├── sql-injection/            # In-band SQLi writeups
│   ├── screenshots/
│   └── 01-where-clause.md ...
├── blind-sql-injection/      # Inferential (Blind) SQLi writeups
│   ├── screenshots/
│   ├── scripts/              # Exploit automation scripts
│   ├── 01-blind-time-retrieval.md
│   └── ...
├── xss/                      # Cross-Site Scripting writeups (Reflected / Stored)
│   ├── screenshots/
│   ├── 01-reflected-xss.md
│   ├── 02-stored-xss.md
│   ├── 03-dom-xss.md
│   └── 04-attribute-xss.md
├── dom-xss/                  # DOM-based XSS writeups
│   ├── screenshots/
│   ├── 01-dom-innerhtml.md
│   ├── 02-dom-jquery.md
│   ├── 03-dom-jquery-selector.md
│   └── 04-document-write-select.md
├── csrf/                     # CSRF writeups
│   ├── screenshots/
│   ├── 01-csrf-no-defenses.md
│   ├── 02-csrf-method-override.md
│   ├── 03-csrf-token-session.md
│   ├── 04-csrf-samesite-lax.md
│   └── 05-csrf-referer-validation.md
├── ssrf/                     # SSRF writeups
│   ├── screenshots/
│   ├── 01-basic-ssrf-local.md
│   ├── 02-basic-ssrf-backend.md
│   ├── 03-ssrf-blacklist.md
│   ├── 04-ssrf-open-redirect.md
│   └── 05-ssrf-whitelist.md
├── blv/                      # Business Logic Vulnerabilities
│   ├── screenshots/
│   ├── 01-excessive-trust.md
│   ├── 02-high-level-logic.md
│   ├── 03-workflow-validation.md
│   └── 04-infinite-money.md
├── dt/                       # Path Traversal writeups
│   ├── screenshots/
│   ├── 01-simple-case.md
│   ├── 02-absolute-path.md
│   ├── 03-prefix-validation.md
│   ├── 04-non-recursive.md
│   ├── 05-url-decode.md
│   └── 06-null-byte.md
├── lfi/                      # Local File Inclusion writeups (Root-Me)
│   ├── screenshots/
│   ├── 01-lfi.md
│   ├── 01-lfi.ru.md
│   ├── 02-lfi-double-encoding.md
│   ├── 02-lfi-double-encoding.ru.md
│   ├── 03-lfi-wrappers.md
│   └── 03-lfi-wrappers.ru.md
├── clickjacking/             # Clickjacking writeups (PortSwigger)
│   ├── screenshots/
│   ├── 01-basic-clickjacking-csrf.md
│   ├── 01-basic-clickjacking-csrf.ru.md
│   ├── 02-clickjacking-prefilled.md
│   ├── 02-clickjacking-prefilled.ru.md
│   ├── 03-clickjacking-frame-buster.md
│   ├── 03-clickjacking-frame-buster.ru.md
│   ├── 04-clickjacking-dom-xss.md
│   ├── 04-clickjacking-dom-xss.ru.md
│   ├── 05-multistep-clickjacking.md
│   └── 05-multistep-clickjacking.ru.md
├── xxe/                      # XML External Entity (XXE) writeups (PortSwigger)
│   ├── screenshots/
│   ├── 01-xxe-external-entity.md
│   ├── 02-xxe-ssrf.md
│   ├── 03-xxe-blind-oob-dtd.md
│   └── 04-xxe-svg-xinclude.md
├── rc/                       # Race Condition writeups (PortSwigger)
│   ├── screenshots/
│   ├── 01-limit-overrun.md
│   ├── 01-limit-overrun.ru.md
│   ├── 02-rate-limit-bypass.md
│   ├── 02-rate-limit-bypass.ru.md
│   ├── 03-single-endpoint.md
│   └── 04-multi-endpoint.md
├── idor/                     # IDOR writeups (PortSwigger)
│   ├── screenshots/
│   ├── 01-role-cookie.md
│   ├── 01-role-cookie.ru.md
│   ├── 02-user-id-parameter.md
│   ├── 02-user-id-parameter.ru.md
│   ├── 03-user-id-guid.md
│   ├── 03-user-id-guid.ru.md
│   ├── 04-user-id-redirect-leak.md
│   ├── 04-user-id-redirect-leak.ru.md
│   ├── 05-user-id-password-disclosure.md
│   ├── 05-user-id-password-disclosure.ru.md
│   ├── 06-method-based-access-control.md
│   └── 06-method-based-access-control.ru.md
├── api-sec-auth/             # Authentication Vulnerabilities (PortSwigger)
│   ├── screenshots/
│   ├── 01-username-enumeration.md
│   ├── 02-2fa-simple-bypass.md
│   ├── 03-bruteforce-ip-block.md
│   └── 04-2fa-bruteforce.md
│   └── 04-2fa-bruteforce.ru.md
└── README.md
```

## 📝 Methodology

For each lab, the writeup follows a standard structure:

1. **Vulnerability Analysis:** Understanding the root cause and the backend query.
2. **Exploitation Steps:** The exact payloads used and the logic behind them.
3. **Evidence:** Proof-of-concept (PoC) screenshots demonstrating the successful attack.
4. **Mitigation:** How the vulnerability should be fixed in the source code.

## 📚 Lab Index

### SQL Injection (In-band)
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | SQL injection in WHERE clause (Hidden Data) | Apprentice | [View Writeup](sql-injection/01-where-clause.md) |
| 02 | Login Bypass | Apprentice | [View Writeup](sql-injection/02-login-bypass.md) |
| 03 | Determining the number of columns | Practitioner | [View Writeup](sql-injection/03-union-columns.md) |
| 04 | Finding a column containing text | Practitioner | [View Writeup](sql-injection/04-union-find-text.md) |
| 05 | Retrieving data from other tables | Practitioner | [View Writeup](sql-injection/05-union-retrieve-data.md) |
| 06 | Retrieving multiple values in a single column | Practitioner | [View Writeup](sql-injection/06-union-single-column.md) |

### Blind SQL Injection (Inferential)
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | Time delays and information retrieval | Practitioner | [View Writeup](blind-sql-injection/01-blind-time-retrieval.md) |
| 02 | Conditional responses (Boolean-based) | Practitioner | [View Writeup](blind-sql-injection/02-blind-boolean.md) |
| 03 | Conditional errors (Error-based) | Practitioner | [View Writeup](blind-sql-injection/03-blind-error.md) |
| 04 | Full Database Dump (Automation) | Custom | [View Writeup](blind-sql-injection/04-full-db-dump.md) |
| 05 | Protection Methods Comparison | Theory | [View Writeup](blind-sql-injection/05-protection-methods.md) |

### Cross-Site Scripting (XSS)
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | Reflected XSS into HTML context | Apprentice | [View Writeup](xss/01-reflected-xss.md) |
| 02 | Stored XSS into HTML context | Apprentice | [View Writeup](xss/02-stored-xss.md) |
| 03 | DOM XSS in document.write sink | Apprentice | [View Writeup](xss/03-dom-xss.md) |
| 04 | Reflected XSS into attribute | Practitioner | [View Writeup](xss/04-attribute-xss.md) |

### DOM-based XSS
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | DOM XSS in innerHTML sink using source location.search | Apprentice | [View Writeup](dom-xss/01-dom-innerhtml.md) |
| 02 | DOM XSS in jQuery anchor href attribute sink using location.search source | Apprentice | [View Writeup](dom-xss/02-dom-jquery.md) |
| 03 | DOM XSS in jQuery selector sink using a hashchange event | Apprentice | [View Writeup](dom-xss/03-dom-jquery-selector.md) |
| 04 | DOM XSS in document.write sink using source location.search inside a select element | Practitioner | [View Writeup](dom-xss/04-document-write-select.md) |

### Cross-Site Request Forgery (CSRF)
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | CSRF vulnerability with no defenses | Apprentice | [View Writeup](csrf/01-csrf-no-defenses.md) |
| 02 | CSRF where token validation depends on request method | Practitioner | [View Writeup](csrf/02-csrf-method-override.md) |
| 03 | CSRF where token is not tied to user session | Practitioner | [View Writeup](csrf/03-csrf-token-session.md) |
| 04 | SameSite Lax bypass via method override | Practitioner | [View Writeup](csrf/04-csrf-samesite-lax.md) |
| 05 | CSRF where Referer validation depends on header being present | Practitioner | [View Writeup](csrf/05-csrf-referer-validation.md) |

### Server-Side Request Forgery (SSRF)
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | Basic SSRF against the local server | Apprentice | [View Writeup](ssrf/01-basic-ssrf-local.md) |
| 02 | Basic SSRF against another back-end system | Apprentice | [View Writeup](ssrf/02-basic-ssrf-backend.md) |
| 03 | SSRF with blacklist-based input filter | Practitioner | [View Writeup](ssrf/03-ssrf-blacklist.md) |
| 04 | SSRF with filter bypass via open redirection vulnerability | Practitioner | [View Writeup](ssrf/04-ssrf-open-redirect.md) |
| 05 | SSRF with whitelist-based input filter | Expert | [View Writeup](ssrf/05-ssrf-whitelist.md) |

### Business Logic Vulnerabilities
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | Excessive trust in client-side controls | Apprentice | [View Writeup](blv/01-excessive-trust.md) |
| 02 | High-level logic vulnerability | Apprentice | [View Writeup](blv/02-high-level-logic.md) |
| 03 | Insufficient workflow validation | Practitioner | [View Writeup](blv/03-workflow-validation.md) |
| 04 | Infinite money logic flaw | Practitioner | [View Writeup](blv/04-infinite-money.md) |

### Path Traversal
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | File path traversal, simple case | Apprentice | [View Writeup](dt/01-simple-case.md) |
| 02 | File path traversal, traversal sequences blocked with absolute path bypass | Practitioner | [View Writeup](dt/02-absolute-path.md) |
| 03 | File path traversal, validation of start of path | Practitioner | [View Writeup](dt/03-prefix-validation.md) |
| 04 | File path traversal, traversal sequences stripped non-recursively | Practitioner | [View Writeup](dt/04-non-recursive.md) |
| 05 | File path traversal, traversal sequences stripped with superfluous URL-decode | Practitioner | [View Writeup](dt/05-url-decode.md) |
| 06 | File path traversal, validation of file extension with null byte bypass | Practitioner | [View Writeup](dt/06-null-byte.md) |

### Local File Inclusion (LFI) — Root-Me
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | Local File Inclusion (open_basedir bypass) | 30 pts | [View Writeup](lfi/01-lfi.md) |
| 02 | Local File Inclusion - Double Encoding | 30 pts | [View Writeup](lfi/02-lfi-double-encoding.md) |
| 03 | Local File Inclusion - Wrappers (zip://) | 40 pts | [View Writeup](lfi/03-lfi-wrappers.md) |

### XML External Entity (XXE) — PortSwigger
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | Exploiting XXE to retrieve files | Apprentice | [View Writeup](xxe/01-xxe-external-entity.md) |
| 02 | Exploiting XXE to perform SSRF attacks | Practitioner | [View Writeup](xxe/02-xxe-ssrf.md) |
| 03 | Exploiting blind XXE using OOB DTD | Practitioner | [View Writeup](xxe/03-xxe-blind-oob-dtd.md) |
| 04 | Exploiting XXE via SVG XInclude | Practitioner | [View Writeup](xxe/04-xxe-svg-xinclude.md) |

### Clickjacking (UI Redressing) — PortSwigger
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | Basic clickjacking with CSRF token protection | Practitioner | [View Writeup](clickjacking/01-basic-clickjacking-csrf.md) |
| 02 | Clickjacking with form input data prefilled from a URL parameter | Practitioner | [View Writeup](clickjacking/02-clickjacking-prefilled.md) |
| 03 | Clickjacking with a frame buster script | Practitioner | [View Writeup](clickjacking/03-clickjacking-frame-buster.md) |
| 04 | Exploiting clickjacking vulnerability to trigger DOM-based XSS | Practitioner | [View Writeup](clickjacking/04-clickjacking-dom-xss.md) |
| 05 | Multistep clickjacking | Practitioner | [View Writeup](clickjacking/05-multistep-clickjacking.md) |

### Race Condition — PortSwigger
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | Limit overrun race conditions | Practitioner | [View Writeup](rc/01-limit-overrun.md) |
| 02 | Bypassing rate limits via race conditions | Practitioner | [View Writeup](rc/02-rate-limit-bypass.md) |
| 03 | Single-endpoint race conditions | Practitioner | [View Writeup](rc/03-single-endpoint.md) |
| 04 | Multi-endpoint race conditions | Practitioner | [View Writeup](rc/04-multi-endpoint.md) |

### Insecure Direct Object Reference (IDOR) — PortSwigger
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | User role controlled by request parameter | Apprentice | [View Writeup](idor/01-role-cookie.md) |
| 02 | User ID controlled by request parameter | Apprentice | [View Writeup](idor/02-user-id-parameter.md) |
| 03 | User ID controlled by request parameter, with unpredictable user IDs | Apprentice | [View Writeup](idor/03-user-id-guid.md) |
| 04 | User ID controlled by request parameter with data leakage in redirect | Apprentice | [View Writeup](idor/04-user-id-redirect-leak.md) |
| 05 | User ID controlled by request parameter with password disclosure | Apprentice | [View Writeup](idor/05-user-id-password-disclosure.md) |
| 06 | Method-based access control can be circumvented | Practitioner | [View Writeup](idor/06-method-based-access-control.md) |

### Authentication — PortSwigger
| # | Lab Name | Difficulty | Link |
|---|---|---|---|
| 01 | Username enumeration via different responses | Apprentice | [View Writeup](api-sec-auth/01-username-enumeration.md) |
| 02 | 2FA simple bypass | Apprentice | [View Writeup](api-sec-auth/02-2fa-simple-bypass.md) |
| 03 | Brute-forcing a stay-logged-in cookie | Practitioner | [View Writeup](api-sec-auth/03-bruteforce-ip-block.md) |
| 04 | 2FA bypass using a brute-force attack | Expert | [View Writeup](api-sec-auth/04-2fa-bruteforce.md) |

---

*Disclaimer: All attacks were performed on legal, intentionally vulnerable environments provided by PortSwigger Web Security Academy and Root-Me. This knowledge is intended for educational and defensive purposes only.*
