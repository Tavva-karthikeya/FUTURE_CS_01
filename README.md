# FUTURE_CS_01 – Vulnerability Assessment Report (Task 1)

Future Interns Cyber Security Internship, 

Task 1

Author: Tavva Karthikeya

## Website tested
DVWA (Damn Vulnerable Web Application), a local, intentionally vulnerable lab running inside my own Kali Linux virtual machine at `http://127.0.0.1:42001`. The task was treated as a mock client engagement.

## Scope
- Passive, read-only analysis only
- Header checks, service detection and configuration review
- Not done: exploitation, login bypass, brute force, denial-of-service

## Tools used
- Nmap 7.991: port and service detection
- OWASP ZAP 2.17.1: passive scan only
- curl: HTTP response header check
- Browser inspection (Firefox)
- Canva: report design

## Methodology
1. Scanned the target's common ports and detected service versions with Nmap.
2. Captured HTTP response headers with curl.
3. Browsed the application through OWASP ZAP in passive mode to collect alerts.
4. Classified each finding as Low / Medium / High and wrote the impact and fix in plain business language.

## Summary of findings
| Risk | Count |
|---|---|
| High | 1 |
| Medium | 2 |
| Low | 3 |
| Informational | 2 |

Main findings: nginx version with known vulnerabilities (High, version-based and needs confirmation), missing Content-Security-Policy and anti-clickjacking headers (Medium), plus cookie, version-disclosure, nosniff and HTTP-login issues (Low).

## Repository contents
- `Vulnerability Assessment Report.pdf`: final report
- `01_nmap_scan.png`, `02_http_headers.png`, `03_zap_alerts.png`: evidence screenshots
- `nmap_dvwa.txt`, `headers_dvwa.txt`, `zap_report.pdf`: raw tool output (Nmap results, HTTP headers, ZAP report)
## Note
This was a lab target. The High finding is based on the version number only, so it should be confirmed before being treated as exploitable.
