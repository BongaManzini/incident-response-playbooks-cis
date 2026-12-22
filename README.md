# Incident Response Playbooks & CIS Hardening

**Discipline:** Cybersecurity

This repository provides NIST SP 800-61 Rev 2 incident response playbooks paired with an automated CIS Benchmark Level 2 auditor for Linux hosts. It documents repeatable containment steps for common enterprise incidents and includes scripts to check host compliance and generate scorecards.

## Features

- **Enterprise Ransomware Containment** (`Playbook-01-Enterprise-Ransomware-Containment.md`): Containment procedures for double-extortion ransomware incidents.
- **Business Email Compromise & O365 Account Takeover** (`Playbook-02-Business-Email-Compromise-and-O365-Account-Takeover.md`): Response steps for Adversary-in-the-Middle (AiTM) phishing and Microsoft 365 session revocation.
- **Supply-Chain & CI/CD Poisoning** (`Playbook-03-Supply-Chain-and-CI-CD-Poisoning.md`): Investigation and remediation steps for compromised GitHub Actions workflows and poisoned dependencies.
- **CIS Level 2 Linux Auditor** (`CIS-Hardening-Automation/`): Host inspection script (`cis_level2_auditor.sh`) and compliance scorecard generator (`cis_benchmark_reporter.py`).
- **Response Metrics**: Covers Mean Time to Detect (MTTD) via Sigma and SIEM alerting rules, Mean Time to Acknowledge (MTTA) via SOAR alert queuing, and Mean Time to Contain (MTTC) via pre-scripted PowerShell and Bash quarantine commands.

## Stack

- **Shell** (`cis_level2_auditor.sh`, Bash containment commands)
- **Python** (`cis_benchmark_reporter.py`)
- **PowerShell** (quarantine commands referenced in playbooks)
- **Markdown** (NIST SP 800-61 Rev 2 playbooks)

## Running locally

This repository contains Markdown playbooks at the root and standalone auditing scripts in `CIS-Hardening-Automation/` without a root build or dependency manifest.

- Open `Playbook-01-Enterprise-Ransomware-Containment.md`, `Playbook-02-Business-Email-Compromise-and-O365-Account-Takeover.md`, or `Playbook-03-Supply-Chain-and-CI-CD-Poisoning.md` directly to review or execute the incident response procedures.
- To audit a Linux host, check `CIS-Hardening-Automation/README.md` and run `cis_level2_auditor.sh` and `cis_benchmark_reporter.py` from `CIS-Hardening-Automation/`.
