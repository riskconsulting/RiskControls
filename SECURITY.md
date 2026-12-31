# Security Policy

## Scope

**RiskControl OS** is a static, client-side HTML/CSS/JavaScript application. It does not include a backend server, database, authentication system, or telemetry/analytics collection.

The only external network requests made by the application are Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`) for typography (`Outfit`, `Plus Jakarta Sans`, `JetBrains Mono`) and outbound links in the global navigation bar.

## Supported Versions

| Version | Supported |
|---|---|
| v4.x (`main`) | Yes |
| Earlier versions | No |

## Reporting a Vulnerability

If you discover a security vulnerability (for example, a DOM XSS issue when rendering risk/control fields or an unsafe external resource), please report it responsibly:

1. **Do not** open a public issue with exploit details.
2. Report privately via **GitHub Security Advisories** (`Security` tab → `Report a vulnerability`) if enabled, or contact the maintainer through [rohitmuchhal.com](https://rohitmuchhal.com).
3. Include a clear description, steps to reproduce, and potential impact.

## Security Considerations for Self-Hosters

- If modifying the embedded dataset (`RISKS`, `FRAMEWORKS`, etc.) with untrusted external input, ensure values are escaped/sanitized before rendering via `innerHTML`.
- If deploying in an air-gapped or strict CSP environment, self-host the fonts or rely on the built-in system font fallbacks.
