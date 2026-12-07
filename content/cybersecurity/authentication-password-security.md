---
title: Authentication and Password Security
date: '2026-12-07'
description: Protect accounts using unique passwords, MFA, and authorization checks.
---

*Category: [[cybersecurity/index|Cybersecurity]]*

Authentication checks a user's claimed identity. Authorization determines which resources an authenticated user may access. The two concepts work together but have different responsibilities. Signing in to an application does not mean a person has permission to view every user's records.

## Authentication methods

Authentication can use something a person knows, such as a password; something a person possesses, such as a security key; or a biometric characteristic. Multifactor authentication (MFA) combines factors so a stolen password is less likely to be sufficient for an attacker.

Passkeys and compatible security keys can provide phishing-resistant authentication. Some services also support authenticator apps or codes. The available options depend on the service and device.

## Practical account protection

- Generate a unique, long password for each account using a password manager.
- Enable MFA, choosing phishing-resistant options where available.
- Store recovery codes securely and separately from ordinary passwords.
- Reject unexpected requests for approval and verify unusual login alerts through official channels.

## Example: a student project

A web application that stores private study notes should check the user's session before returning data. It must also confirm that the requested note belongs to the signed-in account. Hiding someone else's note in the interface is not sufficient because a client might still request it directly.

Developers should never publish secrets, password records, or recovery codes in public repositories. Keep authentication and authorization on the trusted backend and use established libraries or managed services when appropriate.

This subject connects to [[web-development/frontend-backend|Frontend and Backend Development]], where requests cross trust boundaries, and [[cybersecurity/common-cyber-threats|Common Cyber Threats]], where compromised accounts can lead to larger incidents.

## Related Topics

- [[cybersecurity/encryption|Encryption]]
- [[software-tools/git-and-github|Git and GitHub]]

## Sources

- [Cybersecurity and Infrastructure Security Agency (CISA). Four Easy Ways to Stay Safe Online](https://www.cisa.gov/sites/default/files/2024-09/Secure-Our-World-4-Easy-Ways-Stay-Safe-Online-Tip-Sheet.pdf)
- [CISA. Counter-Phishing Recommendations for Non-Federal Organizations](https://www.cisa.gov/sites/default/files/publications/Capacity_Enhancement_Guide-Counter-Phishing-Recommendations_for_Non-Federal_Organizations_0.pdf)
- [MDN Web Docs. Introduction to the Server Side](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/First_steps/Introduction)

See the [[references|References]] page for the full source index.
