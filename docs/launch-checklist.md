# App launch checklist

Moved from CLAUDE.md on 19 Dec 2026 to keep CLAUDE.md short. Content unchanged.

## App Launch Checklist (Strategic Phase)

### Testing & Quality (build confidence first)
- [ ] Widget tests for core flows (add/edit/complete task, swipe card)
- [ ] Integration tests with Patrol
- [x] Sentry crash reporting — `sentry_flutter` wraps `main()`, DSN in `.env`, crash reporting + breadcrumbs enabled
- [ ] CI/CD with GitHub Actions (analyze, test, build on every PR)

### Product Strategy (decide first)
- [x] Paywall model — 7-day trial → limited free with ads → premium (What Now swipe + Timer gated)
- [x] RevenueCat for IAP (Stripe removed)
- [x] Price localisation — £3.99/mo, £29.99/yr, £59.99 lifetime; GBP base with auto-localisation

### Payment Implementation
- [x] Add `purchases_flutter` to pubspec.yaml
- [x] Create `revenue_cat_service.dart` — init, purchase, restore, entitlement stream
- [x] Rewrite `premium_provider.dart` to use RevenueCat entitlements (with Supabase fallback)
- [x] Redesign `premium_screen.dart` as paywall with trial messaging + restore button
- [x] Rewrite `onboarding_paywall_page.dart` — RC offerings, localised prices, purchase flow
- [x] Remove `stripe-webhook` edge function + all Stripe references
- [x] Remove `url_launcher` dependency (was only used for Stripe)
- [x] Gate What Now swipe + Timer behind premium (`what_now_screen.dart`)
- [x] Free users get unlimited tasks (removed `canAddTaskProvider` / `freeTaskLimit`)
- [x] Trial banner widget (`trial_banner.dart`) — countdown + expired state
- [x] Trial expiry → limited free mode transition (automatic via RC entitlements)
- [x] Banner ads respect GDPR consent (`canShowAdsProvider`)
- [ ] Set up RevenueCat account + configure products (external — needs RC dashboard)
- [ ] Configure products in App Store Connect + Google Play Console (external)
- [ ] Add RC API keys to `.env` (placeholders currently set)

### User Experience (design second)
- [ ] Customer onboarding flow — screens, data collected, personalisation
- [ ] Paywall screen — placement, content, conversion design
- [ ] In-app dashboard — user metrics, streaks, progress visualisation

### Engagement & Retention (design alongside UX)
- [ ] Push notifications (FCM + `flutter_local_notifications`) — task reminders, daily nudges, streak alerts
- [x] Haptic feedback — swipe threshold crossing (medium), swipe complete (light), snap-back (selection), timer start/pause/complete, celebration burst, nav bar tap
- [ ] Streaks & milestones gamification — compassionate (Finch-style), not punitive
- [x] Shimmer loading screens — task list, swipe card, profile use shimmer placeholders instead of spinners
- [x] Timer state persistence — saves to SharedPreferences, restores on app resume/reopen with elapsed time calculation

### Engagement Widgets
- [ ] "Next Task" home screen widget (`home_widget` package)
- [ ] "Daily Streak" home screen widget
- [ ] Compassionate streak mechanics (pause, don't punish)
- [ ] Streak freeze days (2 free/month, unlimited premium)
- [ ] Milestone badges (7/30/100/365 days)
- [ ] Weekly summary notification

### Compliance
- [x] ATT for iOS — `app_tracking_transparency` package, `NSUserTrackingUsageDescription` in Info.plist, ATT prompt in `consent_service.dart`
- [x] Android AD_ID permission in AndroidManifest.xml
- [x] GDPR consent via Google UMP — `consent_service.dart` + `consent_provider.dart`, ads gated on consent
- [x] "Manage Privacy" in profile settings — re-shows consent form
- [x] Privacy policy updated with GDPR section (legal basis, data retention, rights, ICO reference)
- [ ] Health-adjacent disclaimers — ADHD is health-adjacent; may need store listing disclaimers

### Internationalisation
- [ ] Languages to support at launch
- [ ] Localisation implementation (Flutter intl/arb)
- [ ] Store listing translations

### Pricing & ASO
- [ ] Price localisation — set GBP base price, configure per-country pricing, review top 10 markets
- [ ] Store keyword optimisation — "ADHD planner", "task paralysis", "focus timer", "neurodivergent"
- [ ] Apple subtitle: "ADHD-Friendly Task Manager" (30 chars)

### Brand & Design
- [ ] App icon — professional design direction
- [ ] Store screenshots — curated with marketing copy and device frames
- [ ] Feature graphic (Android)

### Accessibility
- [ ] Screen reader / Semantics support — `Semantics` widgets, proper `labelText` on all inputs
- [ ] Dynamic font scaling — test at 1.0x through 2.0x, ensure no overflow
- [ ] WCAG AA contrast compliance

### Web Presence
- [ ] whattasknow.com landing page
- [ ] Privacy policy hosted on domain

### Infrastructure
- [ ] Analytics platform (PostHog — analytics + feature flags + A/B in one platform)
- [ ] AdMob real IDs
- [ ] Release signing (keystore + iOS certs)
- [ ] Flutter Flavors (dev/staging/prod environments with separate Supabase projects)
- [ ] Force update mechanism — `force_update_helper` or remote config check
- [ ] Feature flags — PostHog or Firebase Remote Config for gradual rollout
- [ ] Deep linking — universal links (iOS) + app links (Android) for group invites, shared tasks

### Release (last)
- [ ] Release builds (AAB + IPA)
- [ ] Store submissions
- [ ] RevenueCat live mode + verify entitlements

### Groups Expansion — Phase 1 (DONE 2026-03-19)
- [x] Database: `group_type`, `event_date`, `leaderboard_period`, `leaderboard_metric` on `groups`; `role`, `allow_task_assignment` on `group_members`; new `group_tasks` table with RLS; `group_task_id`/`group_id`/`group_name` on `tasks`
- [x] Models: `GroupType`, `LeaderboardPeriod`, `LeaderboardMetric` enums; `GroupMember` model; `GroupTask` model with status enum; `Task` now has `isGroupTask` getter
- [x] Providers: `groupMembersProvider`, `groupTasksProvider` (CRUD + 30s auto-refresh + sync RPC); leaderboard uses parameterised `get_group_leaderboard` RPC
- [x] Event Driven Groups: group detail screen (tasks/members tabs), add group task form, assign/claim/start/done flow, task sync to personal list
- [x] F&F Groups: configurable leaderboard period (weekly/monthly/quarterly) and metric (points/tasks/combined)
- [x] Group cards show type badge, route to detail (event) or leaderboard (F&F)
- [x] Create flow: type selection, premium gate on event group creation, period/metric config for F&F
- [x] Personal task integration: group badge on task cards + swipe cards; timer syncs completion to `group_tasks`
- [x] Invite sharing via `share_plus` package
- [x] Routes: `/group-detail`, `/add-group-task`

### Groups Expansion — Phase 2 (TODO)
- [ ] Deep links for group invites (universal links iOS + app links Android)
- [ ] Push notifications for group activity (task assigned, task completed, new member)
- [ ] Activity feed on group detail screen
- [ ] Advanced admin controls (edit group settings, transfer ownership)
- [ ] Real-time updates via Supabase realtime subscriptions (replace 30s polling)

