# 🚛 TowDispatch — Towing Job Dispatch & Driver App

> **A two-role (admin ↔ driver) towing-job dispatch tool**: admins create and assign recovery jobs,
> drivers accept and run them on their phones, and every change syncs live over Supabase Realtime.
> Internal demo project — private, not publicly linked.

![Vite](https://img.shields.io/badge/Vite-5-646CFF)
![React](https://img.shields.io/badge/React-18-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6)
![Supabase](https://img.shields.io/badge/Supabase-Auth%2BPostgres%2BRLS-3FCF8E)
![Tailwind](https://img.shields.io/badge/Tailwind-3-06B6D4)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-Radix-000000)
![Capacitor](https://img.shields.io/badge/Capacitor-7-119EFF)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-FF4154)
![Deploy](https://img.shields.io/badge/deploy-Vercel-000000)
![Status](https://img.shields.io/badge/status-internal%2Fdemo-orange)

---

## TL;DR

**The problem.** A towing operation runs on phone calls and a whiteboard: the dispatcher takes a recovery
request, picks a driver and truck, and reads out the address — then has no live view of who has accepted,
who is en route, who finished, and which jobs got paid. Drivers, meanwhile, work off scribbled notes.

**The solution.** A single app with two roles. The **admin** logs a job (customer, vehicle, pickup/drop-off,
pricing) and either assigns it to a driver immediately or leaves it pending. The **driver** sees only their
own jobs on a mobile-first screen, accepts them, advances them through `assigned → in_progress → completed`,
and confirms payment. Both sides stay in sync through a **Supabase Realtime** subscription on the `jobs`
table, so the dispatcher's board updates the moment a driver acts — no refresh, no phone call.

**Why it's interesting.** It's a compact, real-time, role-scoped CRUD app built on a single shared `Job`
shape: one Postgres table, row-level security, a live channel, and a job-status state machine drive the
entire admin and driver experience. It's also wrapped with **Capacitor** so the same React build ships as a
native mobile app.

| | Whiteboard + phone calls | TowDispatch |
|---|---|---|
| Job assignment | Verbal, no record | Logged job, assigned to a driver + truck |
| Driver's view | Scribbled notes | Own jobs only (RLS-scoped), live |
| Status visibility | "Call and ask" | `pending → assigned → in_progress → completed → cancelled` |
| Payment tracking | Separate book | Per-job `payment_status` + confirmation dialog |
| Reporting | Manual tally | Filter by driver/date → CSV export |

---

## What it does

### Admin (`/admin`) — hash-routed dispatcher console

| Tab | Component | What it does |
|---|---|---|
| **Create Job** | `JobForm` | Log a recovery job: customer, phone, vehicle (plate/model/type), pickup/drop-off, recovery type (Towing / Battery), payment method (Cash / Card / Credit), pricing (towing amount, production cost, CW, total). Assign a driver + truck now, or leave it pending. |
| **Manage Jobs** | `ManageJobs` | The dispatch board — browse, filter, edit (`JobEditForm`), inspect (`JobDetailView`), reassign, and cancel jobs across all statuses. |
| **Drivers** | `DriverList` / `DriverManagement` | Create, edit, enable/disable drivers; view a driver's job history (`DriverJobHistory`). |
| **Reports** | `ReportGenerator` | Filter jobs by driver and date range, preview a table, and export to **CSV**. |

### Driver (`/driver`) — mobile-first job runner

- **Own jobs only** — the job query and the Realtime channel are both filtered to `driver_id = <me>`, enforced again by RLS.
- **Job lifecycle** — accept a pending-acceptance job, mark `in_progress`, then `completed`; cancel with a recorded cancellation amount/status.
- **Payment confirmation** — `PaymentConfirmationDialog` records when a completed job was actually paid.
- **Rich job card** — `JobCard` surfaces the full job detail set drivers need in the field.

### Cross-cutting

- **Two-role auth** — admin and driver log in through the same screen; the login flow verifies the account's role before letting them in, and each route redirects the wrong role away.
- **In-app notifications** — when a job is created without a driver, a `notifications` row is inserted for every admin (RLS-scoped to the recipient).
- **Offline banner** — a top-of-screen warning when the browser goes offline.
- **Auto-refresh on focus** — jobs and status counts refetch when the tab regains visibility, as a backstop to the live subscription.

---

## How it works

```
 ADMIN (/admin)                         SUPABASE                         DRIVER (/driver)
 ─────────────                    ──────────────────────                 ──────────────
 JobForm ──create──►   ┌──────────────────────────────────┐
                       │  Postgres: jobs / drivers /        │
 ManageJobs ─edit────► │           notifications  (+ RLS)   │ ◄──accept / start / complete── JobCard
 (assign / cancel)     │                                    │ ◄──confirm payment──────────── PaymentDialog
                       │  Auth: profiles (role: admin|driver)│
                       └──────────────┬─────────────────────┘
                                      │  Realtime channel: postgres_changes on `jobs`
              fetch + live update ◄───┴───► fetch + live update (filter: driver_id = me)
                       (useJobs — shared hook, role-aware query + subscription)
```

- **One shared hook, two roles.** `useJobs` is the spine: it fetches `jobs` (all rows for admin, `driver_id`-scoped for drivers), computes status counts, subscribes to a `postgres_changes` channel on the `jobs` table, and exposes `createJob` / status transitions. The same hook powers both consoles.
- **State machine.** A job moves `pending → pending_acceptance → assigned → in_progress → completed`, with `cancelled` as a terminal branch; payments track separately as `pending → completed / failed / not_applicable`. Both enums live in `src/types/jobTypes.ts`.
- **Security model.** Three tables (`drivers`, `jobs`, `notifications`) have RLS enabled; notifications are owner-scoped (`auth.uid() = user_id`), and a `BEFORE UPDATE` trigger keeps `updated_at` fresh on `jobs`.

---

## Tech stack

- **Vite 5** + **React 18** + **TypeScript 5** (SWC via `@vitejs/plugin-react-swc`)
- **shadcn/ui** — Radix UI primitives + `class-variance-authority` + `tailwind-merge`; **Tailwind 3** (+ `@tailwindcss/typography`, `tailwindcss-animate`)
- **Supabase** (`@supabase/supabase-js`) — Auth, Postgres, Realtime, Row-Level Security
- **TanStack Query 5** — client provider/cache; data access is hand-rolled around the Supabase client + a retry helper
- **react-router-dom 6** — routing · **react-hook-form** + **zod** (`@hookform/resolvers`) — forms/validation
- **Capacitor 7** — `@capacitor/core`, `app`, `local-notifications`, `network`, `splash-screen` (native wrapper)
- **Recharts** — charts · **date-fns** — date handling · **sonner** — toasts · **lucide-react** — icons
- **Deploy:** Vercel (SPA rewrite to `/`) · **Tooling:** ESLint 9, `lovable-tagger` (dev). Scaffolded with Lovable.

---

## Project structure

```
tow-dispatch/                       # repo root (Vite SPA)
├── index.html                      # entry; title "TowDispatch", Capacitor-friendly CSP/meta
├── package.json                    # vite_react_shadcn_ts — scripts: dev / build / build:dev / lint / preview
├── vite.config.ts                  # port 8080, "@/" alias, base "./" (Capacitor), lovable-tagger in dev
├── vercel.json                     # SPA rewrite (all routes → "/")
├── tailwind.config.ts · components.json · eslint.config.js · postcss.config.js
├── setup_db.sql                    # ⚠️ legacy: profiles table + bcrypt + authenticate_user() RPC
├── supabase_setup.sql              # ⭐ live schema: drivers / jobs / notifications + RLS + triggers
├── requirements/                   # product spec (frontend.md) + UI reference screenshots (PNGs)
└── src/
    ├── App.tsx                     # routes: /login · /admin · /driver · *; offline banner
    ├── pages/                      # Login · Admin (hash tabs) · Driver · Index · NotFound
    ├── components/
    │   ├── admin/                  # JobForm · ManageJobs · JobEditForm · JobDetailView
    │   │                           #   DriverList · DriverManagement · DriverJobHistory · ReportGenerator
    │   ├── driver/                 # JobCard · JobList · PaymentConfirmationDialog
    │   ├── auth/                   # AuthProvider · authMethods · login forms · ProtectedRoutes · useSessionManager
    │   ├── layout/                 # Header (role nav) · Layout
    │   └── ui/                     # shadcn/ui primitives
    ├── hooks/                      # ⭐ useJobs (fetch + realtime + status machine) · useDrivers · useDriversAndTrucks
    │   │                           #   useAutoRefresh · useResponsive · use-mobile
    ├── lib/                        # supabase (client) · supabaseService · supabaseRetry · setupAdmin · utils
    ├── api/drivers/                # createDriver · fetchDrivers · updateDriver · deleteDriver
    ├── types/                      # jobTypes · driverTypes · truckTypes
    ├── contexts/                   # LoadingContext
    └── utils/                      # localStorageUtils
```

---

## Getting started

The only hard requirement is **Node.js + npm**.

```bash
git clone https://github.com/CyberG7-org/tow-dispatch.git
cd tow-dispatch
npm i

cp .env.example .env        # then fill in your Supabase project values
npm run dev                 # Vite dev server on http://localhost:8080
```

`.env` keys (see `.env.example`):

```bash
VITE_SUPABASE_URL=your_supabase_url_here
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key_here
```

**Database** — run `supabase_setup.sql` against your Supabase Postgres to create the `drivers`, `jobs`, and
`notifications` tables, RLS policies, and the `updated_at` trigger.

**Scripts**

```bash
npm run dev          # Vite dev server (port 8080)
npm run build        # production build
npm run build:dev    # development-mode build
npm run preview      # preview the production build
npm run lint         # ESLint
```

> Capacitor 7 packages are installed for native iOS/Android wrapping; `vite.config.ts` already sets
> `base: './'` and the UI checks `window.Capacitor?.isNativePlatform?.()` to adapt layout for native shells.

---

## Engineering highlights

- **Role-scoped realtime, enforced twice.** `useJobs` filters both the initial query *and* the `postgres_changes` subscription by `driver_id` for drivers, and Postgres RLS enforces the same boundary server-side — so a driver can't see another driver's jobs even if the client misbehaves.
- **One hook drives two products.** The admin board and the driver runner share a single `useJobs` hook and one `Job` type; the only divergence is the role-aware query filter and which components render.
- **Explicit job/payment state machines.** Job status and payment status are modelled as discriminated string-literal unions in `jobTypes.ts`, with timestamps (`assigned_at`, `started_at`, `completed_at`, `cancelled_at`, `payment_received_at`) recorded at each transition.
- **Resilience touches.** A `supabaseRetry` helper, a `SupabaseHealthCheck` component, an offline banner, and visibility-change refetching make the app tolerant of flaky field connectivity.
- **Native-ready from one codebase.** Capacitor config + native-platform layout branches mean the same Vite/React build can ship to the web (Vercel SPA) and to mobile.

---

## Status & limitations

- **Internal / demo project** (private repo). There is no test suite or CI in the repo.
- **Two auth models exist; only one runs.** The live app authenticates via **Supabase Auth** (`signInWithPassword`) and reads a `profiles` row for the role. The committed `setup_db.sql` (a custom `profiles` table with bcrypt + an `authenticate_user()` RPC) and a `ADMIN_USER` mock object in `authMethods.ts` are **legacy/unused** — treat the running code as source of truth.
- **"Export to Excel" actually exports CSV.** `ReportGenerator.exportToExcel()` builds a `text/csv` Blob; the button is even labelled "Export to CSV". The `xlsx` / `@types/xlsx` dependencies are installed but **not used** — candidates for removal or for finishing the real spreadsheet export.
- **Some Capacitor plugins are declared but not wired.** `@capacitor/local-notifications`, `@capacitor/network`, and `@capacitor/splash-screen` appear in `package.json` but aren't imported in `src/`; the offline banner uses the browser `navigator.onLine` API, not Capacitor Network. Native push/local notifications are not yet implemented in the committed source.
- **Secrets in the tree.** `src/lib/supabase.ts` hardcodes a Supabase URL + anon-key fallback, and a `.env` file is committed. The anon key is public by design, but these should be moved fully to environment variables and the `.env` removed from version control.
- **The default README is the Lovable/Vite boilerplate** — this document supersedes it.

---

## Ownership

Internal **CyberG7** project — built and maintained by [@CyberG7-org](https://github.com/CyberG7-org). All rights reserved. Not open for external contributions; issues and questions welcome.


## 📸 Screenshots

![Screenshot 1](assets/shot-01.png)

![Screenshot 2](assets/shot-02.png)

![Screenshot 3](assets/shot-03.png)

![Screenshot 4](assets/shot-04.png)

![Screenshot 5](assets/shot-05.png)

![Screenshot 6](assets/shot-06.png)

