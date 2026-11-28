# References and Standards

The following authoritative resources inform the defensive recommendations in this case study. They are general references and do not independently prove that the assessed application violates a particular requirement.

1. **OWASP Authentication Cheat Sheet**  
   https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html  
   Guidance on authentication responses, login throttling, account lockout design, CAPTCHA as defense in depth, and password controls.

2. **MITRE CWE-307 – Improper Restriction of Excessive Authentication Attempts**  
   https://cwe.mitre.org/data/definitions/307.html  
   Weakness classification relevant when software does not sufficiently restrict repeated failed authentication attempts.

3. **NIST SP 800-63B-4 – Digital Identity Guidelines: Authentication and Authenticator Management**  
   https://pages.nist.gov/800-63-4/sp800-63b.html  
   Current guidance for password authenticators, password blocklists, password verifiers, and rate limiting.

4. **OWASP Top 10**  
   https://owasp.org/www-project-top-ten/  
   General web application security awareness and risk context.

## Mapping note

CWE-307 is a candidate mapping for the reported missing-throttling behavior, subject to confirmation. The visible `DDMMYYYY` label alone is not enough to assign a CWE to the password policy or to conclude that all users' passwords are their dates of birth.
