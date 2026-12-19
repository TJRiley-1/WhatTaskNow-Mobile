# Whatnow — Project Guide

## What is this?
Whatnow is a task management app for people with ADHD and task paralysis. Users swipe through tasks one at a time instead of staring at an overwhelming list. Built with Flutter, backed by Supabase.

## Tech Stack
- **Frontend:** Flutter (Dart), Riverpod state management, GoRouter navigation
- **Backend:** Supabase (PostgreSQL, Auth, Edge Functions)
- **Payments:** RevenueCat (IAP on iOS + Android)
- **Analytics:** TBD (evaluating PostHog)
- **Local DB:** Drift (offline support)
- **Ads:** Google AdMob (test IDs currently)

## Architecture
- `lib/models/` — Data models (Task, Profile, Group)
- `lib/providers/` — Riverpod providers (state management)
- `lib/screens/` — Screen widgets organised by feature
- `lib/widgets/` — Reusable widgets
- `lib/config/` — Theme, environment, ranks, ad config
- `lib/data/` — Drift database for offline cache
- `lib/router/` — GoRouter configuration
- `supabase/functions/` — Edge Functions
- `store/` — Store listing copy and privacy policy

## Brand
- **Name:** Whatnow
- **Domain:** whattasknow.com
- **Colour:** Purple #6750A4
- **Tagline:** "Stop overthinking. Start doing."
- **Bundle ID:** com.whatnow.app
- **IMPORTANT:** The swipe feature is called **"What Now?"** — never "What Next?". All UI text, class names, file names, and references must use "What Now?" / `WhatNow`.

## Pricing & Monetisation

### Model: Hard Paywall with Limited Free Fallback
**7-day trial → limited free with ads → premium subscription**

| Phase | Access | Ads |
|-------|--------|-----|
| Trial (7 days) | Full app — all features | No ads |
| Free (post-trial) | Task list + groups only | Banner ads |
| Premium | Full app — all features | No ads |

### Feature Split
- **Premium-gated:** What Now swipe, Timer
- **Always free:** Task list, Groups (join + create) — groups stay free to drive social/viral growth
- **Future premium perks:** Streak freezes (unlimited), home screen widgets, custom themes, advanced analytics

### Pricing (Single Tier)
| Plan | UK Price |
|------|----------|
| Monthly | £3.99 |
| Annual | £29.99 (~37% discount) |
| Lifetime | £59.99 (early adopter offer, may be removed later) |

- Positioned below Tiimo (£7.99/mo) and Finch (£4.99/mo)
- Localisation: set GBP base → Apple/Google auto-generate → manually review top 10 markets
- Lifetime reduces "subscription guilt" common with ADHD users

### Payment Infrastructure
- **Provider:** RevenueCat (`purchases_flutter` package)
- **Why not Stripe:** Apple requires IAP for digital goods in mobile apps; Stripe browser checkout would be rejected
- **Free tier:** RevenueCat is free up to $2,500/mo tracked revenue, then 1% revenue share
- **`is_premium` field:** stays as local cache; source of truth = RevenueCat entitlements

## Working Process
1. **Research first** — Every strategic decision gets researched with pros/cons before any code is written
2. **Discuss and align** — Present options to the user, get explicit agreement
3. **Implement** — Only after alignment, write code
4. **Verify** — Run `flutter analyze && flutter build apk --debug` after changes
5. **Record decisions** — Add each decision to `docs/decisions.md`; keep this file for what every session needs

## More detail (read when relevant)
- [docs/research.md](docs/research.md): market research, design trends, app gaps, ASO keywords, streaks and widgets, groups, price localisation.
- [docs/launch-checklist.md](docs/launch-checklist.md): launch checklist and groups expansion phases (what's done and to do).
- [docs/decisions.md](docs/decisions.md): key decisions log and research-backed recommendations.
