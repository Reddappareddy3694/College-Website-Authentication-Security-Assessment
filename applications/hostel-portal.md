# Hostel Portal – Preliminary Authentication Assessment

## 1. Assessment Summary

| Field | Details |
|---|---|
| Application | College hostel-management web application |
| Functionality examined | Login authentication |
| Tools visible in evidence | Burp Suite Community Edition, Proxy, Intruder, Firefox, Kali Linux |
| Authorization | Tester reports professor approval covering this application; written scope and disclosure permissions not independently verified |
| Evidence date shown | 28 November 2026 |
| Status | Preliminary; evidence interpretation and owner-side validation remain outstanding |

## 2. Executive Summary

The tester supplied four screenshots showing the hostel portal login page, an intercepted login request, Intruder configuration, and Intruder results.

The screenshots support these limited observations:

- The login interface presents different login guidance for different user categories.
- The browser submits a login request using an HTTP POST request with username and password form parameters.
- The tester configured a bounded Intruder run containing 17 requests.
- The results view shows differing HTTP response codes and response lengths, including both 200 and 302 responses.

These observations do **not** establish that any login succeeded, that any account was compromised, or that the application lacks rate limiting. A redirect, status code, or response-length difference alone is not proof of authentication success.

## 3. Evidence-Based Observations

### Observation A – Login Workflow and Credential Handling

**What the screenshots show:** The login page contains username and password fields and category-specific login guidance. The intercepted request submits username and password parameters in the request body.

**Security relevance:** Authentication secrets should be handled securely in transit and should not be exposed in logs, screenshots, browser history, or public reports. The supplied screenshots also contain session- and account-related request areas that require careful privacy review.

**What is not established:** The screenshots do not demonstrate how passwords are stored server-side, whether transport security is correctly configured end-to-end, or whether the application's credential policy is secure.

### Observation B – Controlled Repeated-Request Test

**What the screenshots show:** Burp Intruder was configured for a 17-request test. The results table contains multiple response codes and response lengths.

**Security relevance:** Authentication endpoints should enforce server-side protections against repeated guessing, including rate limiting, progressive delays, monitoring, and risk-based challenges.

**What is not established:** The result table alone cannot establish whether a rate limit was absent, whether any response represented successful authentication, or whether a redirect was caused by an authentication outcome. Server-side logs or configuration and carefully scoped owner validation are needed.

## 4. Findings Status

| Candidate issue | Current status | Evidence needed before classifying as a vulnerability |
|---|---|---|
| Weak or predictable password policy | Not established | Owner-confirmed password policy; do not infer actual passwords from masked fields or test payloads |
| Missing or ineffective login rate limiting | Unconfirmed observation | Owner-side configuration/log review or a formally approved, controlled validation |
| Credential/session exposure in evidence | Sensitive request areas are visible; full privacy approval remains outstanding | Confirm every visible value is synthetic or permanently redact it before unrestricted publication |

No formal CVSS score or severity is assigned at this stage.

## 5. Defensive Recommendations

- Require unique passwords that are not based on dates of birth, registration numbers, or other personal information.
- Store passwords using a modern password-hashing scheme with unique salts.
- Enforce server-side rate limits and progressive delays for authentication attempts.
- Monitor repeated failures and suspicious patterns across accounts and source signals.
- Consider risk-based challenges and multi-factor authentication.
- Protect session identifiers and invalidate sessions appropriately.
- Ensure credentials and session material are excluded from application logs and public evidence.

## 6. Evidence and Privacy

Four hostel screenshots are published under `screenshots/`:

- [Hostel login screenshot](../screenshots/hostel-03-login-page-redacted.png)
- [Hostel Proxy interception](../screenshots/hostel-04-proxy-interception-redacted444444.png)
- [Hostel Intruder configuration](../screenshots/hostel-02-intruder-configuration-redacted22222.png)
- [Hostel Intruder results](../screenshots/hostel-01-intruder-results-redacted11111.png)

The images were visually reviewed. The hostel hostname remains visible in Burp window/title or target context, and the login screenshot displays application branding. These identifying details are retained by maintainer choice; keep them public only if the written authorization and public-disclosure approval explicitly permit it.

The Intruder-configuration screenshot also visibly contains date-like payload entries. Their origin and whether they are entirely synthetic have not been independently verified. Confirm that they are dummy test values and approved for publication; otherwise replace the published image with a permanently redacted copy.

Before publishing or replacing evidence, permanently redact:
- Student identifiers and account names
- Passwords and date-like values that could be personal or linked to real accounts
- Session cookies and authentication tokens
- CSRF/XSRF values and authorization headers
- Any other personal or sensitive request data

Do not assume that a filename containing "redacted" guarantees that every sensitive detail is concealed. Do not commit Burp project files, raw request/response exports, payload lists, or session data.

## 7. Authorization and Scope

The tester reports that the concerned professor approved assessment of both the student portal and hostel portal. Keep the written authorization and confirm that it covers the exact application, testing method, permitted accounts, request limits, time window, and public disclosure.

This report does not independently verify the authorization document or the application's owner-side configuration.

## 8. Conclusion

The supplied screenshots document a hostel-portal login workflow and a 17-request Intruder test. They are useful evidence of the assessment process, but they do not prove successful authentication, account compromise, a weak password policy, or missing rate limiting. The appropriate next step is owner-side validation and confirmation that all visible identifiers and payload entries are approved for public release.
