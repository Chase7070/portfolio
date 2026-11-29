# HomeTable — Community Meal Sharing

**Homemade meals. Neighbourhood warmth.**

[Back to portfolio](../../README.md)

**Featured personal project · Active development · Source repository not yet public**

Portfolio snapshot: **29 November 2026** · C# / ASP.NET Core · Next.js · PostgreSQL

HomeTable is my most developed ongoing personal project: a community meal-sharing web application connecting home cooks with neighbours looking for homemade meals. Hosts publish available portions, diners discover nearby food and request a booking, and confirmed participants arrange local pickup.

The project brings together product design, full-stack development, business-state handling, privacy, and administration. Its current scope is a **local-first, pickup-first MVP**. Payments, delivery, and production cloud deployment are outside the current implementation.

![HomeTable homepage introducing homemade meals and neighbourhood discovery](images/08-home-desktop.png)

## My role and ownership

I own and develop HomeTable as a personal project, covering requirements, frontend and backend implementation, database design, testing, and ongoing improvements. My work includes:

- Defining the Diner, Host, and Admin journeys and the rules connecting listings, bookings, reviews, and disputes.
- Building responsive interfaces and the API-backed workflows behind them.
- Implementing authorization, inventory handling, and pickup-address privacy.
- Migrating the backend from Java / Spring Boot to C# / ASP.NET Core while retaining the frontend and PostgreSQL schema.
- Maintaining local regression evidence, isolated test environments, and a documented rollback path.

This page presents the current milestone, rather than a finished or frozen product. The source repository remains private and is **not yet publicly available**; no public code or live-demo link is provided.

## Product walkthrough

All eight screenshots below and above were captured on **29 November 2026** from real Chromium pages in an isolated .NET test environment. Names, meal descriptions, reviews, and dashboard counts are test/demo data, not real users or operating results.

### 1. Discover meals from neighbourhood kitchens

Diners browse meal cards showing food, price, location, pickup timing, and remaining portions. Filters support discovery by keyword, location, date, price, listing type, and availability, with sorting and optional distance-based search.

![Desktop discovery page with filters and six demo meal listings](images/01-discover-desktop.png)

Discovery exposes approximate location information. Exact pickup addresses are protected by backend participation and booking-state rules.

### 2. Request portions and arrange pickup

The meal detail page brings together the description, price per portion, availability, and booking entry point. A diner requests portions and the Host can confirm or reject the booking. Cancellation and rejection restore inventory according to the booking rules.

![Meal detail showing the food photograph, description, and portion booking panel](images/02-meal-detail.png)

The backend checks availability and updates inventory within a transaction. A pending request does not expose the exact pickup address; eligible confirmed participants can access it. Access checks are enforced by the API rather than relying on hidden interface elements.

### 3. Manage a home kitchen as a Host

Hosts create, edit, upload images for, publish, and manage their meal listings. A separate booking workspace supports responding to requests. Host capabilities belong to the same account as Diner capabilities, with workspace switching in the interface.

![Host workspace with published meal listings and management actions](images/03-host-workspace.png)

### 4. Build trust through reviews and dispute handling

Reviews connect feedback to completed bookings. In-app notifications keep participants informed, and disputes give diners and Hosts a route to raise issues for Admin review. Internal moderation notes are excluded from participant-facing responses.

![Meal detail with a public review below the meal information](images/04-public-review.png)

The review screenshot uses a test booking whose completed state was constructed by a fixture. It demonstrates the review flow, not elapsed-time or background completion behaviour.

### 5. Support platform administration

The Admin workspace includes a dashboard and management views for users, Hosts, listings, bookings, and disputes. Administrative actions include suspending users, verifying Hosts, hiding listings, and reviewing disputes.

![Admin dashboard with demo user, Host, listing, booking, and dispute counts](images/05-admin-dashboard.png)

Dashboard totals are test-environment data. They are not evidence of adoption, revenue, or production usage.

### 6. Keep discovery and booking usable on smaller screens

The mobile layout adapts meal cards and detail content to a narrow viewport, with a fixed booking entry point on the meal page.

<table>
  <tr>
    <td align="center" valign="top"><img src="images/06-discover-mobile.png" width="280" alt="Mobile discovery layout with vertically stacked meal cards"><br><strong>Meal discovery</strong></td>
    <td align="center" valign="top"><img src="images/07-meal-mobile.png" width="280" alt="Mobile meal detail with a fixed login-to-book entry point"><br><strong>Meal detail and booking entry</strong></td>
  </tr>
</table>

These are Chromium narrow-viewport captures. Physical-device and broader browser validation remain follow-up work.

## Architecture and engineering decisions

```text
Browser — Next.js / React / TypeScript
  └── /api/* proxy → ASP.NET Core API
                      ├── Auth, Users, Hosts
                      ├── Listings, Images, Discovery
                      ├── Bookings, Reviews, Notifications
                      ├── Disputes, Admin
                      ├── PostgreSQL via Npgsql
                      └── Local image storage

Retained Java / Spring Boot backend → comparison and rollback
```

| Layer | Current implementation |
| --- | --- |
| Frontend | Next.js 16, React, TypeScript; responsive Diner, Host, and Admin interfaces |
| Backend | C#, .NET 10, ASP.NET Core; feature-oriented API modules |
| Data access | Parameterized Npgsql SQL and PostgreSQL transactions |
| Authentication | JWT, BCrypt-compatible password hashes, role and resource-ownership checks |
| Images | Local file storage with separate development and test locations |
| Validation | API regression scripts, route-contract checks, and Playwright/Chromium browser acceptance |

**Business rules stay on the server.** The API owns identity, resource permissions, booking transitions, inventory, and address visibility. Parameterized SQL handles database access; transactional booking operations coordinate state and stock changes.

**Migration preserves the application contract.** I migrated the backend in stages, retaining the existing V1–V15 PostgreSQL schema and compatible password hashes. The Next.js frontend now uses .NET by default; Java remains available for comparison and rollback. Switching backends requires signing in again.

**Tests use isolated resources.** Separate database, upload, and service configurations keep test mutations away from development data. Backup/restore and rollback checks accompany the API and browser validation.

## Recorded validation

The following results are drawn from saved local project evidence dated **29 November 2026**. They describe separate checks and should not be added together as one test count. Updating this portfolio did not rerun the application tests.

| Area | Recorded result | Scope |
| --- | --- | --- |
| API route inventory | 61 production API routes aligned | Route alignment, not proof of identical responses for every input |
| .NET regression | 72 test groups across six suites, all with successful exit codes | Auth, profiles, listings, search, bookings, and final modules |
| Browser business flow | One composite Playwright scenario passed with 23 checkpoints and no page JavaScript errors | Registration, listing publication, booking, privacy, inventory restoration, review, notification, dispute, and Admin flows |
| Default backend cutover | Five existing-account logins and 11 browser pages verified | Authentication compatibility and read-only navigation after switching the frontend to .NET |
| Recovery and rollback | Backup/restore and Java rollback checks recorded | Local recovery exercises with documented constraints |

The browser scenario used fixture-created Admin permissions and a fixture-completed booking for the review step. It did not verify automatic completion through time passing. Background booking expiration is disabled by default. These results support the local milestone; they do not establish production readiness, exhaustive compatibility, or load capacity.

## Continuing development

The feature migration and default .NET cutover are complete. Current follow-up work includes:

- Broader Java/.NET response comparisons for boundary cases.
- Query-count and performance measurements at larger data sizes.
- Physical-device and additional browser validation.
- Further product refinement and deployment preparation after local stability.

This case study will be updated as the project develops, with new milestones distinguished from planned work. The **source repository is not yet public**.

## Screenshot and evidence provenance

Screenshots were copied unchanged from the private project's `pic/` collection. The source screenshot notes describe real Chromium captures at 2× pixel density, with the Next.js development overlay hidden and no compositing or fabricated interface content. Food photographs and homepage artwork are existing demonstration assets; their photographers and public-reuse licensing have not been independently verified, and no ownership or licensing claim is made here.

The technical summary is based on the current project README, architecture and migration documentation, regression summary, browser acceptance report and summary, and default-cutover report. Those documents remain in the private project; this portfolio does not publish source code, credentials, database dumps, or raw test records.

[Back to portfolio](../../README.md)
