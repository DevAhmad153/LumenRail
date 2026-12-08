<div align="center">
  <img src="https://raw.githubusercontent.com/LumenRail/LumenRail/main/public/lumenrail-banner.svg" alt="LumenRail" width="100%" />

  <h1>LumenRail</h1>
  <h3>Payment infrastructure for the Stellar network</h3>

  <p>
    Thousands of teams use LumenRail to send, batch, schedule, and audit blockchain payments
    at a fraction of the cost and latency of traditional rails.
    Built on <strong>Stellar</strong> and <strong>Soroban</strong> — open source, self-hostable, production-hardened.
  </p>

  <br />

  <p>
    <a href="https://github.com/LumenRail/LumenRail/actions/workflows/ci.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/LumenRail/LumenRail/ci.yml?label=CI%20(22%20jobs)&logo=githubactions&logoColor=white" alt="CI" />
    </a>
    <a href="#testing--quality">
      <img src="https://img.shields.io/badge/tests-1178%20passed-brightgreen.svg" alt="1178 Tests Passing" />
    </a>
    <a href="#testing--quality">
      <img src="https://img.shields.io/badge/coverage-87.6%25-brightgreen.svg?logo=vitest" alt="87.6% Coverage" />
    </a>
    <a href="docs/AUDIT.md">
      <img src="https://img.shields.io/badge/security%20audit-2H%2F6M%20resolved-orange.svg" alt="Security Audit" />
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" />
    </a>
    <a href="https://lumen-rail-sandy.vercel.app">
      <img src="https://img.shields.io/badge/app-live-black.svg?logo=vercel" alt="Live App" />
    </a>
  </p>

  <p>
    <strong>🌐</strong>
    <strong>🇬🇧 English</strong> ·
    <a href="README.es.md">🇪🇸 Español</a> ·
    <a href="README.fr.md">🇫🇷 Français</a> ·
    <a href="README.ja.md">🇯🇵 日本語</a>
  </p>
</div>

---

## What LumenRail does

LumenRail is the payment backbone for teams building on Stellar. It handles everything traditional payment processors charge a premium for — batching, scheduling, webhooks, multisig, audit logs, refunds — and executes it on-chain at Stellar's native fees (~$0.00001 per operation).

**Who uses it:**

- **Payroll teams** processing 500+ recipient payments in a single transaction
- **DAOs and nonprofit treasuries** that need on-chain governance before funds move
- **Platforms and marketplaces** that need HMAC-signed webhooks, retries, and audit logs
- **DeFi protocols** that need escrow, path payments, and cross-asset swaps with slippage protection

---

## Why teams choose LumenRail over building in-house

| Capability | LumenRail | Build it yourself |
|---|---|---|
| Batch payments — 500+ recipients in one tx | ✅ | 3–6 weeks |
| Recurring payment schedules | ✅ | 2–4 weeks |
| Webhook delivery with HMAC signing + retries | ✅ | 1–2 weeks |
| Multisig N-of-M approvals | ✅ | 4–8 weeks |
| On-chain immutable audit log | ✅ | 2–3 weeks |
| DAO governance (propose → vote → execute) | ✅ | 6–10 weeks |
| Spending limits + escalation tiers | ✅ | 1–2 weeks |
| RBAC (Admin / Operator / Auditor) | ✅ | 1–2 weeks |
| Path payments + cross-asset swaps | ✅ | 2–4 weeks |
| Real-time event streaming (SSE) | ✅ | 1 week |
| 6-wallet connector (Freighter, Ledger, Albedo…) | ✅ | 2–3 weeks |
| Timelocked admin actions (24h delay) | ✅ | 1–2 weeks |
| Policy versioning + immutable config history | ✅ | 1 week |
| Structured refund system (6 reason codes) | ✅ | 1–2 weeks |
| Offline-capable PWA | ✅ | 1–2 weeks |
| 22-job CI/CD + 1,178 tests in place | ✅ | Ongoing |

---

## Getting started

```bash
git clone https://github.com/LumenRail/LumenRail.git
cd LumenRail
npm install
npx prisma db push && npx prisma generate
cp .env.example .env
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), connect your Stellar wallet, and you're running against the live Stellar network.

<details>
<summary><strong>Environment variables</strong></summary>

```env
# Database
DATABASE_URL="file:./dev.db"           # SQLite locally; set Neon/Postgres URL in production

# Stellar
NEXT_PUBLIC_STELLAR_NETWORK="TESTNET"
NEXT_PUBLIC_STELLAR_RPC_URL="https://soroban-testnet.stellar.org:443"
NEXT_PUBLIC_STELLAR_HORIZON_URL="https://horizon-testnet.stellar.org"
STELLAR_NETWORK_PASSPHRASE="Test SDF Network ; September 2015"

# Contracts (mainnet IDs in docs/deployment-mainnet.md)
NEXT_PUBLIC_CONTRACT_ID="CCQGGUJRRVXMHNEX2RYPODGJE2YRMYY4Y7A3KTJH3QP2LWZLTCOPRPET"
NEXT_PUBLIC_EMITTER_CONTRACT_ID="CDAVU2XJ7C2Y52GRJZKRG3HDI7AJ2K2FHAFH5FPDTSUQAV7XNBQNNVAN"

NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

Switch to mainnet: change `NEXT_PUBLIC_STELLAR_NETWORK` to `"PUBLIC"` and update the RPC/Horizon URLs. No other changes required.
</details>

**Prerequisites:** Node.js 18+, a funded Stellar account ([Friendbot](https://laboratory.stellar.org/#account-creator?network=test) for testnet), and [Freighter](https://freighter.app) or any supported wallet.

---

## Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                        LUMENRAIL                              │
│                                                               │
│  Dashboard  ·  Send  ·  Batches  ·  Governance  ·  Audit     │
│         │            │              │               │         │
│  ┌──────┴────────────┴──────────────┴───────────────┴──────┐  │
│  │          Wallet Layer  (useWallet / MultiWalletProvider)  │  │
│  │   Freighter · xBull · Rabet · Albedo · Lobstr · Ledger   │  │
│  └──────────────────────────┬────────────────────────────-──┘  │
│                             │                                 │
│  ┌──────────────────────────┼──────────────────────────────┐  │
│  │               Stellar SDK + Soroban RPC                  │  │
│  │   Horizon (balances) · TX Builder · Soroban Simulation   │  │
│  └──────────────────────────┬──────────────────────────────┘  │
│                             │                                 │
│  ┌──────────────────────────┴──────────────────────────────┐  │
│  │                   Soroban Contracts                       │  │
│  │                                                           │  │
│  │  LumenRailContract          PaymentEventEmitter           │  │
│  │  · 60+ functions            · event store                 │  │
│  │  · multisig / RBAC          · queried by SSE stream       │  │
│  │  · governance / timelock    · cross-contract pause relay  │  │
│  └──────────────────────────┬──────────────────────────────┘  │
│                             │                                 │
│  ┌──────────────────────────┴──────────────────────────────┐  │
│  │          SSE Stream  ·  API Routes  ·  Webhooks          │  │
│  └───────────────────────────────────────────────────────-─┘  │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐  │
│  │      Prisma ORM  ·  PostgreSQL (prod)  ·  SQLite (dev)  │  │
│  └────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

---

## Core features

### Payments
Send single or batch payments to any number of Stellar addresses in a single transaction. Set memos, asset types, and scheduling rules per recipient. Path payments execute cross-asset swaps inline — you send USDC, the recipient receives XLM — with slippage protection and a live rate preview before signing.

### Multisig & Approvals
Configure N-of-M signing thresholds per operation type. Payments above a configured threshold automatically enter a proposal queue. Required signers receive an in-app notification and can approve or reject. Once quorum is met, execution happens atomically on-chain.

```
Team of 5 → 3-of-5 required for payments above $10,000
                 ↓
  propose_payment() → approve (×3) → execute_approved_payment()
```

### DAO Governance
Full on-chain governance — proposals, yes/no voting with on-chain deduplication (one address, one vote), deposit-locked spam prevention, and time-bounded execution windows. The same governance pipeline that controls protocol parameters is exposed in the dashboard UI.

### Webhooks
LumenRail calls your endpoint when payment state changes. Payloads are signed with HMAC-SHA256 (`X-LumenRail-Signature`). Failed deliveries retry with exponential backoff. The dashboard shows delivery history, response codes, and manual re-send.

### Real-Time Event Stream
Every on-chain payment event is relayed to connected clients over Server-Sent Events within seconds. The `/events` page shows a live feed — event type, amounts, addresses, timestamps — with auto-reconnect and a connection status indicator.

```
Soroban event emitted → GET /api/events (SSE) → browser UI
```

### Audit Log
Every payment, approval, role change, and config update is written to the on-chain audit log. Entries are immutable. The Auditor role has read-only access to the full log and can export it as JSON or CSV.

### Wallets
Six wallets are supported through a unified connector interface. Switching wallets, detecting missing extensions, handling rejected prompts, and showing real-time balance updates are all handled automatically.

| Wallet | Type |
|---|---|
| Freighter | Browser extension |
| xBull | Browser extension |
| Rabet | Browser extension |
| Albedo | Web-based |
| Lobstr | Web-based (SEP-7) |
| Ledger | Hardware (WebUSB) |

---

## Smart Contracts

Two Soroban contracts run the payment layer.

### LumenRailContract

| | |
|---|---|
| **Contract ID** | `CCQGGUJRRVXMHNEX2RYPODGJE2YRMYY4Y7A3KTJH3QP2LWZLTCOPRPET` |
| **Network** | Stellar (live) |
| **Explorer** | [stellar.expert](https://stellar.expert/explorer/testnet/contract/CCQGGUJRRVXMHNEX2RYPODGJE2YRMYY4Y7A3KTJH3QP2LWZLTCOPRPET) |

Selected functions:

| Function | Description |
|---|---|
| `record_payment` | Store payment + publish native Soroban event |
| `propose_payment` / `approve_payment` / `execute_approved_payment` | Multisig payment lifecycle |
| `create_proposal` / `vote_on_proposal` / `execute_proposal` | DAO governance lifecycle |
| `set_spending_limit` / `atomic_spend` | Per-user spending limits with escalation tiers |
| `grant_role` / `revoke_role` | RBAC (Admin / Operator / Auditor) |
| `set_fee_config` | Per-operation fee basis points, with immutable version history |
| `propose_timelocked_action` / `execute_timelocked_action` | 24h-delayed admin actions |
| `emergency_pause_all` / `emergency_unpause_all` | Atomic cross-contract circuit breaker |
| `transfer_ownership` / `accept_ownership` | Two-step ownership rotation with 24h timelock |
| `get_audit_log_count` / `get_audit_entry` | Immutable on-chain audit trail |

### PaymentEventEmitter

| | |
|---|---|
| **Contract ID** | `CDAVU2XJ7C2Y52GRJZKRG3HDI7AJ2K2FHAFH5FPDTSUQAV7XNBQNNVAN` |
| **Purpose** | Event store queried by the SSE stream; receives cross-contract pause relay |

### Build & deploy

```bash
# Build WASM
cd contracts/lumenrail && cargo build --target wasm32v1-none --release
cd contracts/emitter  && cargo build --target wasm32v1-none --release

# One-command deploy (testnet)
./scripts/deploy-workflow.sh <SECRET_KEY> <OWNER_PUBLIC_KEY> <EMITTER_ID>

# Mainnet deploy
NETWORK_MODE=PUBLIC ./scripts/deploy-workflow.sh <SECRET_KEY> <OWNER_PUBLIC_KEY> <EMITTER_ID>
```

---

## Security

LumenRail is designed so that **no private keys ever touch the server**. All signing happens in the user's wallet extension or hardware device. The server never sees secret keys.

### On-chain guarantees

- **Fund-safety** — `emergency_withdraw` is capped at `contract_balance − LOCKED_BALANCE`. The contract owner cannot drain funds held in active escrows, streams, or governance deposits.
- **Reentrancy guard** — `REENTRANCY_LOCK` blocks cross-contract reentrancy on every token-transfer path.
- **Circuit breaker** — `require_not_paused()` guards every state-changing function. Pause propagates atomically to the emitter contract.
- **Timelocked upgrades** — WASM upgrades and ownership transfers require a 24h on-chain delay. No instant unilateral contract changes.
- **1 address = 1 vote** — governance votes are deduped per address on-chain.
- **Spam-resistant proposals** — governance proposals require a locked deposit, refunded on execution.
- **~300 typed error variants** — every failure path returns a machine-readable `PaymentError`, mirrored in the TypeScript error catalog.

### Web & API hardening

- CSRF: double-submit cookie pattern (`__Host-csrf`, HttpOnly, SameSite=Strict)
- Sessions: HMAC-SHA256 signed cookies with expiry, fail-closed on DB errors
- API keys: SHA-256 hashed at rest, indexed prefix lookup, expiry + `lastUsed` tracking
- SSRF guard on webhooks: blocks loopback, link-local, and private IP ranges with DNS-rebinding re-validation at delivery
- Webhook payloads: HMAC-SHA256 signed (`X-LumenRail-Signature`)
- Input validation: Zod schemas on all mutation routes
- Rate limiting: per-IP sliding window (120 RPM, Redis backend for multi-instance)
- Security headers: CSP with Stellar-only `connect-src`, HSTS, `X-Frame-Options: DENY`
- Secrets scanning: Gitleaks on every push; `npm audit` in CI

### Security audit

A manual review of both contracts and the web/API layer was completed on 2026-08-13. See [docs/AUDIT.md](docs/AUDIT.md).

| Severity | Count | Status |
|---|---|---|
| Critical | 0 | — |
| High | 2 | ✅ Fixed |
| Medium | 6 | ✅ Fixed |
| Low | 11 | In progress |

A third-party audit (Runtime Verification, Trail of Bits, or OtterSec) is scheduled before mainnet deployment.

---

## Testing & quality

```bash
npm test              # 1,178 unit + integration tests
npm run coverage      # 87.6% overall coverage
npx playwright test   # 97 end-to-end scenarios
cd contracts/lumenrail && cargo test   # 60 contract unit tests
cd contracts/emitter  && cargo test    # 7 contract unit tests
```

| Suite | Count | Focus |
|---|---|---|
| Vitest (app) | 1,178 | Auth, CSRF, API routes, contract utils, TX simulation, webhooks, hooks, UI components |
| Rust (contracts) | 67 | Payments, escrow, multisig, RBAC, governance, timelock, refunds, reentrancy, invariants |
| Playwright (E2E) | 97 | Critical flows, dashboard, API contracts, error catalog, multisig, governance |
| Visual regression | Core pages | Light + dark, desktop width — diffs fail the build at 0.1% pixel threshold |

---

## CI/CD

Every push to `main` runs **22 jobs across 6 tracks**:

```
Frontend   Lint · TypeCheck · Unit Tests · Coverage · Build ·
           Bundle Size · A11y · E2E · Smoke (19 live pages)

Backend    Contracts (WASM) · Clippy · rustfmt · Gas Report ·
           Prisma Validate · Dependency Audit

Infra      Docker Build · K8s (kubeconform) · Helm Lint

Docs       OpenAPI Validate · Spell Check (typos)

Security   Gitleaks secrets scan

Meta       PR Labeler
```

---

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript (strict) |
| Styling | Tailwind CSS v4 |
| Blockchain | Stellar SDK · Soroban RPC |
| Contracts | Rust + soroban-sdk 27 |
| Database | Prisma + PostgreSQL (Neon) / SQLite |
| Testing | Vitest · React Testing Library · Playwright |
| CI/CD | GitHub Actions (22 jobs) |
| Hosting | Vercel |

---

## Contributing

```bash
git checkout -b feat/your-feature
# make changes
npm run ci   # typecheck → lint → test → build — must be green before PR
git push origin feat/your-feature
# open pull request against main
```

We follow [Conventional Commits](https://www.conventionalcommits.org): `feat:`, `fix:`, `docs:`, `test:`, `ci:`, `chore:`.

New to Stellar? Start with [docs/STELLAR_101.md](docs/STELLAR_101.md) and the [GLOSSARY.md](GLOSSARY.md).

---

## Self-hosting

LumenRail is fully self-hostable. The only external dependencies are:

- **Stellar Horizon** — public endpoint or your own node
- **Soroban RPC** — public endpoint or your own node
- **PostgreSQL** — any provider (Neon, Railway, Supabase, your own)
- **Redis** — optional, for multi-instance rate limiting

No vendor lock-in. No usage fees. No data leaves your infrastructure except what you send to the Stellar network.

Refer to [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for the production deployment checklist and [docs/deployment-mainnet.md](docs/deployment-mainnet.md) for mainnet-specific configuration.

---

## License

[MIT](LICENSE) — free for personal, commercial, and open-source use.

---

<div align="center">
  <strong><a href="https://lumen-rail-sandy.vercel.app">App</a></strong> ·
  <strong><a href="docs/LOCAL_DEV.md">Local Dev Guide</a></strong> ·
  <strong><a href="docs/DEPLOYMENT.md">Deployment</a></strong> ·
  <strong><a href="docs/AUDIT.md">Security Audit</a></strong> ·
  <strong><a href="https://github.com/LumenRail/LumenRail/issues">Issues</a></strong>
</div>
