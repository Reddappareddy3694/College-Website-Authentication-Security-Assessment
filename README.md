# College Website – Authentication Security Assessment

![Authorized Assessment](https://img.shields.io/badge/Assessment-Authorized-success)
![Tool](https://img.shields.io/badge/Tool-Burp%20Suite-orange)
![Focus](https://img.shields.io/badge/Focus-Authentication%20Security-blue)

## Overview

This repository documents a professor-authorized assessment of a college web application's login functionality. The assessment examined the password format displayed by the login page and the application's handling of repeated failed login attempts.

The work used Burp Suite Community Edition, including Proxy for request inspection and Intruder for controlled authentication testing.

> **Publication note:** The college's identity, domain, and server address are redacted from the evidence images. The report describes the findings without publishing credentials, student data, DOB payloads, cookies, or tokens.

## Findings at a Glance

| Finding | Observation | Security concern |
|---|---|---|
| Predictable password format | The login page displays `DDMMYYYY` as the password format | DOB-based secrets can be predictable or discoverable |
| Insufficient login throttling | During the authorized test, repeated failed attempts did not appear to trigger an effective cooldown | Increased exposure to automated password guessing |

These are assessment observations, not proof that an account was compromised. HTTP status codes alone do not establish successful authentication.

## Tools and Environment

- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite Intruder
- Firefox
- Kali Linux

## Methodology

1. Reviewed the login page and recorded the password format displayed by the application.
2. Intercepted and inspected the login request using Burp Suite Proxy.
3. Used Burp Suite Intruder for authorized, controlled testing of repeated authentication attempts.
4. Observed the application's HTTP responses and whether an effective cooldown or rate limit was apparent.
5. Documented the findings and prepared defensive recommendations.

Testing should remain within the written authorization's scope, accounts, time window, and request limits. Do not repeat testing against real student accounts or continue testing after the approved scope ends.

## Evidence

Four sanitized screenshots have been prepared in the project archive. They are not yet committed to this repository because the available GitHub connection supports text-file changes but not binary image uploads.

Planned evidence files:

1. `screenshots/01-proxy-interception.jpg` – Burp Suite Proxy request interception.
2. `screenshots/02-intruder-configuration.jpg` – Burp Suite Intruder request configuration.
3. `screenshots/03-intruder-results.jpg` – Intruder results with DOB payload values hidden.
4. `screenshots/04-login-page.jpg` – Login page with the identifying browser-tab title, college branding, and URL hidden; the DDMMYYYY password-format label remains visible.

The screenshots use flattened black redactions over the college domain, server IP, institution identifiers, DOB payloads, and sensitive request data. Upload the four image files from the supplied project archive to the `screenshots/` directory to make them appear here.
## Recommendations

- Stop using DOB or other personal information as a password.
- Require unique passwords and store them using a modern password-hashing scheme.
- Enforce server-side rate limiting across accounts and source signals.
- Apply progressive delays and risk-based challenges after repeated failures.
- Alert on suspicious authentication patterns.
- Offer multi-factor authentication.
- Avoid lockout designs that enable denial-of-service against a student's account.

## Authorization and Responsible Disclosure

The assessment was described as authorized by the concerned professor. Keep a copy of the written authorization and ensure it covers the exact testing methods and any public disclosure.

This repository is for documenting security findings and defensive improvements. It does not include credentials, student data, session material, or an attack script.

## Limitations

- The observed response codes and response lengths are not, by themselves, proof of a successful login.
- The absence of a visible cooldown in the tested scenario does not establish the absence of every possible server-side control.
- A formal severity rating requires validation of exploitability, scope, and business impact.

## Conclusion

The assessment identified a predictable DOB-based password format and insufficient visible throttling during repeated failed login attempts. The findings support improvements to password policy, rate limiting, monitoring, and multi-factor authentication.
