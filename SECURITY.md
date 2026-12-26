# Security Policy

## Scope

This repository is no longer actively updated and does not reflect the code that runs in production.

**We no longer accept vulnerability reports based on the code in this repository.** This includes findings from:

- Manual, automated, or AI-assisted review of this source code
- Local or self-hosted copies of this repository

## Report Requirements

All reports must be verified against Dub's production API (e.g. `https://api.dub.co`). Please include:

- Steps to reproduce the issue in production, with the exact requests and responses
- The date and time (UTC) of your test, and the workspace ID you used
- The impact you were able to demonstrate

Only test with accounts, workspaces, and data that you own. If you come across someone else's data, stop testing, do not save or share it, and let us know right away.

## Penetration Testing

Larger-scale penetration testing requires written approval from our team **before** you start. This includes automated scanning, fuzzing, load or denial-of-service testing, and any other high-volume testing.

To request approval, email security@dub.co with your proposed scope, methods, dates, test accounts, and source IP addresses.

## Reporting a Vulnerability

To report a vulnerability, send an email to security@dub.co.

For reports that meet the requirements above, we will respond within 48 hours acknowledging your report with details about next steps and potential rewards/compensation for responsible disclosure. Reports that do not meet these requirements may be closed without a response.
