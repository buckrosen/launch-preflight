# Launch Preflight — Live Production Security, OG Card & Broken-Link Auditor

**Live Auditor:** https://buckrosen.github.io/launch-preflight/
**Official MCP Registry:** `io.github.buckrosen/launch-preflight` (Streamable HTTP, zero auth)

Built for solo founders about to post their live URL on Show HN, Product Hunt, or Reddit:
- Audits real live HTTPS, `HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, and `Referrer-Policy` headers
- Scans public HTML for accidentally leaked live keys (`sk_live_`, `AIza`, `ghp_`, JWTs)
- Verifies live `og:image` HTTP status (catches 404 blank social launch cards!), TTFB, and broken homepage links
- Optional Pay-What-It's-Worth per-domain Fix Pack ZIP (`vercel.json`, `_headers`, `next.config.headers.mjs`, `head-meta-fix.html`, `og-image.svg`, `AGENT-FIX-PROMPT.txt`)
