# Screenshot Evidence Checklist

Place only publication-approved, permanently redacted screenshots in this folder.

Suggested filenames:

1. `01-intruder-configuration.png` – Intruder request configuration.
2. `02-intruder-results.png` – Sanitized result table.
3. `03-proxy-interception.png` – Sanitized intercepted request.
4. `04-login-page.png` – Login page showing the advertised password format.

Before adding screenshots, check every visible area, including browser address bars, window titles, request headers, request bodies, result tables, payload columns, response panes, status bars, and image metadata.

Redact registration numbers, DOB payloads, passwords, session cookies, CSRF/XSRF tokens, authorization headers, student names, and other personal information. Also redact the domain and server IP unless written permission explicitly allows identifying the college publicly.

Use opaque, permanent black redaction on a flattened copy. Do not upload the original unredacted image or an editable overlay.

The screenshots provided during preparation still expose the live college domain and/or server IP, and the Intruder results include DOB payload values. The login-page screenshot identifies the live institution. They are therefore not included in this public repository update. Add them only after the additional redactions and publication approval.
