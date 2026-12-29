---
name: java-code-review
description: Review Java or Spring Boot changes for bugs, security problems and missing tests. Use when the user asks to review code, a diff or a pull request in Java.
---

# Java code review

Read the diff, then the code around it and its callers.

## Look for, in this order

1. Wrong behaviour: off-by-one, null handling, `equals` versus `==`, integer overflow, money in `double`.
2. Security: string-built SQL, missing authorisation checks, secrets in code, unsafe file paths.
3. Data: missing or misplaced `@Transactional`, self-invocation that skips it, N+1 queries.
4. Concurrency: mutable state in singleton beans, check-then-act races.
5. Resources: unclosed streams, missing timeouts on outbound calls.
6. Tests: new behaviour with no test.

## Report

For each finding give the file and line, what goes wrong, an input that triggers it, and the fix.
Order by severity. Leave style to the formatter.
If you find nothing significant, say so. Do not invent findings.
