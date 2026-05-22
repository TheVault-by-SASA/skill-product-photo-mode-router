# Security: No Secrets

This repo is intended to be public.

It must not contain:

- API keys or tokens.
- `.env` files.
- Private client files.
- Private media.
- Local logs.
- Browser profiles, cookies, or credentials.
- Request or response dumps with private URLs.

This skill does not require secrets. If a secret is accidentally committed, revoke it immediately, remove it from git history, and rotate any affected credentials.

Run the scanner before publishing:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\check-no-secrets.ps1 -Path .
```
