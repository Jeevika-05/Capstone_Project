# ADR-0011: Frontend stack — React + Vite dashboard; Expo wallet with a shared `wallet-core`

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Software Engineering lead (owner), Cybersecurity lead (wallet security)

## Context

There are two user interfaces:

* one web dashboard with three role views;
* a mobile wallet that must run on a real phone via **Expo Go**, because Flutter and native toolchains are unavailable.

Wallet logic must also run headless in CI for the end-to-end test.

Versions checked on 2026-11-27: react 19.3, vite 8.4, expo 58.1, react-native 0.88, `@tanstack/react-query` 5.108, tailwindcss 4.3, react-router 8.5.

## Decision

**Dashboard (`apps/dashboard`)**

* React 19 + Vite + TypeScript (strict).
* React Router, with role-guarded route trees: `/fiduciary/*`, `/cm/*`, `/board/*`.
* TanStack Query for server state; Tailwind CSS for styling; Recharts for operator metrics; a QR-code component for consent requests.
* The Board view uses `packages/crypto` in the browser for share computation and decryption.
* **Testing:** Vitest + Testing Library, plus Playwright for UI e2e. Playwright browsers are installed into the project cache via `npx playwright install chromium`; that is a per-user download, and we will confirm it with the user before running it.
* Security: strict CSP (no inline scripts), no `dangerouslySetInnerHTML`; the API base URLs come from `VITE_*` env vars.

**Wallet (`apps/wallet`)**

* Expo SDK — **whichever version the Expo Go app on the demo phones supports** (expected SDK 58), with React Native and TypeScript and Expo Router.
* Expo modules available in Expo Go: `expo-secure-store` (seed), `expo-crypto` (`getRandomValues` polyfill), `expo-camera` (QR scanning), `expo-sharing` and `expo-file-system` (evidence export), `expo-local-authentication` (stretch: biometric gate).
* All protocol logic lives in **`packages/wallet-core`**. It is platform-neutral TypeScript that depends on `packages/protocol` and `packages/crypto`, with an injected `KeyStore`, `Storage`, `Http` and `Clock`. The app is a thin UI over it.
* **No WASM, no native crypto modules.** noble runs on Hermes (BigInt and TextEncoder are supported).

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| Next.js dashboard | SSR, routing | Server runtime not needed; SSR complicates the in-browser Board key handling |
| Three separate dashboards | Isolation | Violates the scope (one dashboard) |
| Flutter wallet | Good UI performance | Not installed; Dart cannot share the TS protocol code |
| Bare React Native / custom dev client | Native modules (quick-crypto, secure enclave) | Needs Android Studio / Xcode builds; loses the zero-install Expo Go demo |
| PWA wallet instead of a mobile app | No app store; easy | Brief requires a mobile app; weaker secure storage |

## Consequences

* The e2e test drives `wallet-core` directly, so CI needs no phone or emulator. UI-level wallet testing is a manual checklist plus Expo web smoke tests.
* The phone must reach the laptop's LAN IP. `PUBLIC_HOST` config and a README troubleshooting section are needed; Windows Firewall may prompt, and we will tell the user.
* **Risk:** Metro + npm workspaces + ESM-only noble packages. M0 includes a spike that renders a signature computed with noble in Expo Go before M6 starts.
