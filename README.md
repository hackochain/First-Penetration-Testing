# First-Penetration-Testing
My first hands-on Web Application Penetration Testing &amp; Vulnerability Assessment project using Kali Linux. Conducted reconnaissance, DNS enumeration, HTTP header analysis, technology fingerprinting, authentication interface inspection, document security assessment and hash analysis within an authorized testing scope.

# Mediroza Hospital – Web Application Penetration Testing

**Project Type:** Web Application Penetration Testing & Vulnerability Assessment  
**Client:** Mediroza General Hospital  
**Testing Environment:** Kali Linux  
**Testing Approach:** Black-box security assessment  
**Milestone:** 1 – Reconnaissance and Security Assessment
**Milestone:** 2 – Crack the encryption on all 3 retrieved files
**Milestone:** 3 – Critical data exposure on the client server
**Milestone:** 4 – Detailed Penetration Testing Report

## 1. Project Overview

This was my first hands-on penetration testing project, conducted under written authorisation provided through Networkwalks.

The objective was to examine the target web application's externally visible infrastructure, identify potential security weaknesses, assess authentication interfaces and document security findings.

## 2. Scope and Rules

- Target: Mediroza Hospital website.
- Focus: Web application security.
- Identify exposed entry points and potential weaknesses.
- Assess authentication mechanisms.
- Examine application behaviour and document security observations.
- Follow the agreed testing scope.
- No social engineering.
- No denial-of-service testing.
- No testing outside the authorised target.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| WHOIS | Domain registration information |
| DIG | DNS record enumeration |
| cURL | HTTP response and header inspection |
| WhatWeb | Web technology fingerprinting |
| Browser DevTools | HTML and authentication form inspection |
| ExifTool | Metadata inspection |
| Hash utilities | File integrity and hash analysis |

## 4. Testing Methodology

### Phase 1 – Reconnaissance

Performed initial information gathering to understand the target's publicly visible infrastructure.

Activities:
- Collected domain registration information using WHOIS.
- Enumerated A, MX and NS DNS records using DIG.
- Examined HTTP response headers using cURL.
- Identified web technologies using WhatWeb.
- Recorded reconnaissance results.

### Phase 2 – Web Application Inspection

Accessed the public website and examined its structure.

Activities:
- Identified public navigation and entry points.
- Inspected the Staff Login interface.
- Inspected username and password input fields.
- Examined HTML form attributes.
- Identified the POST submission method and login endpoint.
- Recorded authentication-related observations.

### Phase 3 – Document Security Assessment

Examined the authorised document-security test objective.

Activities:
- Retrieved the three designated test PDF files within the authorised exercise.
- Generated cryptographic hashes for the retrieved files.
- Analysed the hash results.
- Identified the associated passcode during the assessment.

**Note:** Confidential documents, passwords and passcodes are excluded from this public repository.

### Phase 4 – Evidence Collection

Organised the available evidence, including:
- WHOIS output.
- DNS enumeration results.
- HTTP response headers.
- Technology fingerprinting results.
- Authentication interface screenshots.
- File hash records.
- Security observations.

### Phase 5 – Reporting

The final assessment documentation should contain:
- Executive summary.
- Scope and methodology.
- Technical observations.
- Verified vulnerabilities and their severity.
- Evidence and reproduction details suitable for the authorised client.
- Remediation recommendations.

## 5. Key Learning Outcomes

- Hands-on experience with Kali Linux.
- Understanding web reconnaissance.
- DNS and HTTP analysis.
- Web technology fingerprinting.
- Authentication interface inspection.
- Cryptographic file hashing.
- Evidence collection and security documentation.
- Understanding responsible penetration testing practices.

## 6. Important Security Note

This assessment was performed under an authorised testing engagement. No confidential patient information, credentials, passcodes or sensitive documents are published in this repository.

## 7. Acknowledgement

Special thanks to **Networkwalks** for providing the opportunity to gain practical exposure to penetration testing and cybersecurity assessment.

**My first step into practical cybersecurity — Detect. Analyse. Document. Secure.**
