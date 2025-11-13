
Web Vulnerability Lab — Short Report
===================================

Objective
---------
Build a small, reproducible web vulnerability lab using Docker on a Kali host and demonstrate basic web attacks: XSS and SQL Injection (DVWA & Juice Shop).

Environment
-----------
- Host: Kali Linux
- Targets (Docker): OWASP Juice Shop (localhost:3000), DVWA (localhost:8080)
- Tools used: Docker, nmap, nikto (optional), Firefox, browser screenshots

Findings
--------
1) XSS — OWASP Juice Shop
- Field tested: Search / product review / feedback fields
- Payload used: `<script>alert('xss')</script>` (and/or `<img src=x onerror=alert('xss')>`)
- Result: Browser alert demonstrated (screenshot included).
- Recommendation: Output encoding / input validation, Content Security Policy (CSP).

2) SQL Injection — DVWA
- Baseline: `id=1` returned admin user (evidence included).
- Successful payload used to demonstrate injection: `' OR 1=1 --`
- Result: Injection returned unintended rows (proof stored in screenshots).
- Verification: Changing DVWA security to HIGH prevents the injection (documented).
- Recommendation: Use parameterized queries/prepared statements, input validation and least-privileged DB accounts.

Notes
-----
All testing was performed in local Docker containers under my control (no external systems were targeted). Evidence screenshots are included in the appendix.




