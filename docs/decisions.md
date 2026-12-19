# Key decisions log

Moved from CLAUDE.md on 19 Dec 2026 to keep CLAUDE.md short. Content unchanged.

## Key Decisions Log
_Update this section as decisions are made_

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-03-15 | Supabase for backend | Already in use, good free tier, auth + DB + edge functions |
| 2026-03-15 | ~~Stripe test mode set up~~ | Superseded — replaced by RevenueCat (2026-03-17) |
| 2026-03-15 | ~~20-task free limit~~ | Superseded — replaced by hard paywall model (2026-03-17) |
| 2026-03-17 | RevenueCat for IAP (remove Stripe) | Apple requires IAP for digital goods; Stripe browser checkout will be rejected. RevenueCat is free at current scale, handles receipts/lifecycle/localisation. |
| 2026-03-17 | Hard paywall: 7-day trial → limited free with ads → premium | Research: 78% trial start rate. Free fallback = task list + groups with ads. Premium gates What Now swipe + timer. Groups free for viral growth. |
| 2026-03-17 | £3.99/mo, £29.99/yr, £59.99 lifetime | Below competitors (Tiimo £7.99, Finch £4.99). Single tier reduces ADHD choice paralysis. Lifetime for subscription-anxious users. |
| 2026-03-19 | Groups Expansion Phase 1: Event Driven + F&F leaderboard | Two group types: Event Driven (premium-only creation, task pool with assign/claim) and Friends & Family (free, configurable leaderboard). Group tasks sync to personal list. Phase 2 = deep links, push notifications, realtime. |
| 2026-03-22 | GDPR + ATT + RevenueCat implementation | Google UMP for GDPR consent, ATT for iOS tracking prompt, RevenueCat for IAP. Stripe fully removed. What Now + Timer gated behind premium. Free users get unlimited tasks + groups with ads. |

### Research-Backed Recommendations (2026-03-15)

| Finding | Recommendation | Rationale |
|---------|---------------|-----------|
| Hard paywall > soft freemium | **DECIDED:** 7-day trial → limited free with ads → premium | 78% vs 45% trial starts; free fallback with ads retains users who aren't ready to pay |
| ADHD 40% higher abandonment | Prioritise onboarding above all else | First session must deliver a "wow" moment within 60 seconds |
| Streaks reduce churn 35% | Add streak system before launch | Non-punishing (Finch-style) — compassionate messaging on missed days |
| Social features 2.8x revenue | Leverage existing groups feature in marketing | Already built; highlight in store screenshots and onboarding |
| Sentry is industry standard | Use Sentry over Firebase Crashlytics | Better Dart support, source maps, breadcrumb trails, generous free tier |
| PostHog recommended | PostHog for analytics + feature flags + A/B | Single platform, open source, GDPR-friendly, replaces multiple tools |
