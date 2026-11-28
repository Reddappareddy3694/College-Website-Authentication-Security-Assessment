# Remediation Guide

## 1. Replace DOB-Based Passwords

- Stop using date of birth, registration numbers, or other personal data as passwords.
- Provide a secure password creation and reset flow.
- Encourage unique passwords and screen new passwords against commonly used or compromised passwords.
- Store passwords with a modern password-hashing algorithm and unique salts.

## 2. Add Server-Side Rate Limiting

- Enforce limits on the server; client-side delays alone are insufficient.
- Consider account, source network, device/session, and overall service signals.
- Use progressive delays or risk-based challenges after repeated failures.
- Avoid relying only on permanent account lockouts, which can be abused to deny service to legitimate users.

## 3. Improve Detection and Response

- Log failed authentication events without logging passwords or secrets.
- Alert on unusual failure rates and distributed guessing patterns.
- Protect logs and restrict access to them.
- Provide users with security notifications where appropriate.

## 4. Add Multi-Factor Authentication

Offer MFA, especially for accounts that expose academic, personal, or administrative information.

## 5. Password Policy and Account Recovery

- Prefer unique, user-selected passwords or securely generated initial credentials that users must replace.
- Do not use DOB, registration numbers, or other readily discoverable personal data as authentication secrets.
- Provide a secure account recovery process with appropriate identity verification and abuse controls.

## 6. Verify the Fix Safely

After changes are deployed, have an authorized tester validate the controls using designated test accounts and an agreed request limit. Confirm that throttling is enforced server-side and that legitimate users can still recover access.
