# Security Policy

## Project Information

- **Project:** AI Phishing Detector & Investigator
- **Company:** BT Security LLC
- **Software type:** Proprietary cybersecurity software
- **Current status:** Planning & Research

## Supported Versions

| Version | Security Support | Status |
|---|---|---|
| 0.1.0 | Not yet available | Planned |
| Future versions | To be defined | Planned |

The project is currently in the research and architectural planning phase. No production-ready software has been released.

## Security Principles

The project will be developed according to the following principles:

- Security by Design
- Privacy by Design
- Defense in Depth
- Least Privilege
- Secure Software Development
- Data Confidentiality and Integrity
- Data Minimization
- Responsible Artificial Intelligence
- Responsible Vulnerability Disclosure
- Continuous Security Improvement

## Reporting a Vulnerability

Security researchers and authorized users are encouraged to report potential vulnerabilities responsibly.

Where available, please use GitHub Private Vulnerability Reporting or contact BT Security LLC through an authorized private communication channel.

Vulnerability reports should include:

- Vulnerability description
- Affected software version
- Technical details
- Steps to reproduce the issue
- Potential security impact
- Suggested remediation, if available

Confidential vulnerability details must not be published through public GitHub Issues.

## Responsible Disclosure

Security researchers are requested to:

- Perform testing exclusively on authorized systems.
- Avoid accessing or modifying third-party data.
- Avoid disrupting production environments.
- Protect confidential investigation information.
- Allow reasonable time for investigation and remediation before public disclosure.

## Email and Attachment Security

The platform will be designed to handle potentially malicious emails and attachments securely.

Planned security controls include:

- Safe email parsing
- Attachment isolation
- File type validation
- File size restrictions
- Prevention of automatic attachment execution
- Protection against malicious HTML content
- Prevention of automatic remote content loading
- Secure file hash calculation
- Controlled processing of potentially malicious files

Suspicious attachments must not be executed outside authorized and isolated analysis environments.

## URL Analysis Security

Planned URL analysis controls include:

- URL validation
- Safe URL processing
- Protection against Server-Side Request Forgery (SSRF)
- Restrictions on internal network access
- Controlled redirect handling
- Isolation of malicious website analysis
- Protection against unauthorized external requests

Suspicious URLs must not be automatically opened in an unrestricted environment.

## Threat Intelligence Integration

Planned integrations include VirusTotal and urlscan.io.

External service integrations must follow these requirements:

- Secure API credential management
- Encrypted API communication
- API rate limit management
- Data minimization
- External submission authorization
- Protection of confidential investigation data
- Compliance with third-party service terms
- Verification of scan visibility and data retention policies

Confidential emails, attachments, private URLs and authentication tokens must not be submitted to external services without appropriate authorization.

Public scanning services may expose submitted information to third parties.

## Artificial Intelligence Security

AI-powered analysis will be developed with appropriate security and privacy controls.

Planned safeguards include:

- Prompt injection protection
- Treatment of email content as untrusted input
- Sensitive data anonymization
- Prevention of unauthorized information disclosure
- AI output validation
- Human oversight
- Protection of AI service credentials
- Evaluation of local AI processing
- Restrictions on automated actions

AI-generated findings must not be considered definitive evidence of malicious activity without independent validation.

## Data Protection and Privacy

The platform may process sensitive information, including:

- Email addresses
- Email headers and message contents
- Attachments
- IP addresses
- URLs and domain names
- File hashes
- Authentication information
- Investigation records
- Threat intelligence results

All collected information must be processed, stored and transmitted securely.

Planned data protection measures include:

- Encryption in transit and at rest
- Access control
- Data retention policies
- Secure data deletion
- Investigation data isolation
- Audit logging
- Sensitive data anonymization
- Compliance with applicable data protection requirements

Public demonstration materials must contain synthetic or appropriately anonymized information.

## Secure Development

Planned secure software development practices include:

- Source code security reviews
- Dependency vulnerability assessment
- Static Application Security Testing (SAST)
- Dynamic Application Security Testing (DAST)
- Software Composition Analysis (SCA)
- Secrets detection
- Functional and security testing
- Secure configuration management
- Vulnerability remediation
- Secure software update mechanisms

## Access Control

Future platform releases will evaluate and implement:

- Secure user authentication
- Multi-factor authentication (MFA)
- Role-based access control (RBAC)
- Least privilege access
- Secure session management
- Multi-tenant data isolation
- Administrative activity logging

## Acceptable Use

AI Phishing Detector & Investigator is intended exclusively for authorized defensive cybersecurity activities, including:

- Phishing detection
- Email security analysis
- Threat intelligence
- Incident response
- OSINT investigations
- Security research
- SOC operations
- Managed security services

Users must obtain appropriate authorization before processing confidential or third-party information.

## Security Limitations

Automated security assessments may contain false positives, false negatives or incomplete information.

Threat intelligence results may be outdated or inaccurate.

AI-generated explanations and recommendations require independent validation.

The platform is not intended to replace professional security analysis, antivirus, EDR, SIEM or digital forensic solutions.

## Source Code Protection

The software and its source code are proprietary and are not publicly available.

This public repository is dedicated to project documentation, development updates and demonstration materials.

Access to proprietary development resources is restricted to authorized individuals.

## Copyright

Copyright © 2026 BT Security LLC.

All rights reserved.
