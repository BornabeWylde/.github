# Security Policy

## Supported Versions

Security fixes are provided for the **latest published release** (`vX.Y.Z`) on GitHub Releases for each public **BornabeWylde** repository.

## Reporting a Vulnerability

Please **do not** report security vulnerabilities in public GitHub Issues, Discussions, or Discord.

Instead, report vulnerabilities privately using **GitHub Security Advisories**:
1. Open the affected repository on GitHub.
2. Go to the **Security** tab → **Advisories** → **Report a vulnerability**.
3. Include affected version, reproduction steps, and potential impact.

If Private Vulnerability Reporting is not enabled on a specific repository, reach out to a maintainer privately via [Discord](https://discord.gg/EmadSpC82h) *(do not post exploit details publicly)*.

## Privacy & Telemetry Commitment

- **Zero silent telemetry:** Public BornabeWylde apps, extensions, and tools do not phone home, track usage, or collect analytics.
- **Scrubbed diagnostics:** Built-in diagnostics exports (`Copy / Export Diagnostics`, `--diagnostics`, or `/diag`) automatically strip tokens, passwords, cookies, API keys, IPs, emails, usernames, and home directory paths before export.
- **Secret hygiene:** Never commit `.env` files, tokens, or private keys.
