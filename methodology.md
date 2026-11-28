# Assessment Methodology

## Objective

Evaluate the observable security controls around the college application's login workflow, specifically the advertised password format and handling of repeated failed authentication attempts.

## Authorization and boundaries

The tester reports that the assessment and public reporting were approved by the concerned professor. This repository does not independently verify the authorization document. Testing must remain limited to the exact written scope, approved accounts, time window, and request limits.

Do not test real student accounts without explicit authorization from the system owner. Do not publish credentials, personal data, payload lists, session material, or reusable attack automation.

## Tools

- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite Intruder
- Firefox
- Kali Linux

## High-level procedure

1. Review the login page and record only security-relevant information displayed to users.
2. Use Burp Suite Proxy to inspect the authentication request while excluding secrets and personal information from retained evidence.
3. Use Burp Suite Intruder only within the approved test scope to perform controlled repeated-failure testing.
4. Compare observable responses and determine whether a rate limit, delay, challenge, or cooldown becomes apparent.
5. Stop when the approved test limit is reached, if service stability is affected, or if any unexpected access occurs.
6. Sanitize evidence and document limitations before publication.

This document intentionally does not provide payload lists, request templates, target-specific parameters, or brute-force instructions.

## Evidence handling

- Keep original evidence in access-controlled storage.
- Create separate flattened copies for publication.
- Permanently redact account identifiers, DOB values, passwords, cookies, CSRF/XSRF tokens, authorization headers, domain names, IP addresses, and other identifying information unless the written disclosure approval explicitly permits publication.
- Verify the final exported image at full resolution before committing it.
- Never publish Burp project files, raw request/response exports, HAR files, or session data.

## Interpretation and limitations

An HTTP status code, response length, or redirect alone does not prove authentication success or failure. The screenshots available for this case study demonstrate the testing workflow, but do not independently prove that a valid account was compromised or that every server-side defense was absent.

A definitive conclusion about rate limiting should be based on server-side configuration or owner-side logs where possible, in addition to controlled black-box observations.
