# Research findings

Moved from CLAUDE.md on 19 Dec 2026 to keep CLAUDE.md short. Content unchanged.

## Deep Research Findings (2026-03-15)

### Market Intelligence
- **Tiimo** (iPhone App of the Year 2025): visual timeline, AI co-planner, mood tracking — sets the bar for ADHD apps
- **Finch**: micro-goals + compassionate mechanics (no punishing streaks) — models emotional design
- **ADHD users have 40% higher app abandonment rates** — onboarding and first-session experience are make-or-break
- **Hard paywalls outperform soft freemium** (78% vs 45% trial starts) — current 20-task soft limit may underperform
- **Social features boost retention 40%**, engagement 35%, revenue 2.8x — groups feature is an asset
- **Streaks + milestones reduce 30-day churn by 35%** — gamification is essential, not optional
- **Simple single-tier pricing** reduces choice paralysis for ADHD users

### Design Trends (2025-2026)
- Glassmorphism / liquid glass effects
- Earthy/refined green palettes (shifting away from pure purple)
- Gesture-first navigation (swipe-heavy — aligns well with Whatnow's swipe UX)
- Skeleton/shimmer loading screens (not spinners)
- Micro-animations and haptic feedback for dopamine hits

### Current App Gaps (by severity)

**CRITICAL — blocks store acceptance or causes crashes**
1. Zero widget/integration tests — store reviewers may reject; no regression safety net
2. No App Tracking Transparency (ATT) — iOS will reject with AdMob
3. No GDPR consent flow — legal requirement for UK/EU users
4. No crash reporting — flying blind in production

**HIGH — significantly hurts retention/conversion**
5. No onboarding flow at all — users land in empty task list
6. No notification/reminder system — ADHD users need external prompts
7. No haptic feedback or micro-animations — missing dopamine reinforcement
8. Timer progress lost on app kill — frustrating for core feature
9. No skeleton/shimmer loading screens — feels broken on slow connections
10. All strings hardcoded — no localisation possible
11. No accessibility (font scaling, screen readers, contrast ratios)

**MEDIUM — expected for quality apps**
12. No deep linking / universal links
13. No pagination (task list will degrade with many tasks)
14. No autofocus on form fields
15. No page transition animations
16. No force-update mechanism for breaking changes
17. No feature flags for gradual rollout

### Store Keywords & ASO
- **Primary (high intent):** ADHD planner, ADHD task manager, task paralysis, executive function, focus timer
- **Secondary (broader reach):** to do list ADHD, daily planner, simple task manager, one task at a time, mindful productivity
- **Long-tail (low competition):** task overwhelm help, ADHD friendly app, neurodivergent planner, decision fatigue app
- **Avoid:** "productivity" (saturated), "todo list" (dominated by Todoist/TickTick), "habit tracker" (different category)
- Apple keyword field (100 chars): `ADHD,planner,task paralysis,focus,timer,executive function,neurodivergent,simple,one task`
- Google Play: include "ADHD" and "task" in title + short description
- **Apple subtitle** (30 chars): "ADHD-Friendly Task Manager"

### Streak & Widget Concepts

**Compassionate streak mechanics (Finch-style):**
- Daily streak: complete ≥1 task to maintain
- Compassionate miss handling: "You missed yesterday — that's okay! Your streak is paused, not lost."
- Freeze days: 2 free/month (premium gets unlimited)
- Milestones: 7/30/100/365-day badges with celebration animations
- Weekly summary: Sunday evening notification with task count and top category

**Home screen widgets (`home_widget` package):**
- "Next Task" widget — shows next recommended task with tap-to-complete
- "Daily Streak" widget — flame icon + streak count
- "Progress Ring" widget — circular progress for daily goal
- Start with small (2×2) "Next Task" widget

### Event Driven Groups (Phase 1 IMPLEMENTED 2026-03-19)
Two group types now live: **Event Driven** (premium-only creation) and **Friends & Family** (free).
- **Core mechanics (done):** group task pool, task claiming, admin assignment, status visibility, role-based permissions (admin/member)
- **Status flow:** Unassigned → Claimed → In Progress → Done
- **Use cases:** party planning, household chores, team projects, ADHD accountability partners
- **Technical:** `group_tasks` table with RLS, `group_members` with roles, `get_group_leaderboard` RPC (parameterised period/metric), `sync_group_task_to_user` RPC, group tasks sync to personal task list
- **Phase 2 remaining:** deep links, push notifications, realtime subscriptions, activity feed, advanced admin controls

### Price Localisation
- Set GBP base price, use Apple/Google automatic localisation, manually review top 10 markets
- Key markets: UK (home), US (largest English market), EU (GDPR territory), India/Brazil/SEA (high growth, low price sensitivity)
- RevenueCat handles per-country pricing natively via App Store / Play Store price tiers

---

