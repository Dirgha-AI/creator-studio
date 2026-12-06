<div align="center">
  <img src="assets/banner.svg" alt="Creator Studio banner: creator operations workspace for content and memberships" width="100%">
</div>

# Creator Studio

Self-hostable creator workspace for content production, campaigns, products, memberships, and audience insight.

## What is Creator Studio?

Creator Studio is one self-hostable workspace where creators build, publish, and monetize their work with agents alongside them. Campaigns, digital products, memberships, creator apps, and audience insight live in one API and dashboard, so production, posting, and revenue tracking no longer require switching between ten separate tools every day.

## Who is it for?

- Creators running campaigns, digital products, and memberships from one self-hosted service.
- Small creator teams that need production, posting, and insight behind one API.
- Builders embedding campaign, marketplace, or membership features behind their own interface.
- Operators who want audience and revenue data in their own PostgreSQL database.

## How it works

1. Create a creator profile and run campaigns, including brand campaign creation and creator discovery.
2. Publish content and samples, and sell through marketplace listings, digital products, and membership tiers.
3. Schedule and publish across social channels through the social integration surface.
4. Track reviews, revenue, and audience insight from the dashboard instead of separate spreadsheets.
5. Bridge long-form work from Writer Studio when a campaign needs a manuscript, script, or article behind it.

Capability groups include campaigns and creator discovery; marketplace listings, digital products, and memberships; samples, reviews, and creator apps; profiles and public creator pages; a revenue and analytics dashboard; cross-platform post scheduling; newsletter content suggestions; the Writer Studio content bridge; avatar checkout backed by Stripe; and app publishing. Assistive services that score content, hashtags, timing, and trends return estimates to inform your judgment, not guaranteed outcomes.

## Install / quick start

Requires Node.js 20 or newer and a PostgreSQL database.

```bash
git clone https://github.com/Dirgha-AI/creator-studio.git
cd creator-studio
npm ci

# Required
export DATABASE_URL=your_database_url_here

# Auth
export CREATOR_API_KEYS=your_api_keys_here
# or, for local development only:
export CREATOR_OPEN=true

# Payments (avatar checkout)
export STRIPE_SECRET_KEY=your_stripe_secret_key_here
export APP_URL=your_app_url_here

npm run dev
```

The server starts on port 3012, overridable with the `PORT` variable. Requests carry `Authorization: Bearer your_api_key_here` unless open mode is enabled for local development. Replace the auth middleware with your own identity system when you embed the service.

## Trust and limits

- Self-hosted means your data stays in your PostgreSQL database. Payment keys are read by the server from its environment and belong only there.
- Never enable `CREATOR_OPEN=true` outside local development: it disables authentication.
- Content scoring, hashtag, timing, and trend outputs are estimates computed from post features. They are decision aids, not predictions, and carry no guarantee of audience response.
- Revenue and analytics describe the data your integrations supply. Confirm payout figures with your payment provider.
- AI assistance depends on providers and services you configure and pay for under your own accounts.

## How it fits the Dirgha suite

Creator Studio is an application workspace built on the open Dirgha stack: creator operations as a self-hostable service, rather than a hosted-only platform.

- [Writer Studio](https://github.com/Dirgha-AI/writer-studio) is the companion workspace where long-form content is drafted before it reaches campaigns here.
- [Dirgha](https://github.com/Dirgha-AI/dirgha) provides the local agent runtime that can operate this API from a developer machine.
- [Abundance](https://github.com/Dirgha-AI/abundance) provides the non-custodial payment layer for agent spend connected to creator operations.
- [Dirgha Skills](https://github.com/Dirgha-AI/dirgha-skills) distributes open agent skills for the planning and review work behind a campaign.

## Frequently asked questions

### How does authentication work?

By default, requests must present a bearer token from the `CREATOR_API_KEYS` allowlist. The auth middleware is a small replaceable interface if you use an external identity system.

### Which payments does Creator Studio support?

Avatar training checkout uses Stripe, configured with your own secret key. Digital products and memberships are modeled in the workspace; settlement happens through the providers you connect.

### Does the content scoring service predict viral posts?

No. It estimates audience-response signals from features of a post and returns a score to help you revise. Treat it as an editing aid, not a forecast.

### Is a database required?

Yes. Creator Studio stores campaigns, products, memberships, profiles, and dashboard data in PostgreSQL, specified by `DATABASE_URL`.

### How does Writer Studio fit in?

Creator Studio includes a Writer Studio content bridge, so long-form pieces drafted in Writer Studio can feed campaigns and publishing here.

## Canonical links

- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security](SECURITY.md)
- [Support](SUPPORT.md)
- [License](LICENSE)
- [Third-party notices](NOTICE.md)
- [Releases](https://github.com/Dirgha-AI/creator-studio/releases)

Report vulnerabilities privately to [hello@dirgha.ai](mailto:hello@dirgha.ai) with `SECURITY` in the subject. See [SECURITY.md](SECURITY.md).

---

<div align="center">

[Website](https://dirgha.ai) · [GitHub](https://github.com/Dirgha-AI) · [X](https://x.com/salik) · [Sponsor](https://github.com/sponsors/Dirgha-AI) · [Contact](mailto:hello@dirgha.ai)

<sub>Dirgha builds open runtime, security, and payment infrastructure for enterprise agents and robots.</sub>

</div>
