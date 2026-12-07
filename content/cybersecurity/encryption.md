---
title: Encryption
date: '2026-12-07'
description: Distinguish encryption, hashing, and the role of keys in protecting information.
---

*Category: [[cybersecurity/index|Cybersecurity]]*

Encryption changes readable information into encoded data using a cryptographic algorithm and key. Authorized parties use the appropriate key to access the original information. It helps protect confidentiality when devices, files, or network traffic are exposed.

## Types of encryption

**Symmetric encryption** uses a shared secret key for encryption and decryption. It is commonly used to protect large quantities of data. Both parties need a secure way to manage the key.

**Asymmetric encryption** uses a pair of related keys. A recipient's public key can participate in protecting information that the recipient can recover using the corresponding private key. Real systems frequently combine asymmetric and symmetric methods.

## Related concepts

| Technique | Purpose |
|---|---|
| Encryption | Protect information from unauthorized reading |
| Hashing | Create a fingerprint of input; not a reversible encryption method |
| Digital signature | Help verify authenticity and integrity |

Passwords should not be stored as readable text. Secure services use specialized password-hashing methods with salts to make stolen password records more difficult to misuse.

## Practical situation

When a browser connects to a website with HTTPS, TLS protects the connection against many forms of observation and interference. However, connection encryption does not prove that a website is honest. A malicious site can also use HTTPS.

Encryption is only as useful as its key management. If a private key becomes exposed or a device is already compromised, encryption alone cannot solve the problem. Use established libraries and services rather than inventing cryptographic algorithms.

Encryption supports confidentiality in [[cybersecurity/cybersecurity-fundamentals|Cybersecurity Fundamentals]]. It complements [[cybersecurity/authentication-password-security|Authentication and Password Security]], which determines who may access protected information.

## Related Topics

- [[web-development/frontend-backend|Frontend and Backend Development]]
- [[cybersecurity/common-cyber-threats|Common Cyber Threats]]

## Sources

- [NIST. Encryption Glossary](https://csrc.nist.gov/glossary/term/encryption)
- [National Institute of Standards and Technology (NIST). Security Glossary](https://csrc.nist.gov/glossary/term/security)

See the [[references|References]] page for the full source index.
