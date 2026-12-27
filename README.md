<div align="center">
  <img src="assets/banner.png" alt="Creator Studio for campaigns, commerce, publishing, and revenue analytics" width="100%">

# Creator Studio

**Build, publish and get paid as a creator, with agents doing the production work.**

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](./LICENSE)

</div>

Dirgha is security, control and payment infrastructure for enterprise agents and robots. Creator Studio is an application built on Dirgha: the publishing and monetisation side of the same workspace. It is not a module of the product.

## What it is

Creator Studio is where a creator runs campaigns, sells digital products and memberships, publishes apps, schedules social posts and watches revenue without switching between ten tools. It is self-hostable and stores its data in your own PostgreSQL.

It is designed to sit next to [Writer Studio](https://github.com/Dirgha-AI/writer-studio): what you write in one can be published from the other.

## What it does

- **Runs campaigns and a marketplace.** Brand campaign creation with creator discovery, marketplace listings, and content samples attached to a profile.
- **Sells things.** Digital downloads, subscription membership tiers, and an app publishing and discovery flow.
- **Publishes everywhere.** Multi-channel post scheduling, a newsletter surface that drafts from your own material, and a bridge that pulls content straight from Writer Studio.
- **Shows the money.** A dashboard with revenue and analytics, per product and per channel.
- **Keeps a public face.** A public creator profile page, separate from the private profile you manage.
- **Handles reviews and avatars.** A creator review flow, and checkout for creator AI persona assets (distinct from the Dirgha Avatars module).

## How it works

```text
content (Writer Studio · uploads · samples)
        │
        ▼
campaigns · products · memberships · apps
        │
        ├──▶ payments and payouts
        ├──▶ social scheduling
        └──▶ dashboard (revenue, analytics)
```

The server is a TypeScript API in front of PostgreSQL, with one module per endpoint prefix under `src/`. Payment and social providers are configured by environment variable, and each integration is optional.

## Quick start

Node.js 22 or newer and PostgreSQL.

```bash
git clone https://github.com/Dirgha-AI/creator-studio.git
cd creator-studio
npm install

export DATABASE_URL=postgres://user:pass@host:5432/creator
export CREATOR_API_KEYS=key1,key2   # or CREATOR_OPEN=true for local development

npm run dev
```

## Deployment notes

- **Self-hosted application.** You run the server and hold the relationships with your audience and your payment provider.
- **`CREATOR_OPEN=true` disables auth.** Development only.
- **Payments are a provider integration.** Tax, refunds, chargebacks and payouts follow the provider's rules, and Creator Studio does not hold funds.
- **Social scheduling depends on third-party APIs.** A third-party service that changes its posting rules requires an adapter update.
- **Analytics are what the provider reports.**

## Links

- **API reference:** [README §What it does](README.md#what-it-does) lists every endpoint prefix
- **Sibling application:** [Writer Studio](https://github.com/Dirgha-AI/writer-studio)
- **Dirgha:** [github.com/Dirgha-AI/dirgha](https://github.com/Dirgha-AI/dirgha)
- **Security:** email [hello@dirgha.ai](mailto:hello@dirgha.ai) with `SECURITY` in the subject

Apache-2.0.
