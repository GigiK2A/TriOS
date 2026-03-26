# TriOS — Design Spec
**Date:** 2026-03-26
**Status:** Approved

---

## 1. Overview

TriOS is a personal study operating system. Every morning the AI generates a personalised daily study plan based on the user's subjects, recent performance, and evening check-in data. The user works through tasks with a built-in timer, does an evening check-in (mood, energy, notes), and the AI adapts the next day's plan accordingly.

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
│   │   └── .env.example     # EXPO_PUBLIC_* vars
│   └── web/                 # Next.js 14 App Router
│       └── .env.example     # NEXT_PUBLIC_* + server secrets
├── packages/
│   ├── api/                 # tRPC router + Anthropic + Stripe services
│   ├── db/                  # Supabase client + generated DB types
│   ├── ui/                  # Cross-platform components
│   └── config/              # Shared tsconfig, ESLint, theme tokens
├── supabase/
│   ├── migrations/          # Versioned SQL migration files
│   └── seed.sql             # Dev seed data
├── turbo.json               # Build pipeline: db → api → apps (parallel)
├── package.json             # npm workspaces root
└── .env.example             # (see Section 10 for full contents)
```

---

## 3. Data Model

All tables use `uuid` PKs with `gen_random_uuid()`. Row Level Security enabled on every table. RLS policy on all user-owned tables: `auth.uid() = user_id`. For `profiles`, `auth.uid() = id`.

The `tasks` table RLS uses the `user_id` column directly — not a join through `plan_id` — to keep the policy simple and index-friendly.

### 3.1 `profiles` (extends `auth.users`)

```sql
CREATE TABLE profiles (
  id                     uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name           text NOT NULL DEFAULT '',
  timezone               text NOT NULL DEFAULT 'UTC',
  stripe_customer_id     text UNIQUE,
  stripe_subscription_id text,
  -- 'free' | 'pro' | 'past_due'
  -- 'past_due' means payment failed; access treated same as 'free' in entitlement checks,
  -- but the client shows a "fix your payment method" banner instead of an upsell prompt.
  subscription_status    text NOT NULL DEFAULT 'free'
                           CHECK (subscription_status IN ('free','pro','past_due')),
  plan_count_this_month  int NOT NULL DEFAULT 0,
  plan_count_reset_at    timestamptz NOT NULL DEFAULT date_trunc('month', now()) + interval '1 month',
  morning_notify_time    text NOT NULL DEFAULT '08:00',  -- HH:MM, user's local time
  evening_notify_time    text NOT NULL DEFAULT '20:00'
);
CREATE INDEX profiles_stripe_customer_id_idx ON profiles(stripe_customer_id);
```

**Profile creation trigger** (in `supabase/migrations/`):

```sql
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS trigger LANGUAGE plpgsql SECURITY DEFINER AS $$
BEGIN
  INSERT INTO profiles (id) VALUES (NEW.id)
  ON CONFLICT (id) DO NOTHING;
  RETURN NEW;
END;
$$;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE PROCEDURE handle_new_user();
```

**`enforceAuth` middleware** must handle a missing `profiles` row (e.g., trigger failure) by throwing `TRPCError({ code: 'UNAUTHORIZED', message: 'PROFILE_MISSING' })` rather than a null-dereference crash.

**Monthly reset logic:** At the top of `plans.generate`, before checking the count, the server issues a single atomic SQL statement:

```sql
UPDATE profiles
SET
  plan_count_this_month = CASE WHEN now() >= plan_count_reset_at THEN 0 ELSE plan_count_this_month END,
  plan_count_reset_at   = CASE WHEN now() >= plan_count_reset_at
                               THEN date_trunc('month', now()) + interval '1 month'
                               ELSE plan_count_reset_at END
WHERE id = $userId
RETURNING *;
```
This collapses reset + profile fetch into one atomic operation. Two concurrent resets both write the same values — harmless.

### 3.2 `subjects`

```sql
CREATE TABLE subjects (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     uuid NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  name        text NOT NULL,
  description text,
  color       text NOT NULL DEFAULT '#6366f1',
  is_active   boolean NOT NULL DEFAULT true,
  sort_order  int NOT NULL DEFAULT 0,
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX subjects_user_id_idx ON subjects(user_id);
```

### 3.3 `study_plans`

`ai_response` stores the full `PlanOutput` object as-is (Zod-parsed). `daily_focus` is also stored as its own queryable column so server-side queries do not need JSON extraction.

```sql
CREATE TABLE study_plans (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      uuid NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  date         date NOT NULL,
  generated_at timestamptz NOT NULL DEFAULT now(),
  daily_focus  text NOT NULL DEFAULT '',
  ai_prompt    text NOT NULL,
  ai_response  jsonb NOT NULL,   -- full PlanOutput stored as-is
  UNIQUE(user_id, date)
);
CREATE INDEX study_plans_user_id_date_idx ON study_plans(user_id, date DESC);
```

### 3.4 `tasks`

```sql
CREATE TABLE tasks (
  id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  plan_id           uuid NOT NULL REFERENCES study_plans(id) ON DELETE CASCADE,
  user_id           uuid NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  subject_id        uuid REFERENCES subjects(id) ON DELETE SET NULL,
  title             text NOT NULL,
  description       text,
  estimated_minutes int NOT NULL,
  order_index       int NOT NULL DEFAULT 0,
  status            text NOT NULL DEFAULT 'pending'
                      CHECK (status IN ('pending','in_progress','completed','skipped')),
  started_at        timestamptz,
  completed_at      timestamptz,
  actual_minutes    int
);
CREATE INDEX tasks_plan_id_status_idx ON tasks(plan_id, status);
CREATE INDEX tasks_user_id_idx ON tasks(user_id);
```

**FK cascade:** tasks cascade-delete with their plan. `subject_id` is SET NULL when a subject is deleted — the task survives with its subject reference cleared.

### 3.5 `checkins`

`completed_task_ids` and `skipped_task_ids` reference tasks that may later be deleted (via plan cascade). Callers must tolerate stale UUIDs — these arrays are used only for AI context assembly and are never joined back to live task rows. This is explicitly acceptable.

```sql
CREATE TABLE checkins (
  id                   uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id              uuid NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  date                 date NOT NULL,
  mood                 int NOT NULL CHECK (mood BETWEEN 1 AND 5),
  energy               int NOT NULL CHECK (energy BETWEEN 1 AND 5),
  notes                text,
  ai_feedback          text,                           -- prose for the user
  adaptation_hints     text[] NOT NULL DEFAULT '{}',  -- instructions for tomorrow's plan
  completed_task_ids   uuid[] NOT NULL DEFAULT '{}',  -- server-computed, stale refs OK
  skipped_task_ids     uuid[] NOT NULL DEFAULT '{}',
  UNIQUE(user_id, date)
);
CREATE INDEX checkins_user_id_date_idx ON checkins(user_id, date DESC);
```

`completed_task_ids` and `skipped_task_ids` are populated **server-side** by `checkins.submit` — the procedure queries `tasks WHERE plan_id = today_plan_id` and partitions by status. The client does not supply these arrays.

---

## 4. Core Loop

### 4.1 Morning — `plans.generate`

**Input:** `{ date?: string }` (defaults to today in user's timezone, ISO format `YYYY-MM-DD`)
**Output:** `{ plan: StudyPlan & { tasks: Task[] } }`

```
1. Load profile atomically with reset (single SQL UPDATE RETURNING, see Section 3.1).
   Throw UNAUTHORIZED/PROFILE_MISSING if no row returned.
2. Check for existing plan for date. If found → return it immediately (no Claude call,
   no count change). This is the fast path for repeated calls on the same date.
3. Free tier gate: if status is 'free' or 'past_due' and plan_count_this_month >= 3,
   throw TRPCError({ code: 'FORBIDDEN', message: 'PLAN_LIMIT_REACHED' }).
4. Assemble AI context: active subjects, last 7 checkins (including adaptation_hints),
   last 7 plan completion rates.
5. Call AnthropicService.generateMorningPlan(context) → PlanOutput (Zod-validated).
6. Atomically insert study_plans + increment count in a single transaction:
     BEGIN;
       INSERT INTO study_plans (...) VALUES (...);  -- may conflict
       UPDATE profiles SET plan_count_this_month = plan_count_this_month + 1
       WHERE id = $userId;
     COMMIT;
   On UNIQUE constraint violation (another concurrent request inserted first):
     ROLLBACK; query the existing plan row and return it. Count is NOT incremented
     because the transaction was rolled back. The winning request already incremented.
     Net result: one plan created, count incremented exactly once — correct.
7. Bulk-insert tasks for the new plan.
8. Return the created plan with tasks.
```

Steps 2 and 6 together prevent double Claude invocations and double count increments.

### 4.2 Day — task management

**`tasks.startTimer`**
- Input: `{ taskId: string }`
- Output: `{ task: Task }`
- Sets `status = 'in_progress'`, `started_at = now()`
- Throws `NOT_FOUND` if task's `user_id` ≠ caller

**`tasks.complete`**
- Input: `{ taskId: string }`
- Output: `{ task: Task }`
- Sets `status = 'completed'`, `completed_at = now()`, `actual_minutes = ceil((now - started_at) / 60)`
- If `started_at` is null, `actual_minutes` is null

**`tasks.updateStatus`** — **free and pro** (skip is a core UX action; undo/re-open is also free)
- Input: `{ taskId: string, status: 'pending' | 'skipped' }`
- Output: `{ task: Task }`
- Used for skip and undo; throws `NOT_FOUND` if task's `user_id` ≠ caller

### 4.3 Evening — `checkins.submit`

**Input:** `{ mood: number, energy: number, notes?: string }`
**Output:** `{ checkin: Checkin }`

```
1. Load today's plan (date = today in user's timezone). If no plan exists, throw
   TRPCError({ code: 'NOT_FOUND', message: 'NO_PLAN_FOR_TODAY' }).
2. Check for existing checkin for today. If found → return it immediately (idempotent;
   React Query offline replay may re-submit this mutation).
3. Query tasks WHERE plan_id = plan.id. Partition IDs by status into
   completed_task_ids and skipped_task_ids.
4. Call AnthropicService.generateEveningFeedback({...}) → FeedbackOutput (Zod-validated).
   At most one Claude call per user per day is possible here: step 2 returns early if a
   checkin for today already exists, and the UNIQUE(user_id, date) constraint prevents
   duplicate rows. No separate rate-limit counter is needed.
5. INSERT INTO checkins (...) ON CONFLICT (user_id, date) DO NOTHING RETURNING *.
   If DO NOTHING triggers (concurrent insert), query and return the existing row.
6. Return the created or existing checkin.
```

---

## 5. tRPC API

### 5.1 Router table

| Router | Procedure | Input | Output | Auth |
|---|---|---|---|---|
| `subjects` | `list` | `{}` | `Subject[]` | user |
| `subjects` | `create` | `{ name, description?, color, sort_order? }` | `Subject` | user |
| `subjects` | `update` | `{ id, name?, description?, color?, is_active?, sort_order? }` | `Subject` | user |
| `subjects` | `delete` | `{ id }` | `{ id }` | user |
| `subjects` | `reorder` | `{ ids: string[] }` | `Subject[]` | user |
| `plans` | `getToday` | `{}` | `(StudyPlan & { tasks: Task[] }) \| null` | user |
| `plans` | `getByDate` | `{ date: string }` | `(StudyPlan & { tasks: Task[] }) \| null` | user |
| `plans` | `generate` | `{ date?: string }` | `StudyPlan & { tasks: Task[] }` | user |
| `plans` | `history` | `{ limit?: number, offset?: number }` | `PlanSummary[]` | pro |
| `tasks` | `startTimer` | `{ taskId: string }` | `Task` | user |
| `tasks` | `complete` | `{ taskId: string }` | `Task` | user |
| `tasks` | `updateStatus` | `{ taskId: string, status: 'pending'\|'skipped' }` | `Task` | user |
| `checkins` | `getToday` | `{}` | `Checkin \| null` | user |
| `checkins` | `submit` | `{ mood: number, energy: number, notes?: string }` | `Checkin` | user |
| `billing` | `createCheckoutSession` | `{ planType: 'monthly'\|'annual', successUrl: string, cancelUrl: string }` | `{ url: string }` | user |
| `billing` | `getPortalUrl` | `{ returnUrl: string }` | `{ url: string }` | user |
| `billing` | `getStatus` | `{}` | `{ status: 'free'\|'pro'\|'past_due', planCount: number, planLimit: number }` | user |

**Pro-only route:** `plans.history` only. All other routes are free + pro.

**`PlanSummary` type:**
```ts
type PlanSummary = {
  id: string;
  date: string;          // YYYY-MM-DD
  daily_focus: string;
  total_tasks: number;
  completed_tasks: number;
  completion_rate: number; // 0–1
  generated_at: string;
};
```

**`subjects.reorder` semantics:** The `ids` array must contain every active subject ID for the user. The procedure sets `sort_order = index` for each ID in order. If any supplied ID does not belong to the caller, the procedure throws `FORBIDDEN`. Partial lists are rejected.

### 5.2 Middleware stack

```
request
  → enforceAuth         reads Supabase JWT; throws UNAUTHORIZED if missing or expired;
                        loads profile row; throws UNAUTHORIZED/PROFILE_MISSING if null;
                        attaches ctx.user + ctx.profile
  → enforceSubscription only on procedures marked 'pro'; throws FORBIDDEN/PRO_REQUIRED
                        if subscription_status !== 'pro'
  → procedure handler
```

**`billing.createCheckoutSession`** accepts `planType: 'monthly' | 'annual'` (not a raw `priceId`). The server maps this to the configured Stripe price IDs:
```ts
const priceId = planType === 'monthly'
  ? process.env.STRIPE_PRICE_PRO_MONTHLY
  : process.env.STRIPE_PRICE_PRO_ANNUAL;
```
This prevents clients from submitting arbitrary price IDs.

### 5.3 tRPC context factory

Both apps call `createContext({ supabaseClient })`. The factory calls `supabaseClient.auth.getUser()` to verify the JWT. Mobile passes a client backed by AsyncStorage; web passes the SSR client backed by the session cookie.

### 5.4 Stripe Webhook (plain Next.js route)

```
POST /api/webhooks/stripe
```

Raw body required — Next.js App Router route must disable body parsing (`export const config = { api: { bodyParser: false } }` equivalent via `req.text()`).

**Supabase client in webhook handler:** Uses the **service role client** (`SUPABASE_SERVICE_ROLE_KEY`) — not the anon client — because there is no authenticated user in the request context. The service role client bypasses RLS, which is required to update `profiles` rows from the webhook. The anon client would be blocked by RLS and silently succeed without writing anything.

**`SUPABASE_SERVICE_ROLE_KEY` usage summary:**
- Stripe webhook handler: service role client (no user session)
- All tRPC procedures: anon client (user JWT injected via tRPC context)
- Profile creation trigger: runs as `SECURITY DEFINER` in Postgres — no app-level service role needed

Verifies `Stripe-Signature` header using `stripe.webhooks.constructEvent`. All handlers are idempotent — they check current DB state before writing:

| Event | Action |
|---|---|
| `checkout.session.completed` | Assert `session.mode === 'subscription'` and `session.customer !== null`. Write `stripe_customer_id` and `stripe_subscription_id`. Set `subscription_status = 'pro'` **only if** current DB status is `'free'` or `'past_due'` — never overwrite a `'pro'` status derived from a more-recent `customer.subscription.updated` event that may have already been processed. |
| `customer.subscription.updated` | Map Stripe subscription `status` field: `active\|trialing → 'pro'`, `past_due\|unpaid\|paused → 'past_due'`, `canceled\|incomplete_expired → 'free'`. Update `stripe_subscription_id`. Idempotent: use `ON CONFLICT (id) DO UPDATE ... WHERE profiles.subscription_status IS DISTINCT FROM excluded.subscription_status` — only write when the derived status actually changes. |
| `customer.subscription.deleted` | Set `subscription_status = 'free'`, `plan_count_this_month = 0`. |
| `invoice.payment_failed` | Set `subscription_status = 'past_due'`. Client shows "fix your payment method" banner. |

**`stripe_customer_id` lifecycle:** `billing.createCheckoutSession` checks if `profile.stripe_customer_id` is already set. If so, passes it as `customer` to `stripe.checkout.sessions.create` to prevent duplicate customers. If not, Stripe creates a new customer; the ID is written to `profiles` on `checkout.session.completed`.

---

## 6. AI Service

**Location:** `packages/api/src/services/ai.ts`

### 6.1 Claude response schemas (Zod)

```ts
export const TaskOutputSchema = z.object({
  subject_name: z.string(),
  title: z.string(),
  description: z.string(),
  estimated_minutes: z.number().int().min(5).max(180),
});

export const PlanOutputSchema = z.object({
  daily_focus: z.string(),
  tasks: z.array(TaskOutputSchema).min(1).max(10),
});

export const FeedbackOutputSchema = z.object({
  feedback: z.string(),
  adaptation_hints: z.array(z.string()).max(5),
});

export type PlanOutput = z.infer<typeof PlanOutputSchema>;
export type FeedbackOutput = z.infer<typeof FeedbackOutputSchema>;
```

### 6.2 Service interface

```ts
class AnthropicService {
  generateMorningPlan(ctx: {
    subjects: Subject[];
    last7Checkins: Array<Pick<Checkin, 'date'|'mood'|'energy'|'notes'|'adaptation_hints'>>;
    last7CompletionRates: number[];  // 0–1 per day, index 0 = most recent
  }): Promise<PlanOutput>

  generateEveningFeedback(ctx: {
    mood: number;
    energy: number;
    notes: string | null;
    completedTasks: Pick<Task, 'title'|'subject_id'|'actual_minutes'>[];
    skippedTasks: Pick<Task, 'title'|'subject_id'>[];
    subjects: Subject[];
  }): Promise<FeedbackOutput>
}
```

- Wraps `@anthropic-ai/sdk`, model `claude-sonnet-4-5`
- Both methods prompt Claude to return JSON, then parse and validate with Zod
- Validation failure → `TRPCError({ code: 'INTERNAL_SERVER_ERROR', message: 'AI_RESPONSE_INVALID' })`
- Claude API / network error → `TRPCError({ code: 'INTERNAL_SERVER_ERROR', message: 'AI_UNAVAILABLE' })`
- Free-tier gate checked **before** calling Claude
- **Token limits:**
  - `generateMorningPlan`: `max_tokens: 1024`. Input context capped at 6 000 tokens; `notes` and `adaptation_hints` fields are truncated to 500 chars each before inclusion.
  - `generateEveningFeedback`: `max_tokens: 512`. `notes` input truncated to 500 chars.
- **Evening feedback rate limit:** naturally capped at one Claude call per user per day by the UNIQUE(user_id, date) constraint on `checkins` and the early-return in step 2 of `checkins.submit`. No additional counter required.

---

## 7. Error Handling Strategy

### 7.1 tRPC error vocabulary

| Code | Message | Client behaviour |
|---|---|---|
| `UNAUTHORIZED` | `UNAUTHENTICATED` | Redirect to login |
| `UNAUTHORIZED` | `PROFILE_MISSING` | Sign out + redirect to login |
| `FORBIDDEN` | `PLAN_LIMIT_REACHED` | Show upgrade prompt (free tier exhausted) |
| `FORBIDDEN` | `PRO_REQUIRED` | Show upgrade prompt (pro-only route) |
| `NOT_FOUND` | `NO_PLAN_FOR_TODAY` | Show "generate your plan" CTA |
| `NOT_FOUND` | _(default)_ | Show 404 state in UI |
| `CONFLICT` | _(default)_ | Return existing resource silently |
| `INTERNAL_SERVER_ERROR` | `AI_RESPONSE_INVALID` | Show "Something went wrong, try again" toast |
| `INTERNAL_SERVER_ERROR` | `AI_UNAVAILABLE` | Show "AI is unavailable, try again" toast |

### 7.2 Retry policy

No automatic retries on AI calls. Claude failures surface immediately with a "Try again" action. Stripe calls use Stripe's built-in idempotency keys passed from the tRPC procedure.

### 7.3 Network unavailability (mobile)

React Query `networkMode: 'offlineFirst'` set globally. Mutations are queued and replayed on reconnect. The Zustand timer continues offline; `tasks.complete` is queued and flushed on reconnect.

---

## 8. Apps

### 8.1 `apps/mobile` — Expo bare + Expo Router

**Sign-up / sign-in:** Email + password via `supabase.auth.signUp` / `supabase.auth.signInWithPassword`. The `(auth)/login.tsx` screen handles both flows with a toggle. On first sign-up, the `handle_new_user` trigger creates the `profiles` row automatically.

**Mobile session management:**
- `@supabase/supabase-js` initialised with `AsyncStorage` as the session storage adapter
- `supabase.auth.onAuthStateChange` listener runs for the app lifetime and refreshes tokens automatically
- The `onAuthStateChange` listener caches the current `Session` object in the Zustand store whenever it changes. The tRPC client's `getToken` callback reads `access_token` from this cached session — it does NOT call `getUser()` or `getSession()` per request (both are async and would add latency to every mutation).
- The server-side tRPC context factory calls `supabase.auth.getUser()` to validate the token it receives — this is where server-side validation happens, not the client.
- When the Supabase client refreshes a token via `onAuthStateChange`, the new session is written to the Zustand store automatically, so the next `getToken` call returns the fresh token.
- `getSession()` is acceptable for reading the locally cached token string on the client; it must NOT be used as a substitute for server-side validation.

**Screen structure:**
```
app/
  (auth)/login.tsx
  (tabs)/today.tsx          # Task list + Zustand timer
  (tabs)/subjects.tsx
  (tabs)/history.tsx
  (tabs)/settings.tsx
  checkin.tsx               # Evening check-in modal (stack over tabs)
```

**Timer state (Zustand + AsyncStorage):**
```ts
interface TimerStore {
  activeTaskId: string | null;
  startedAt: number | null;   // epoch ms — persisted to AsyncStorage
  elapsedMs: number;
  start(taskId: string): void;
  stop(): void;
  tick(): void;               // called every second via setInterval
}
```
On app foreground, `elapsedMs` is recomputed from `Date.now() - startedAt`.

**Expo Notifications:** Two local notifications scheduled on each app open:
- Morning: "Your study plan is ready" at `profile.morning_notify_time` local time
- Evening: "How did your study session go?" at `profile.evening_notify_time` local time

### 8.2 `apps/web` — Next.js 14 App Router

**Sign-up / sign-in:** Same Supabase email + password flow, rendered in `/` (landing page) with a modal or dedicated `/login` route.

**Supabase SSR — `middleware.ts` (required):** A Next.js middleware file at `apps/web/middleware.ts` uses `@supabase/ssr`'s `createServerClient` to refresh the session cookie on every request. Without this, access tokens expire and server components see a null session.

```ts
// apps/web/middleware.ts
import { createServerClient } from '@supabase/ssr';
import { NextResponse, type NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
  let response = NextResponse.next({ request: { headers: request.headers } });
  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    { cookies: { /* get/set/remove helpers */ } }
  );
  await supabase.auth.getUser(); // refreshes token if needed
  return response;
}
export const config = { matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'] };
```

**Route structure:**
```
app/
  page.tsx                            # Landing / marketing + sign-in
  (app)/layout.tsx                    # Auth guard (redirect to / if no session) + sidebar
  (app)/today/page.tsx
  (app)/subjects/page.tsx
  (app)/history/page.tsx              # Renders <ProGate> if status !== 'pro'
  (app)/settings/page.tsx
  (app)/billing/page.tsx
  api/trpc/[trpc]/route.ts            # tRPC HTTP handler
  api/webhooks/stripe/route.ts        # Raw body — uses req.text()
```

**next.config.js — file extension resolution:**
```js
// apps/web/next.config.js
const nextConfig = {
  experimental: {
    extensionAlias: {
      '.js': ['.web.tsx', '.web.ts', '.tsx', '.ts', '.js'],
    },
  },
};
```
This ensures `.web.tsx` files in `packages/ui` are resolved before `.native.tsx` when bundled by Next.js.

### 8.3 `packages/ui` — cross-platform components

**Strategy:** Platform-specific file extensions. Metro resolves `.native.tsx`; Next.js resolves `.web.tsx` via `extensionAlias`. The `index.ts` re-exports using the plain name — the bundler picks the correct platform file.

```
packages/ui/src/components/Button/
  Button.types.ts       # Props interface only — no JSX, no imports from RN or web
  Button.native.tsx     # React Native implementation (View + Pressable + NativeWind)
  Button.web.tsx        # Web implementation (HTML <button> + Tailwind)
  index.ts              # export { Button } from './Button'  ← bundler resolves platform
```

`Button.types.ts` contains only the TypeScript interface — no JSX, no platform primitives. Both `.native.tsx` and `.web.tsx` import and satisfy this interface.

**Shared components:** `Button`, `Card`, `Input`, `Badge`, `ProgressBar`, `TaskItem`, `SubjectChip`, `TimerDisplay`, `CheckinSlider`

Design tokens in `packages/config/src/theme.ts` — consumed as NativeWind config on mobile, Tailwind config on web.

---

## 9. Subscription Model

| Tier | Plans/month | Features |
|---|---|---|
| Free | 3 | AI plan generation, timer, check-in, subjects |
| Past due | 3 | Same as free; client shows payment-fix banner |
| Pro | Unlimited | All free features + plan history (`plans.history`) |

Two Stripe prices: Pro Monthly (`STRIPE_PRICE_PRO_MONTHLY`) + Pro Annual (`STRIPE_PRICE_PRO_ANNUAL`). Customer Portal enabled for self-service cancellation and plan change.

---

## 10. Environment Variables

### Root `.env.example` (documents all vars)

```bash
# ── Supabase ──────────────────────────────────────────────────
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
# Used by Supabase CLI for migrations (supabase db push)
SUPABASE_PROJECT_REF=your-project-ref
SUPABASE_DB_PASSWORD=your-db-password

# ── Anthropic ─────────────────────────────────────────────────
ANTHROPIC_API_KEY=sk-ant-...

# ── Stripe ────────────────────────────────────────────────────
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_PRICE_PRO_MONTHLY=price_...
STRIPE_PRICE_PRO_ANNUAL=price_...

# ── Web app ───────────────────────────────────────────────────
NEXT_PUBLIC_APP_URL=http://localhost:3000
# ^ Used as the tRPC base URL for mobile in local dev.
#   On production, set to your deployed domain.

# ── Mobile app ────────────────────────────────────────────────
# Copy these into apps/mobile/.env (not committed)
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
# tRPC endpoint: iOS Simulator → http://localhost:3000/api/trpc
#                Android Emulator → http://10.0.2.2:3000/api/trpc
#                Physical device → http://192.168.x.x:3000/api/trpc
EXPO_PUBLIC_API_URL=http://localhost:3000/api/trpc
```

Server-side vars (`ANTHROPIC_API_KEY`, `STRIPE_SECRET_KEY`, etc.) are available to `packages/api` at runtime via the Next.js process — they never need to be set at the package level directly.

---

## 11. TypeScript Config

- `strict: true` everywhere
- Shared base in `packages/config/tsconfig/base.json`
- Each package and app extends the base
- `moduleResolution: "bundler"` for Next.js; `"node16"` for shared packages

---

## 12. Out of Scope (v1)

- Push notification server (Expo handles local scheduling client-side)
- Social / sharing features
- Custom AI model selection
- Offline AI plan generation
- APNs / FCM native push (local notifications only)
