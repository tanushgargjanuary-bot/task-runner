# Security Policy

## Reporting a Vulnerability

Please do not report security vulnerabilities or expose OAuth tokens, secrets, or credentials in public issues.

Use GitHub's private vulnerability reporting flow:

1. Open the repository's **Security** tab.
2. Select **Advisories**.
3. Select **Report a vulnerability**.

Include a description of the issue, affected files, reproduction steps, and sanitized logs with all tokens and credentials removed.

## Security Hygiene

- Never commit `token.json` or Google OAuth credentials to git.
- Store runtime tokens only in GitHub Actions secrets (e.g., `AUTH_TOKEN`) or local environment variables.
- If a token is suspected compromised, revoke it immediately in Google Account security settings and rotate the secret.
