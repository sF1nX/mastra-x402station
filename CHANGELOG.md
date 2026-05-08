# Changelog

## 0.1.0 - 2026-05-05

Initial standalone release.

- Ten Mastra tools wrapping x402station's pre-flight oracle: `x402StationPreflight`, `x402StationForensics`, `x402StationCatalogDecoys`, `x402StationAlternatives`, `x402StationWhatsNew`, `x402StationBuyCredits`, `x402StationCreditsStatus`, `x402StationWatchSubscribe`, `x402StationWatchStatus`, `x402StationWatchUnsubscribe`.
- `createX402StationTools(config)` bundles all ten tools with shared configuration (`account` / `privateKey` / `baseUrl` / `fetchImpl` / `timeoutMs`).
- Auto-signing of x402 payments via `@x402/fetch` against Base mainnet (`eip155:8453`) and Base Sepolia (`eip155:84532`).
- Client-side webhookUrl SSRF guard on `watch.subscribe` (HTTPS-only, no userinfo, rejects loopback / private / link-local / cloud-metadata / IPv6 ULA / NAT64 / 6to4 hosts) — defense-in-depth alongside the server-side guard at `/api/v1/watch`.
- Canonical-host allow-list on `baseUrl` (only `https://x402station.io` or `localhost` / `127.0.0.1` / `[::1]`).
- Forked from the closed Mastra monorepo PR #15804 (mastra-ai/mastra) per the maintainer's `publish standalone` guidance.
