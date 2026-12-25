<div align="center">

![Project banner](assets/banner.svg)

# VoIP Security Checklist

### Telephony Security  |  Project Case Study

**John Adetoye** · Marketing and CRM Automation · Business Growth Systems

![VoIP Security](https://img.shields.io/badge/VoIP_Security-34165C?style=for-the-badge) ![SIP](https://img.shields.io/badge/SIP-34165C?style=for-the-badge) ![TLS](https://img.shields.io/badge/TLS-34165C?style=for-the-badge) ![SRTP](https://img.shields.io/badge/SRTP-34165C?style=for-the-badge) ![Fail2ban](https://img.shields.io/badge/Fail2ban-34165C?style=for-the-badge) ![Monitoring](https://img.shields.io/badge/Monitoring-34165C?style=for-the-badge)

[Behance Portfolio](https://www.behance.net/arieldigital2024) · [GitHub Profile](https://github.com/Johnteejay) · [LinkedIn](https://www.linkedin.com/in/johnadetoye/)

</div>

---

## Project Snapshot

| | |
|---|---|
| **Project** | VoIP Security Checklist |
| **Category** | Telephony Security |
| **Built for** | Businesses running PBX and SIP systems without a security routine |
| **Role** | System design, workflow architecture, implementation notes |
| **Stack** | VoIP Security, SIP, TLS, SRTP, Fail2ban, Monitoring |
| **Focus** | Clear structure, reliable handover, follow up that does not depend on memory |

## The Problem

Phone systems are attacked quietly. Weak secrets, open ports and no spend limits turn into toll fraud bills that arrive after the damage.

This is the part buyers usually feel first. The tools are already there, but they are not connected into one clear journey, so work falls between people and systems.

## The Brief

Build a practical security checklist covering SIP secrets, firewall rules, encryption, toll fraud limits, updates, backups and monitoring.

## The Solution

The build is organised as one connected flow, so every step has an owner, a trigger and a next action.

```mermaid
flowchart LR
    N0["Internet"] --> N1["Firewall and Fail2ban"] --> N2["PBX Hardening"] --> N3["Spend Limits"] --> N4["Monitoring and Alerts"]
```

### How it works

1. **Internet** hands over cleanly to firewall and fail2ban.
2. **Firewall and Fail2ban** hands over cleanly to pbx hardening.
3. **PBX Hardening** hands over cleanly to spend limits.
4. **Spend Limits** hands over cleanly to monitoring and alerts.
5. **Monitoring and Alerts** closes the loop, so nothing is left waiting without a next step.

## What Was Delivered In This Project

- Hardening checklist
- Access control notes
- Encryption guidance
- Toll fraud safeguards
- Backup and monitoring routine

## Key Decisions

- Strong unique secrets on every extension
- International dialling limited by default
- Alerts before bills become surprises

## Implementation Notes

- Structure first, tools second. The workflow is mapped before any settings are touched.
- Every entry point creates a record, so progress can be checked at any stage.
- Names, numbers and credentials in examples are placeholders. Real secrets never belong in a repository.
- The system is designed to be adapted to the tools a business already uses, rather than forcing a full rebuild.

## Testing Checklist

- [ ] Review open ports
- [ ] Test failed login blocking
- [ ] Check spend limit alerts
- [ ] Restore a backup in a test

## Who This Helps

Businesses running PBX and SIP systems without a security routine. If your current setup depends on memory, inboxes and manual chasing, this structure shows how it can be organised into a system your team can actually follow.

## Related Work

- [CRM Lead Follow Up Automation](https://github.com/Johnteejay/crm-lead-follow-up-automation)
- [Business Website Lead Capture System](https://github.com/Johnteejay/business-website-lead-capture)
- [VoIP PBX Architecture Lab](https://github.com/Johnteejay/voip-pbx-architecture-lab)
- [Full portfolio on Behance](https://www.behance.net/arieldigital2024)

---

<div align="center">

**John Adetoye**

I help coaches, consultants and business owners turn attention into clients through digital marketing, CRM automation and connected business systems.

[Behance](https://www.behance.net/arieldigital2024) · [LinkedIn](https://www.linkedin.com/in/johnadetoye/) · johnadetoye8@gmail.com

</div>
