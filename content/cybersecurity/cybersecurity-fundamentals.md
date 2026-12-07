---
title: Cybersecurity Fundamentals
date: '2026-12-07'
description: Understand risk and the confidentiality, integrity, and availability
  of information.
---

*Category: [[cybersecurity/index|Cybersecurity]]*

Cybersecurity protects digital systems, networks, and information from unwanted access, disruption, or damage. A security program should consider the people who use technology, the software they depend on, and the processes that support both.

## Three security goals

The confidentiality, integrity, and availability model (CIA triad) helps explain what must be protected.

| Goal | Meaning | Example control |
|---|---|---|
| Confidentiality | Limit access to authorized people | Account permissions |
| Integrity | Preserve trustworthy data | Change review |
| Availability | Keep resources usable | Tested backups |

A system can fail one goal while meeting another. For example, a private file that becomes corrupted is confidential but no longer reliable.

## Risk and controls

An asset is something valuable, such as a database or account. A threat is a possible cause of harm, while a vulnerability is a weakness that can be exploited. Security controls reduce the likelihood or impact of harmful events.

A student publishing a project should avoid adding private API keys to a public repository, enable account protection, and keep tools updated. These controls address different risks rather than depending on a single defense.

## A practical checklist

- Identify valuable accounts and information.
- Limit permissions to what people actually need.
- Maintain updates and recoverable backups.
- Know how to report suspicious activity.

Security is an ongoing process. When designing a new feature, consider what an unauthorized user could read or modify. Review [[cybersecurity/common-cyber-threats|Common Cyber Threats]] to identify likely risks and [[cybersecurity/encryption|Encryption]] to understand one method of protecting information.

Software quality includes security, so these ideas should be part of the [[software-tools/software-development-life-cycle|Software Development Life Cycle]] rather than postponed until release.

## Related Topics

- [[cybersecurity/authentication-password-security|Authentication and Password Security]]
- [[software-tools/git-and-github|Git and GitHub]]

## Sources

- [National Institute of Standards and Technology (NIST). Security Glossary](https://csrc.nist.gov/glossary/term/security)
- [Cybersecurity and Infrastructure Security Agency (CISA). Four Easy Ways to Stay Safe Online](https://www.cisa.gov/sites/default/files/2024-09/Secure-Our-World-4-Easy-Ways-Stay-Safe-Online-Tip-Sheet.pdf)

See the [[references|References]] page for the full source index.
