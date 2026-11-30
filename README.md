<div align="center">

<img src="./assets/header.svg" width="100%" alt="ryx@void:~$ whoami — Eugene Ryan Dube, offensive security: web applications and Active Directory">

<br>

[![site](https://img.shields.io/badge/ryxvoid.xyz-0a0e14?style=for-the-badge&logo=gnubash&logoColor=3fb950)](https://ryxvoid.xyz)
[![linkedin](https://img.shields.io/badge/linkedin-0a0e14?style=for-the-badge&logoColor=3fb950)](https://linkedin.com/in/ryxvoid)
[![hack the box](https://img.shields.io/badge/hack_the_box-0a0e14?style=for-the-badge&logo=hackthebox&logoColor=9fef00)](https://profile.hackthebox.com/profile/019dff9b-353d-71f9-afc4-ccdd2c9bb57d)
[![email](https://img.shields.io/badge/ryanmuzi13@gmail.com-0a0e14?style=for-the-badge&logo=gmail&logoColor=3fb950)](mailto:ryanmuzi13@gmail.com)

</div>

## `01` · state

I learn systems by attacking them. Everything below is work I have done or am doing, with no aspirational skill lists.

Most of my time goes into web application security and Active Directory, practised on retired HTB machines and in my own lab.

## `02` · attack path

<img src="./assets/attack-path.svg" width="100%" alt="Attack path: enumeration, exploitation, credentials, Active Directory (practised) leading to domain admin (in progress via CPTS)">

## `03` · rvr

> **[rvr](https://github.com/Ryx13/rvr)**: a recon framework that doesn't run every tool against every target.

I built it because recon was the part I kept repeating by hand. It sweeps first, then fires only the modules the target justifies. SMB tooling only runs if 445 is open, Kerberos attacks only if 88 is. It correlates what it finds against public exploits and CVEs and writes the engagement report.

Building the report writer taught me more about how findings land with a client than the scanning did.

<img src="./assets/rvr-demo.svg" width="100%" alt="rvr scanning an HTB machine: network sweep, conditional enumeration, critical findings, report.pdf written">

## `04` · capability, honestly

| area | where I actually am |
| --- | --- |
| **Enumeration** | Practised. It is what rvr automates, and what I do first on every machine. |
| **Web application** | Comfortable in lab conditions. Auth bypass, DOM and reflected XSS, CSRF, SQLi, RCE, TLS misconfiguration: exploited on purpose, then mitigated. |
| **Active Directory** | Learning. Enumeration is solid; attack paths, ACL abuse and lateral movement are in progress in my home lab. |
| **Reporting** | Practised on real work. Plain-language risk reports for non-technical leadership at TKN, and rvr's PDF output. |
| **Cloud** | ICCA certified, least hands-on. The gap I am closing next. |
| **Real-world work** | Vulnerability assessments on internal financial infrastructure (TKN) and an enterprise-style compromise capstone (MWR). No full production engagements yet. |

## `05` · stack

```bash
traffic      wireshark
reporting    rvr → nvd api → cvss → pdf
build        python · bash · c/c++ · typescript · java · sql
```

## `06` · changelog

```diff
@@ 2027.04  BSc conferred (coursework complete 2026.12)                    @@
!  2026.10  CPTS path, active
+  2026.06  MWR CyberSec: 16-week internship, capstone compromised an
+           enterprise-style web environment
+  2026.01  eJPT · ICCA
+  2025.08  ISC2 CC
+  2025.02  TKN Accounting: vulnerability assessments on internal financial
+           infrastructure, CVSS-rated findings, remediation guidance
+  2024.04  The Cimplicity Institute: offensive security mentorship
+  2024.02  BSc Computer Science, University of the Witwatersrand: began
```

<img src="./assets/footer.svg" width="100%" alt="Open to junior pentest and graduate security roles from January 2027, SOC considered. Johannesburg, hybrid or remote.">
