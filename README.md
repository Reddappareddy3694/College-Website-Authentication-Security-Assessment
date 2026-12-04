# College Website – Authentication Security Assessment

![Assessment Documentation](https://img.shields.io/badge/Assessment-Documentation-blue)
![Tool](https://img.shields.io/badge/Tool-Burp%20Suite-orange)
![Focus](https://img.shields.io/badge/Focus-Authentication%20Security-blue)

## Overview

This repository documents authentication-security assessments of two college web applications: a student portal and a hostel portal. The tester reports that a professor approved the assessments; the written authorization, scope, and disclosure permissions are not independently verified here. The work uses Burp Suite Community Edition, including Proxy for request inspection and Intruder for controlled testing within the reported scope.

> **Publication note:** Identifying details are generally withheld in the written reports. The hostel hostname remains visible in Burp window/title or target context, and the hostel login screenshot displays application branding. The Intruder-configuration screenshot also contains date-like payload entries whose origin and synthetic nature have not been independently verified. These details should remain public only if written authorization and public-disclosure approval permit them and the payload values are confirmed to be synthetic. Do not publish student identifiers, credentials, personal date-of-birth values, session cookies, CSRF/XSRF tokens, authorization headers, raw Burp exports, or reusable payload lists.

## Applications

| Application | Documentation | Current evidence status |
|---|---|---|
| Student portal | [Student portal vulnerability assessment](vulnerability-report.md) | Preliminary observations; screenshots are in `screenshots/` |
| Hostel portal | [Hostel portal preliminary assessment](applications/hostel-portal.md) | Preliminary observations only; screenshots are published |

## Findings at a Glance

### Student portal

- The login page displayed a `DDMMYYYY` password format. This does not prove every account uses its actual date of birth as its password.
- During the tester's reported controlled repeated-failure test, no effective visible cooldown was apparent. Owner-side validation is still appropriate.

### Hostel portal

- The supplied screenshots show a login workflow and an intercepted POST request containing username and password form parameters.
- The tester configured a 17-request Intruder run. The results view shows differing HTTP response codes and response lengths.
- These results do not, by themselves, prove successful authentication or missing rate limiting. See the [hostel portal assessment](applications/hostel-portal.md).

## Detailed Documentation

- [Student portal vulnerability assessment](vulnerability-report.md)
- [Hostel portal preliminary assessment](applications/hostel-portal.md)
- [Assessment methodology](methodology.md)
- [Preliminary risk assessment](risk-assessment.md)
- [Remediation guide](remediation.md)
- [References and standards](references.md)
- [Responsible disclosure timeline](disclosure-timeline.md)

## Tools and Environment

- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite Intruder
- Firefox
- Kali Linux

## Methodology

1. Review each login page and record only security-relevant information displayed to users.
2. Inspect authentication requests with Burp Suite Proxy while excluding secrets and personal information from retained evidence.
3. Use Burp Suite Intruder only within the approved scope and request limits.
4. Interpret response codes and lengths cautiously; neither alone proves authentication success or absence of server-side controls.
5. Document evidence gaps and seek owner-side validation before assigning severity.
6. Sanitize evidence and verify every exported image at full resolution before publication.

Testing must remain within the written authorization's scope, accounts, time window, and request limits. Do not repeat testing against real student accounts or continue testing after the approved scope ends.

## Student Portal Evidence

**Privacy note:** Confirm that each screenshot contains no visible student identifiers, credentials, session cookies, CSRF/XSRF tokens, or other sensitive data before public sharing.

**1. Student login page**

![Student portal login page](screenshots/04-login-page.jpg)

**2. Burp Proxy interception**

![Student portal Proxy interception](screenshots/01-proxy-interception.jpg)

**3. Burp Intruder configuration**

![Student portal Intruder configuration](screenshots/02-intruder-configuration.jpg)

**4. Burp Intruder results**

![Student portal Intruder results](screenshots/03-intruder-results.jpg)

## Hostel Portal Evidence

### Hostel Portal Screenshots

**Privacy note:** The four hostel images have been visually reviewed. The hostname remains visible in Burp window/title or target context, and the login screenshot displays application branding. The Intruder-configuration screenshot also contains date-like payload entries whose origin and synthetic nature have not been independently verified. Keep these details public only if written authorization and public-disclosure approval permit them; confirm the payload entries are synthetic or redact them before unrestricted publication.

**1. Hostel login page**

![Hostel login page](screenshots/hostel-03-login-page-redacted.png)

**2. Burp Proxy interception**

![Hostel Proxy interception](screenshots/hostel-04-proxy-interception-redacted444444.png)

**3. Burp Intruder configuration**

![Hostel Intruder configuration](screenshots/hostel-02-intruder-configuration-redacted22222.png)

**4. Burp Intruder results**

![Hostel Intruder results](screenshots/hostel-01-intruder-results-redacted11111.png)

## Authorization and Responsible Disclosure

The tester reports that the concerned professor approved both assessments. Retain the written authorization and confirm it covers each application's testing methods and public disclosure. Do not assume that permission to test automatically permits publication of institutional names, domains, screenshots, or technical identifiers.

This repository is for documenting security observations and defensive improvements. It must not contain credentials, student personal data, session material, raw request/response exports, or attack scripts.

## Limitations

- The student-portal password-format label does not prove every account uses its actual date of birth as its password.
- The hostel-portal Intruder results do not establish successful authentication or missing rate limiting.
- The absence of a visible cooldown in a bounded test does not establish the absence of every possible server-side control.
- A formal severity rating requires validation of exploitability, scope, and business impact.
- The public hostel screenshots retain identifying details and date-like payload entries; their authorization and synthetic nature must be confirmed before unrestricted publication.

## Conclusion

The repository documents two separate preliminary authentication-assessment tracks. Findings are kept evidence-based and are not presented as confirmed vulnerabilities. Further owner-side validation and privacy/disclosure approval are required before making stronger claims or treating all published screenshots as safe for unrestricted public sharing.
