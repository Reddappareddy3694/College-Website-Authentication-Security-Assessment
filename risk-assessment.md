# Risk Assessment

## Scope of this assessment

This is a preliminary qualitative assessment based on the tester's description and the published, sanitized evidence. It is not a penetration-test certification, a formal CVSS score, or confirmation of account compromise.

## Finding 1 – Advertised DOB-formatted password

**Observed fact:** The login page displays the password format as `DDMMYYYY`.

**What this supports:** The interface communicates a date-formatted password convention.

**What it does not prove:** The screenshot alone does not establish that every account uses the account holder's actual date of birth, that DOBs are known to an attacker, or that a particular account can be accessed.

**Potential security concern:** If DOB values are used as authentication secrets, they are predictable personal data and are weaker than unique, user-selected secrets.

**Preliminary risk:** Needs validation. Do not assign a severity from the screenshot alone.

**Suggested classification:** No CWE is assigned based only on the visible format. Confirm the underlying credential policy with the application owner before mapping this finding to a weakness category.

## Finding 2 – No effective cooldown observed during the test

**Observed fact:** The tester reports that repeated failed login attempts made with Burp Suite Intruder did not appear to trigger an effective cooldown in the tested scenario.

**Potential security concern:** If the server does not sufficiently limit failed authentication attempts, online password guessing becomes easier.

**Potential impact:** Increased exposure to automated guessing, particularly if weak or predictable passwords are also in use.

**Preliminary classification:** CWE-307, Improper Restriction of Excessive Authentication Attempts, may be applicable if the owner confirms that the server does not adequately restrict repeated failed authentication attempts.

**Preliminary risk:** Potentially significant, but final severity depends on the number of attempts permitted, account protections, monitoring, MFA, password policy, and the business impact of account compromise.

## CVSS status

**CVSS score: Not assigned.**

A defensible CVSS score requires verified details about attack vector, attack complexity, privileges required, user interaction, scope, and confidentiality/integrity/availability impact. Those details are not established by the current evidence.

## Evidence needed for final severity

- Owner-side confirmation of authentication throttling configuration and logs.
- Confirmation of whether the DOB convention is actually used as the account password.
- Confirmation of the affected account types and data sensitivity.
- Details of compensating controls, including MFA and detection.
- A bounded retest using designated test accounts after remediation.

## Overall conclusion

The current evidence supports documenting two authentication design concerns for owner review. It does not support claiming that an account was compromised, that every account is vulnerable, or that a specific CVSS severity has been proven.
