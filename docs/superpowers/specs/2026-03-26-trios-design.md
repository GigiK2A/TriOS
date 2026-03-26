# TriOS — Design Spec
**Date:** 2026-03-26
**Status:** Approved

---

## 1. Overview

TriOS is a personal study operating system. Every morning the AI generates a personalised daily study plan based on the user's subjects, recent performance and evening check-in data. The user works through tasks with a built-in timer, does an evening check-in (mood, energy, notes), and the AI adapts the next day's plan accordingly.

**Stack:** React Native (Expo bare) + Next.js 14 + Supabase (hosted) + Claude claude-sonnet-4-5 + Stripe subscriptions
**Monorepo tooling:** Turborepo + npm workspaces
**API layer:** tRPC (end-to-end type safety across all packages)
**Client state:** Zustand
**Styling:** NativeWind (mobile) + Tailwind CSS (web), shared design tokens

---

## 2. Monorepo Structure

```
trios/
├── apps/
│   ├── mobile/              # Expo bare (React Native + Expo Router)
│   └── web/                 # Next.js 14 App Router
├── packages/
│   ├── api/                 # tRPC router + Anthropic + Stripe services
│   ├── db/                  # Supabase client + generated DB types
│   ├── ui/                  # Cross-platform components
│   └── config/              # Shared tsconfig, ESLint, theme tokens
├── supabase/
│   ├── migrations/          # Versioned SQL migration files
│   └── seed.sql             # Dev seed data
├── turbo.json               # Build pipeline
├── package.json             # npm workspaces root
└── .env.example             # All required vars documented
```

**Build pipeline:** `db` → `api` → `apps` (parallel). `turbo run dev` starts everything in dependency order.

---

## 3. Data Model

All tables use `uuid` PKs with `gen_random_uuid()`. Row Level Security enabled on every table — users can only read/write their own rows.

### `profiles` (extends `auth.users`)
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | references auth.users |
| display_name | text | |
| timezone | text | IANA timezone string |
| stripe_customer_id | text | nullable |
| stripe_subscription_id | text | nullable |
| subscription_status | text | `free` \| `pro` |
| plan_count_this_month | int | free tier gate |
| plan_count_reset_at | timestamptz | resets monthly |

### `subjects`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | → profiles.id |
| name | text | |
| description | text | nullable |
| color | text | hex string |
| is_active | boolean | |
| sort_order | int | |

### `study_plans`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | → profiles.id |
| date | date | unique per user |
| generated_at | timestamptz | |
| ai_prompt | text | full prompt sent to Claude |
| ai_response | jsonb | raw structured output |

### `tasks`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| plan_id | uuid FK | → study_plans.id |
| user_id | uuid FK | → profiles.id |
| subject_id | uuid FK | → subjects.id |
| title | text | |
| description | text | nullable |
| estimated_minutes | int | |
| order_index | int | |
| status | text | `pending` \| `in_progress` \| `completed` \| `skipped` |
| started_at | timestamptz | nullable |
| completed_at | timestamptz | nullable |
| actual_minutes | int | nullable |

### `checkins`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK | → profiles.id |
| date | date | unique per user |
| mood | int | 1–5 |
| energy | int | 1–5 |
| notes | text | nullable |
| ai_feedback | text | Claude's 2–3 sentence response |
| completed_task_ids | uuid[] | denormalised for AI context |
| skipped_task_ids | uuid[] | denormalised for AI context |

---

## 4. Core Loop

### Morning
1. User opens app (or configured cron triggers)
2. `plans.generate` tRPC procedure runs:
   - Free tier: `plan_count_this_month < 3`, else returns `SUBSCRIPTION_REQUIRED` error
   - Guard: no plan exists for today yet
3. AI context assembled: `{ subjects[], last_7_checkins[], last_7_plans_completion_rates[] }`
4. Claude claude-sonnet-4-5 called → returns `{ tasks: Task[] }` validated with Zod before persist
5. `study_plans` + `tasks` rows inserted. User sees today's plan.

### Day
6. User taps task → `status: in_progress`, `started_at: now`, Zustand timer starts
7. User marks done → `status: completed`, `actual_minutes` calculated from `started_at`
8. User skips → `status: skipped` (feeds back into evening context)

### Evening
9. `checkins.submit` receives `{ mood, energy, notes }`
10. Claude called (smaller prompt) → 2–3 sentence feedback + `adaptation_hints: string[]`
11. `checkins.ai_feedback` stored. Next morning's plan generation includes `adaptation_hints`.

---

## 5. tRPC API

### Routers (`packages/api/src/routers/`)

| Router | Procedures |
|---|---|
| `subjects` | `list`, `create`, `update`, `delete`, `reorder` |
| `plans` | `getToday`, `getByDate`, `generate` |
| `tasks` | `updateStatus`, `startTimer`, `complete` |
| `checkins` | `getToday`, `submit` |
| `billing` | `createCheckoutSession`, `getPortalUrl`, `getStatus` |

### Middleware
```
request → enforceAuth → enforceSubscription (pro-only routes) → procedure
```
`enforceAuth` reads the Supabase session injected into tRPC context. Both apps pass their Supabase client into the context factory — one auth implementation, zero duplication.

### Stripe Webhook (plain Next.js route — not tRPC)
```
POST /api/webhooks/stripe
```
Verifies `Stripe-Signature` header against raw body. Handles:
- `checkout.session.completed` → set `subscription_status = pro`
- `customer.subscription.updated` → sync status + billing period
- `customer.subscription.deleted` → set `subscription_status = free`, reset `plan_count_this_month`

`billing.createCheckoutSession` embeds `user_id` in Stripe metadata so the webhook can update the correct profile row.

### `packages/api` exports
- `appRouter` — root tRPC router (imported server-side by web)
- `createTRPCClient` — factory for mobile (fetch transport)
- All Zod input/output schemas — shared across both apps

---

## 6. AI Service

**Location:** `packages/api/src/services/ai.ts`

```ts
class AnthropicService {
  generateMorningPlan(ctx: PlanContext): Promise<PlanOutput>
  generateEveningFeedback(ctx: FeedbackContext): Promise<FeedbackOutput>
}
```

- Wraps `@anthropic-ai/sdk`
- Zod schemas validate all Claude responses before any DB write
- `ai_response jsonb` stores raw output — allows reparsing without re-calling the API if schema evolves
- Free tier gate checked before calling Claude (not after) to avoid wasted API spend

---

## 7. Apps

### `apps/mobile` — Expo bare + Expo Router
```
app/
  (auth)/login.tsx
  (tabs)/today.tsx          # Task list + timer
  (tabs)/subjects.tsx
  (tabs)/history.tsx
  (tabs)/settings.tsx
  checkin.tsx               # Evening check-in modal
```
- Timer: Zustand store with AsyncStorage persistence (survives backgrounding)
- Expo Notifications: morning plan ready + evening check-in reminders
- tRPC client uses fetch transport against the web app's `/api/trpc` endpoint

### `apps/web` — Next.js 14 App Router
```
app/
  page.tsx                  # Landing / marketing
  (app)/layout.tsx          # Auth guard + sidebar
  (app)/today/page.tsx
  (app)/subjects/page.tsx
  (app)/history/page.tsx
  (app)/settings/page.tsx
  (app)/billing/page.tsx    # Stripe Customer Portal redirect
  api/trpc/[trpc]/route.ts  # tRPC HTTP handler
  api/webhooks/stripe/route.ts
```
- Server components call tRPC procedures directly (no HTTP hop)
- Client components use tRPC React Query hooks
- Supabase SSR helpers manage session cookie

### `packages/ui` — shared components
`Button`, `Card`, `Input`, `Badge`, `ProgressBar`, `TaskItem`, `SubjectChip`, `TimerDisplay`, `CheckinSlider`

Same component API on both platforms. NativeWind on mobile, Tailwind on web.

---

## 8. Subscription Model

| Tier | Plans/month | Features |
|---|---|---|
| Free | 3 | AI plan generation, timer, check-in |
| Pro | Unlimited | All free features + history analytics |

Two Stripe prices: Pro Monthly + Pro Annual. Customer Portal enabled for self-service cancellation / plan change.

---

## 9. Environment Variables

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Anthropic
ANTHROPIC_API_KEY=

# Stripe
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_PRICE_PRO_MONTHLY=
STRIPE_PRICE_PRO_ANNUAL=

# App
NEXT_PUBLIC_APP_URL=
```

---

## 10. TypeScript Config

- `strict: true` everywhere
- Shared base `tsconfig.json` in `packages/config`
- Each package/app extends the base
- Path aliases configured in Turborepo pipeline so cross-package imports resolve

---

## 11. Out of Scope (v1)

- Push notification server (Expo handles scheduling client-side)
- Analytics dashboard (history screen shows raw completion data only)
- Social / sharing features
- Custom AI model selection
- Offline mode beyond timer persistence
