# Elam | إلام

**A live Arabic learning platform for university students, built around the courses they take.** Elam serves students at King Faisal University (KFU) with Arabic explanations, free lesson previews, and paid, self-paced courses. Its [Calculus 2 course](https://elamedu.com/courses/calc-2) follows the KFU curriculum. Elam operates independently of the university.

[**Visit Elam**](https://elamedu.com/) · [Browse courses](https://elamedu.com/courses) · [Backend contributions](#backend-ownership) · [Run locally](#run-locally)

[![Elam’s Arabic homepage showing the featured courses](docs/readme/home.webp)](https://elamedu.com/)

| Published courses | Lessons | Listed lesson duration |
| :---: | :---: | :---: |
| **3** | **218** | **≈42 hours** |

Catalogue snapshot from 30 December 2026. Duration sums the rounded figures on the course cards. [Public catalogue](https://elamedu.com/courses)

## Backend ownership

**Mohamed G. S. Elmashharawi ([@devMo76](https://github.com/devMo76))** owned the initial backend delivery from the PostgreSQL schema and access policies through the APIs for payments, video, authoring, and administration. [@GnarlyJock45](https://github.com/GnarlyJock45) led the learner and dashboard UI integration and subsequent release work, including the receipt retry job in the [platform readiness PR](https://github.com/devMo76/elam-repo/pull/11).

| Engineering area | What I implemented | Merged work |
| --- | --- | --- |
| Database, identity, and catalogue | Versioned schema and synthetic fixtures, Supabase Auth session handling, role and ownership checks, public catalogue queries, and RLS tests across all four access levels. | [Schema #2](https://github.com/devMo76/elam-repo/pull/2) · [Auth and RLS #3](https://github.com/devMo76/elam-repo/pull/3) · [Catalogue #4](https://github.com/devMo76/elam-repo/pull/4) |
| Video and learning progress | Bunny Stream upload and encoding status, verified video webhooks, short-lived playback tokens, and per-learner playback progress. | [Video #6](https://github.com/devMo76/elam-repo/pull/6) · [Encoding status commit](https://github.com/devMo76/elam-repo/commit/650362c) |
| Payments and receipts | Server-priced checkout, verified Moyasar payment confirmation, transactional enrollment, and Arabic email receipts via Resend. | [Payments #8](https://github.com/devMo76/elam-repo/pull/8) |
| Instructor studio | Owner-scoped course, module, and lesson APIs with transactional curriculum ordering, publication controls, and aggregate instructor statistics. | [Authoring #9](https://github.com/devMo76/elam-repo/pull/9) |
| Administration | Course review and status controls, purchase and revenue reporting, user role management, platform settings, and audit history. | [Reporting #10](https://github.com/devMo76/elam-repo/pull/10) |
| Engineering baseline | Established the GitHub Actions quality gate and added migration, schema, and access-policy checks as the backend grew. | [CI baseline #1](https://github.com/devMo76/elam-repo/pull/1) · [Database tests #2](https://github.com/devMo76/elam-repo/pull/2) |

## See the live app

Follow the public path from the course catalogue to the Calculus 2 syllabus. Selecting a free lesson opens the sign-in page before the learner enters the player.

<img src="docs/readme/browse-preview.gif" alt="Live Elam demo opening the Arabic course catalogue, selecting Calculus 2, viewing its syllabus, and reaching sign-in from a free lesson" width="920">

| Course detail | Lesson syllabus |
| --- | --- |
| [![Public Calculus 2 page with pricing and free-preview action](docs/readme/course.webp)](https://elamedu.com/courses/calc-2) | [![Public Calculus 2 syllabus with free-preview and enrollment labels](docs/readme/syllabus.webp)](https://elamedu.com/courses/calc-2#syllabus) |

<details>
<summary>See the learner, instructor, and admin interfaces</summary>

These screenshots show the application running locally with synthetic accounts and course data. The lesson view shows the curriculum and saved progress using seed data.

| Learner dashboard | Lesson view |
| --- | --- |
| ![Learner dashboard with an enrolled course, a progress bar, and a continue button](docs/readme/learner.webp) | ![Lesson view with course progress, the curriculum, and the selected lesson](docs/readme/player.webp) |

| Instructor studio | Admin course review |
| --- | --- |
| ![Instructor course library with a published course and a create-course action](docs/readme/studio.webp) | ![Admin course review queue with status filters and review actions](docs/readme/admin.webp) |

</details>

## System architecture

![Next.js, TypeScript, Supabase, PostgreSQL, Moyasar, Bunny Stream, Resend, and Railway](docs/readme/stack.svg)

Elam runs as one Next.js App Router application. The React UI and server-rendered pages share typed contracts with route handlers. Server modules enforce access and coordinate database queries, payments, media, and email. Railway hosts the live web application.

```mermaid
flowchart LR
    UI["Arabic web UI · React"] <-->|"Pages and JSON"| API["Next.js server · Railway"]
    API <-->|"Sessions"| Auth["Supabase Auth"]
    API <-->|"Queries and transactions"| DB[("PostgreSQL · RLS")]
    UI -->|"Payment form"| Pay["Moyasar"]
    Pay -->|"Payment webhook"| API
    API -->|"Verify payment"| Pay
    API <-->|"Upload setup and encoding events"| Video["Bunny Stream"]
    UI -->|"Authorized upload and playback"| Video
    API -->|"Payment receipts"| Mail["Resend"]
```

**Access control.** Route handlers validate input with Zod and check roles, course ownership, or enrollment before sensitive operations. PostgreSQL RLS restricts which rows each caller can read or change. Guests see the published catalogue, learners see their own enrollments and progress, instructors manage their own course content, and administrators use role-gated reporting and audited mutations. Privileged payment and media operations use an isolated server-only client. [RLS policy matrix](docs/security/rls-policy-matrix.md) · [Server-only boundary](docs/security/server-only-and-secret-handling.md)

**Protected video.** The backend authorizes resumable Bunny uploads for instructors. It verifies Bunny webhooks and exposes encoding state to the course owner. At playback it checks whether the lesson is a free preview or the viewer has access to the course before issuing a short-lived signed embed URL. Learner progress is stored per lesson. [Video services](lib/video) · [Access tests](supabase/tests/database/video_access_test.sql)

**Course operations.** Instructors manage their curriculum and submit courses for review or publish when permitted. Administrators review courses, manage roles and settings, and inspect enrollment, purchase, and audit reports. Learners can resume a course from saved progress. [Authoring services](lib/authoring) · [Admin services](lib/admin) · [Progress services](lib/progress)

### Database relationships

The course hierarchy, commerce records, and learner activity are stored separately. A free enrollment can exist without an order. Paid enrollments can reference the purchase that granted access. Lesson progress is unique per learner and lesson.

```mermaid
erDiagram
    AUTH_USERS ||--o| PROFILES : has
    PROFILES ||--o{ COURSES : teaches
    COURSES ||--o{ MODULES : contains
    MODULES ||--o{ LESSONS : contains
    PROFILES ||--o{ ORDERS : places
    COURSES ||--o{ ORDERS : sold_through
    PROFILES ||--o{ ENROLLMENTS : holds
    COURSES ||--o{ ENROLLMENTS : grants_access_to
    ORDERS o|--o| ENROLLMENTS : funds
    ORDERS ||--o{ PAYMENT_EVENTS : records
    ORDERS ||--o| PAYMENT_RECEIPTS : queues
    PROFILES ||--o{ LESSON_PROGRESS : saves
    LESSONS ||--o{ LESSON_PROGRESS : tracks
```

[Schema migrations](supabase/migrations) · [Generated database types](lib/supabase/database.types.ts)

### From checkout to course access

Checkout creates a pending order using the price stored on the server. The callback or webhook triggers a server-side lookup of the payment with Moyasar. The database validates the order reference, amount, and currency, and processes repeated events idempotently. A verified paid transaction grants enrollment and queues one receipt per order. Email delivery can retry independently of course access.

```mermaid
sequenceDiagram
    participant L as Learner
    participant A as Next.js API
    participant M as Moyasar
    participant D as PostgreSQL
    participant E as Resend
    L->>A: Start checkout
    A->>D: Create pending order at stored price
    A-->>L: Return checkout parameters
    L->>M: Pay via Moyasar form
    M-->>A: Payment webhook
    L-->>A: Browser returns to callback
    Note over A,M: Either confirmation path can initiate verification
    A->>M: Fetch authoritative payment details
    M-->>A: Return payment status and metadata
    A->>D: Reconcile payment and apply valid state transition
    Note over D: Paid transaction grants enrollment and queues receipt
    A-->>L: Show confirmed access on callback
    A->>D: Claim queued receipt after response or on retry
    A->>E: Send Arabic receipt with stable idempotency key
```

[Payment services](lib/payments) · [Transaction tests](supabase/tests/database/payment_transactions_test.sql) · [Receipt delivery runbook](docs/operations/payment-receipts.md)

## Verification and deployment

| Layer | Automated checks |
| --- | --- |
| API and domain logic | Vitest covers payment confirmation and receipt retries, video status and access, progress, course authoring, and admin reporting. Shared API contracts have coverage thresholds. |
| Database and authorization | pgTAP against a fresh local Supabase database checks schema constraints, publication rules, payment transactions, and access boundaries for anonymous, learner, instructor, and admin roles. |
| GitHub Actions | Pull requests and pushes to `main` run TypeScript, ESLint, backend tests, a production build, dependency audit, and a client-bundle scan for seeded server-secret values. A separate database job runs migrations, pgTAP, schema lint, and generated-type drift checks. |

The release workflow uses separate Railway and Supabase environments for staging and production. Versioned migrations are verified locally and promoted through staging with sandbox provider credentials before a production release. [CI workflow](.github/workflows/ci.yml) · [Railway staging runbook](https://github.com/devMo76/elam-repo/blob/production/docs/operations/staging-environment.md)

## Run locally

Use **Node.js 22.17.1**, npm, and Docker. Run these commands in PowerShell from a fresh checkout.

```powershell
git clone https://github.com/devMo76/elam-repo.git
cd elam-repo
npm ci
Copy-Item .env.example .env.local
npm run supabase:start
npm run supabase:status
```

In `.env.local`, set `NEXT_PUBLIC_SITE_URL` to `http://localhost:3001` and fill in the Supabase URL, public anon key, and server-side service role key from the local stack. For local browsing without checkout, set `NEXT_PUBLIC_MOYASAR_PUBLISHABLE_KEY=pk_test_localplaceholder`. Replace it with an approved Moyasar test key before testing checkout. Use approved test credentials for Bunny Stream and Resend when testing those integrations. See [the environment template](.env.example) for variable names.

```powershell
npm run dev
```

Open [localhost:3001](http://localhost:3001). A fresh local stack applies the migrations and loads [synthetic seed data](supabase/seed.sql). Register locally to exercise learner flows. Supabase captures confirmation emails in [local Mailpit](http://localhost:54324). To verify a change, run `npm run typecheck`, `npm run lint`, and `npm run test:backend:coverage`. With local Supabase running, use `npm run test:db` and `npm run lint:db`. Stop the local stack with `npm run supabase:stop`.

[Project structure](docs/architecture/project-structure-and-team-workflow.md) · [Backend roadmap](docs/roadmap/backend-roadmap.md)
