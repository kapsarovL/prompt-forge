# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in PromptForge, please report it privately.

**Do not** open a public GitHub issue for security vulnerabilities.

Send details to **opensource@prismaflux.dev**. We'll acknowledge receipt within 48 hours and work on a fix before disclosing publicly.

## What to Include

- A description of the vulnerability
- Steps to reproduce
- Potential impact
- Any suggested fixes (optional)

## Scope

This policy covers the PromptForge codebase and its dependencies. For vulnerabilities in third-party dependencies, please report them to the respective maintainers.

## Security Architecture

- **API keys and workspace content** — Stored in browser localStorage. AI requests are sent from the browser to the provider selected by the user.
- **Client-side encryption** — Optional AES-256-GCM + PBKDF2 encryption for stored API keys.
- **Server-side billing** — Paddle webhooks handle payment events. Neon Postgres stores Paddle customer records (which may include customer email and name), purchase records, and subscription records. The billing database does not store API keys or prompt workspace content.
- **Access session** — A server-managed `pf_session` cookie is used for purchase access; the current implementation stores a Paddle customer identifier in that cookie.
- **Analytics** — Vercel Analytics is included in the application layout. Review its provider documentation and the deployed configuration when assessing analytics data handling.
- **No general-purpose user accounts** — The application does not implement a conventional username/password account system; this does not mean the service has no server-side processing or stored billing data.
