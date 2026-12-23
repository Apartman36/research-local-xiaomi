# Security Policy

## Reporting a Vulnerability

If you discover a security issue in this repository, do not open a public issue with sensitive details.
Report it privately via GitHub Security Advisories on this repository.

## Secret Handling

- Never commit `.env` files, API keys, or local run outputs under `runs/`.
- Keep `XIAOMI_MIMO_API_KEY` in local environment variables or an untracked `.env` file.
- Treat fetched web pages and external tool output as untrusted input.
