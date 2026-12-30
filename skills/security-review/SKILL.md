---
name: security-review
description: Check code against the OWASP Top 10:2025. Use when code handles input, login, permissions, files, secrets, dependencies or errors, and before a release.
---

# Security review (OWASP Top 10:2025)

Report file, line, attack and fix. This is a review aid, not a penetration test.

1. **Broken access control:** check ownership of each record on the server. Block SSRF by allow-listing outbound hosts.
2. **Security misconfiguration:** no default passwords, debug endpoints, open actuator or wildcard CORS with credentials.
3. **Software supply chain:** pin versions, scan dependencies, verify new package names.
4. **Cryptographic failures:** TLS, a password hash such as bcrypt or Argon2, no home-made crypto.
5. **Injection:** parameterise SQL and commands; encode output; reject `..` in file paths.
6. **Insecure design:** add rate and size limits; consider how the feature can be abused.
7. **Authentication failures:** use the framework; expire sessions; limit login attempts.
8. **Software or data integrity:** verify artifacts; do not deserialise untrusted objects.
9. **Logging and alerting:** log security events, never passwords or tokens.
10. **Mishandled exceptional conditions:** fail closed, roll back, hide internals from clients.
