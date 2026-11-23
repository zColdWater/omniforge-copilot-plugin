# OmniForge Launch Audit Plugin for GitHub Copilot

Open-source Agent Plugins v1.0.0 bundle connecting GitHub Copilot CLI and Copilot Chat to the zero-auth **OmniForge Launch Audit** remote Streamable HTTP MCP server (`https://omnipulse-x402.appwrite.network/mcp`) plus the `pre-launch-security-audit` workflow skill.

## Included MCP Tools (Read-Only, Zero Authentication)

- `audit_website_security`: Audits HTTP security headers (CSP, HSTS, COOP, Permissions-Policy), RFC 9116 `/.well-known/security.txt`, exposed `.env`/`.map` paths, and client-side API keys leaked in JavaScript bundles.
- `audit_email_deliverability`: Checks SPF 10-lookup limits, DKIM public keys, DMARC `p=quarantine`/`p=reject` enforcement, MX records, and BIMI indicators.
- `audit_ai_search_readiness`: Evaluates `/llms.txt`, `robots.txt` AI crawler rules (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`), and Schema.org JSON-LD entity graphs.
- `check_brand_launch_readiness`: Queries 78-TLD RDAP domain availability and namespace conflicts.
- `run_full_launch_audit`: Runs all four pre-launch checks in parallel and returns a unified readiness score and remediation checklist.

## Included Skill

- [`skills/pre-launch-security-audit/SKILL.md`](skills/pre-launch-security-audit/SKILL.md): Step-by-step pre-launch repository and live-endpoint audit workflow for Next.js, Vite, Astro, SvelteKit, Remix, Cloudflare Workers, and Node.js services.

## Related Open-Source Repositories

- MCP Server Source: https://github.com/zColdWater/mcp-launch-audit
- GitHub Action CI Gate: https://github.com/zColdWater/vibeshield-action

## License

MIT — see [LICENSE](LICENSE).
