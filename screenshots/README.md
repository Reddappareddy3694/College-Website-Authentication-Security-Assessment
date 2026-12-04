# Screenshot Evidence

Eight evidence images are published in this folder: four for the student (college) portal and four for the hostel portal.

## Student portal screenshots

1. `01-proxy-interception.jpg` – Burp Suite Proxy request interception.
2. `02-intruder-configuration.jpg` – Burp Suite Intruder request configuration.
3. `03-intruder-results.jpg` – Intruder results with sensitive payload values hidden.
4. `04-login-page.jpg` – Student login interface; the displayed `DDMMYYYY` password-format label remains visible.

## Hostel portal screenshots

1. `hostel-03-login-page-redacted.png` – Hostel login interface and visible application branding.
2. `hostel-04-proxy-interception-redacted444444.png` – Burp Suite Proxy interception.
3. `hostel-02-intruder-configuration-redacted22222.png` – Burp Suite Intruder configuration; date-like payload entries remain visible.
4. `hostel-01-intruder-results-redacted11111.png` – Intruder results with some sensitive request values obscured.

## Privacy and publication

The eight images were visually reviewed for this repository update. The hostel hostname remains visible in Burp window/title or target context, and the hostel login screenshot displays application branding. These identifying details are retained by maintainer choice. Keep them public only if the written authorization and public-disclosure approval explicitly permit it.

The hostel Intruder-configuration image visibly contains date-like payload entries. Their origin and whether they are entirely synthetic have not been independently verified. Confirm that they are dummy test values and approved for publication; otherwise replace the image with a permanently redacted copy before unrestricted public sharing.

Before publishing any replacement image, inspect it at full resolution and permanently redact student identifiers, account names, passwords, date-like values that could be personal or linked to real accounts, session cookies, authentication tokens, CSRF/XSRF values, authorization headers, and other personal or sensitive request data.

The student portal images also require normal full-resolution review before any future replacement or republication. Do not assume a filename containing "redacted" guarantees that every sensitive detail is concealed.

Do not upload unredacted originals, Burp project files, raw request/response exports, reusable payload lists, cookies, tokens, passwords, or student information.
