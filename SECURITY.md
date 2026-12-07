# Security Policy

## Reporting a Vulnerability

If you discover a security issue in the Hearem MCP server (`https://mcp.hearem.cc/mcp`), please report it privately to:

- **Email:** support@sharcotech.org

Please include reproduction steps and any relevant request details (without sharing personal access tokens). We will acknowledge receipt promptly and coordinate remediation.

## Security Architecture Summary

- **Transport:** HTTPS-only Streamable HTTP (`https://mcp.hearem.cc/mcp`).
- **Authentication:** OAuth 2.1 with PKCE, dynamic client registration, rotating refresh tokens, and revocation via your MCP client's connector settings.
- **Media delivery:** Generated audio is stored in private object storage and delivered via encrypted 24-hour time-limited grants supporting HTTP Range requests.
- **Minimal logging:** Anti-abuse tool call logs expire after 180 days and exclude submitted text, URLs, email addresses, and access tokens.
