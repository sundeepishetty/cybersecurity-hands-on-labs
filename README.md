# Cybersecurity Hands-on Labs

A practical, evidence-led cybersecurity engineering portfolio covering security monitoring, detection engineering, incident investigation, network analysis, vulnerability management, application security and automation.

> **Status:** Foundation created; labs are planned and will be implemented incrementally. A lab is only marked complete when its documented tests have been run and supporting evidence has been captured.

## Objectives

- Build and document repeatable, safe security engineering labs.
- Demonstrate the workflow from telemetry collection to detection, investigation and remediation.
- Publish reproducible configurations, queries, scripts, test cases and concise technical reports.
- Explain design decisions, limitations and lessons learned.

## Lab catalogue

| # | Lab | Focus | Planned tooling | Status |
|---|---|---|---|---|
| 01 | SIEM home lab | Centralised log collection, alerting and investigation | Wazuh, Linux/Windows VMs | Planned |
| 02 | Brute-force detection | Authentication telemetry and detection logic | Windows Event Logs, Sysmon, Wazuh | Planned |
| 03 | Phishing investigation | Email-header analysis and triage | Python, offline analysis | Planned |
| 04 | Network traffic analysis | Protocol analysis and suspicious traffic investigation | Wireshark, training PCAPs | Planned |
| 05 | Vulnerability management | Discovery, prioritisation, remediation and retest | Greenbone/OpenVAS | Planned |
| 06 | Web application security | Safe testing of common web vulnerabilities | OWASP Juice Shop, ZAP | Planned |
| 07 | Python log analyser | Parsing, enrichment and reporting | Python | Planned |

See [ROADMAP.md](ROADMAP.md) for delivery stages and [CONTRIBUTING.md](CONTRIBUTING.md) for the lab format.

## Repository structure

```text
01-wazuh-siem/
02-brute-force-detection/
03-phishing-investigation/
04-wireshark-traffic-analysis/
05-vulnerability-management/
06-owasp-juice-shop/
07-python-log-analyser/
evidence/
resources/
```

Each lab will include an objective, architecture, prerequisites, setup, implementation, test cases, expected results, evidence, cleanup and lessons learned.

## Safety and responsible use

- Run offensive or adversarial exercises only in isolated environments you own or are explicitly authorised to test.
- Use synthetic data, intentionally vulnerable applications and public training datasets.
- Never commit credentials, tokens, private keys, personal data, customer logs or confidential employer information.
- Sanitise screenshots, packet captures, hostnames and reports before publishing.
- Do not scan or test third-party systems without explicit written permission.
- Follow each tool's licence and usage requirements.

## Evidence standard

A lab is not complete merely because it has been configured. Completion requires reproducible setup instructions, documented tests, actual observed output, expected-versus-observed analysis, limitations and cleanup instructions.

## Disclaimer

This repository is for education and authorised defensive security testing. Example configurations are not represented as production-ready controls.
