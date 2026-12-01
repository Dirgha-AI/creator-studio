<div align="center">

# Creator Studio

**Creator workspace — agents handle the production, posting, and monetization grind.**

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](./LICENSE)
[![Sponsor](https://img.shields.io/badge/sponsor-%E2%99%A1-ec4899?style=flat-square)](https://dirgha.ai/about)

</div>
---

Creator Studio is where you build, post, and monetize as a creator with agents alongside you — run campaigns, sell digital products and memberships, publish apps, manage social channels, and watch your audience without context-switching between ten tools.

Open-source. Self-hostable. Part of the [Dirgha AI OS](https://github.com/Dirgha-AI/Rama-I-Dirgha-AI-OS).

## What it does

| Module | Endpoint Prefix | Description |
|--------|----------------|-------------|
| **Campaigns** | `/api/creator/campaigns` | Brand campaign creation + creator discovery |
| **Marketplace** | `/api/creator/marketplace` | Creator marketplace listings |
| **Digital Products** | `/api/creator/products` | Sell digital downloads |
| **Memberships** | `/api/creator/memberships` | Subscription tiers |
| **Samples** | `/api/creator/samples` | Content sample management |
| **Reviews** | `/api/creator/reviews` | Creator review system |
| **Creator Apps** | `/api/creator/apps` | App publishing + discovery |
| **Creator Profile** | `/api/creator/profile` | Creator profile management |
| **Public Profile** | `/api/creator/profile-pub` | Public creator pages |
| **Dashboard** | `/api/creator/dashboard` | Revenue + analytics overview |
| **Social Integration** | `/api/creator/social` | Cross-platform post scheduling |
| **Newsletter** | `/api/creator/newsletter` | Newsletter content suggestions |
| **Writer Integration** | `/api/creator/writer` | Writer Studio content bridge |
| **Avatar Checkout** | `/api/creator/avatar` | AI avatar training checkout |
| **App Publisher** | `/api/creator/app-publisher` | App store publishing flow |

## Quick start

```bash
git clone https://github.com/Dirgha-AI/creator-studio.git
cd creator-studio
npm install

# Required
export DATABASE_URL=postgres://user:pass@host:5432/creator

# Auth
export CREATOR_API_KEYS=key1,key2   # comma-separated allowlist
# or: CREATOR_OPEN=true             # open mode (no auth, dev only)

npm run dev
```

Server starts on port 3012 (override with `PORT=...`).

## Configuration

```bash
# Database
DATABASE_URL=postgres://...          # required

# Auth
CREATOR_API_KEYS=key1,key2,key3      # Bearer token allowlist
CREATOR_OPEN=true                    # disable auth (dev only)

# Payments
STRIPE_SECRET_KEY=sk_...             # Stripe for avatar training checkout
APP_URL=https://dirgha.ai/app        # redirect base for Stripe sessions

# Optional
PORT=3012                            # default port
```

## Auth

Default auth reads `CREATOR_API_KEYS`. Each request must include:

```http
Authorization: Bearer <api-key>
```

Or bypass with `CREATOR_OPEN=true` (for local dev only).

Replace `src/middleware/auth.ts` to wire in Supabase, Firebase, Better-auth, or any other system. The interface is minimal:

```typescript
export async function getUser(c: Context): Promise<AuthUser | null>
```

## Source structure

```
src/
├── server.ts              # Hono server + route registration
├── routes/                # 16 route files (one per domain)
│   ├── campaigns.ts       # Brand campaign + creator discovery
│   ├── creator-marketplace.ts  # Marketplace listings
│   ├── digital-products.ts     # Digital product sales
│   ├── memberships.ts     # Subscription tiers
│   ├── samples.ts         # Content samples
│   ├── reviews.ts         # Review system
│   ├── creator-apps.ts    # App management
│   ├── creator-profile.ts # Profile CRUD
│   └── ...                # 8 more
├── services/
│   ├── neon.ts            # Postgres connection pool
│   ├── redis-client.ts    # Redis client (stub for dev)
│   ├── credit-manager.ts  # Credit deduction hooks
│   ├── stripe.ts          # Stripe checkout
│   ├── content-repurposer.ts   # AI content repurposing
│   ├── hashtag-generator.ts    # Platform hashtag optimization
│   ├── timing-optimizer.ts     # Post timing AI
│   ├── trend-detector.ts       # Trend analysis
│   └── viral-predictor.ts      # Viral potential scoring
├── interfaces/
│   └── ContentTypes.ts    # Shared content type definitions
└── middleware/
    ├── auth.ts            # Auth (replace with your system)
```

## Development

```bash
npm install
npm run dev          # tsx watch src/server.ts (hot-reload)
npm run build        # tsc → dist/
npm run typecheck    # 0 errors
```

## Contributing

Read [`CONTRIBUTING.md`](./CONTRIBUTING.md). New monetization adapters and social platform integrations are especially welcome.

## Sister projects in the Dirgha OS

This repo is one of several products under the [Dirgha AI OS](https://github.com/Dirgha-AI/Rama-I-Dirgha-AI-OS) umbrella. Each repo stands on its own; together they compose a full stack for builders.

| Repo | What it does | License |
|---|---|---|
| [`Rama-I-Dirgha-AI-OS`](https://github.com/Dirgha-AI/Rama-I-Dirgha-AI-OS) | Vision & roadmap for our agentic, sovereign AI operating system. | Apache-2.0 |
| [`dirgha`](https://github.com/Dirgha-AI/dirgha) | AI coding agent, loopback gateway, host execution, and MuJoCo robotics harness. | Apache-2.0 |
| [`lokahi`](https://github.com/Dirgha-AI/lokahi) | Fail-closed runtime policy gate for MCP tool calls and VLA robots. | Apache-2.0 |
| [`writer-studio`](https://github.com/Dirgha-AI/writer-studio) | Long-form writing studio — science, fiction, screenplays, research. | Apache-2.0 |
| [`abundance`](https://github.com/Dirgha-AI/abundance) | Non-custodial agent spend bounds and payment rails. | Apache-2.0 |
| [`arniko`](https://github.com/Dirgha-AI/arniko) | Pre-release code, IaC, container, and supply-chain verification scanner. | Apache-2.0 OR MPL-2.0 |

Visit the umbrella org at [github.com/Dirgha-AI](https://github.com/Dirgha-AI) or the product site at [dirgha.ai](https://dirgha.ai).

## License

**Apache License 2.0** — free for any use: personal, commercial, research, hosted, redistributed. No hidden restrictions, no conversion clause. Full text in [`LICENSE`](./LICENSE).

**Dirgha LLC owns the “Dirgha” name, logo, and product family** as registered trademarks. The code is open — the brand isn't. Forks of this repository must rename the product and remove Dirgha branding before distribution. Reasonable nominative use (“a fork of Creator Studio”) is fine.

See [`LICENSE`](./LICENSE) and [`NOTICE.md`](./NOTICE.md) for the full legal text. Related documents:

- [`SECURITY.md`](./SECURITY.md) — vulnerability disclosure policy.
- [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) — Contributor Covenant 2.1.
- [`SUPPORT.md`](./SUPPORT.md) — where to ask for help.
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — how to send a PR.


## Contribute

- **Code** — fork, branch, PR against `main`. Recipes in [`CONTRIBUTING.md`](./CONTRIBUTING.md).
- **Bugs** — file an issue using the [bug template](https://github.com/Dirgha-AI/creator-studio/issues/new?template=bug.md).
- **Features** — file an issue using the [feature template](https://github.com/Dirgha-AI/creator-studio/issues/new?template=feature.md).
- **Questions** — open a [Discussion](https://github.com/Dirgha-AI/creator-studio/discussions) rather than an issue.
- **Security** — email `hello@dirgha.ai` *(include `SECURITY` in the subject line)*. Do NOT file a public issue for vulnerabilities.
- **Sponsor** — [dirgha.ai/about](https://dirgha.ai/about) · [OpenCollective](https://opencollective.com/dirgha).
- **First-time contributor?** Your first PR will ask you to sign the CLA (see [`CLA.md`](./CLA.md)). Small doc fixes don't need one.

## Links

| | |
|---|---|
| Website | [https://dirgha.ai](https://dirgha.ai) |
| Repository | [github.com/Dirgha-AI/creator-studio](https://github.com/Dirgha-AI/creator-studio) |
| Issues | [github.com/Dirgha-AI/creator-studio/issues](https://github.com/Dirgha-AI/creator-studio/issues) |
| Discussions | [github.com/Dirgha-AI/creator-studio/discussions](https://github.com/Dirgha-AI/creator-studio/discussions) |
| Security | `security@dirgha.ai` |
| Enterprise | `enterprise@dirgha.ai` |
| Press / general | `hello@dirgha.ai` |

---

**Creator Studio** is part of the Dirgha OS — open-source infrastructure for builders, shipped by a small bootstrapped team.

Built by [Dirgha LLC](https://dirgha.ai) in India. Open to the world.

Released under **Apache-2.0** · Copyright © 2026 Dirgha LLC · All third-party trademarks are property of their owners.

---

## 🌐 The Dirgha Ecosystem

**[Dirgha AI OS](https://github.com/Dirgha-AI/Rama-I-Dirgha-AI-OS)** — the agentic operating system. *Accelerate Abundance.*

| Repo | What it does |
|---|---|
| [Rama-I-Dirgha-AI-OS](https://github.com/Dirgha-AI/Rama-I-Dirgha-AI-OS) | Vision & roadmap for our agentic, sovereign AI operating system |
| [dirgha](https://github.com/Dirgha-AI/dirgha) | Local coding agent, loopback gateway, host execution, and MuJoCo robotics harness |
| [lokahi](https://github.com/Dirgha-AI/lokahi) | Deterministic policy gate for MCP tool calls and VLA robots |
| [writer-studio](https://github.com/Dirgha-AI/writer-studio) | Long-form writing studio — science, fiction, screenplays, research |
| [creator-studio](https://github.com/Dirgha-AI/creator-studio) | Creator workspace — agents for production, posting, monetization |
| [abundance](https://github.com/Dirgha-AI/abundance) | Non-custodial agent spend bounds and payment rails |
| [arniko](https://github.com/Dirgha-AI/arniko) | Pre-release code, IaC, container, and supply-chain verification scanner |
| [.github](https://github.com/Dirgha-AI/.github) | Org profile and community configuration |

- **Live platform:** [dirgha.ai](https://dirgha.ai) — chat, IDE, writer, research, library, marketplace, creator, education, manufacturing
- **Organization:** [github.com/Dirgha-AI](https://github.com/Dirgha-AI)
- **Partnerships:** [partner@dirgha.ai](mailto:partner@dirgha.ai)

*Dirgha — Accelerate Abundance. Built in India, for the world.*
