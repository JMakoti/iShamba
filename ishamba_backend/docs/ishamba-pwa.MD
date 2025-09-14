# iShamba — PWA Project Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Goals & Success Metrics](#goals--success-metrics)
3. [User Personas](#user-personas)
4. [Core Features](#core-features)
5. [Functional Requirements & User Flows](#functional-requirements--user-flows)
6. [Data Model (high-level)](#data-model-high-level)
7. [API Design (examples)](#api-design-examples)
8. [Frontend (PWA) Architecture & UX](#frontend-pwa-architecture--ux)
9. [Backend Architecture & Tech Stack](#backend-architecture--tech-stack)
10. [Authentication & Authorization](#authentication--authorization)
11. [Analytics, Telemetry & Reporting](#analytics-telemetry--reporting)
12. [Offline & PWA-specific Behaviors](#offline--pwa-specific-behaviors)
13. [Notifications & Real-time features](#notifications--real-time-features)
14. [Admin & Moderation Tools](#admin--moderation-tools)
15. [Security Considerations](#security-considerations)
16. [Testing Strategy](#testing-strategy)
17. [Deployment, CI/CD & Ops](#deployment-cicd--ops)
18. [Roadmap & Milestones (suggested)](#roadmap--milestones-suggested)
19. [Deliverables](#deliverables)
20. [Appendix — Example ERD & API samples](#appendix--example-erd--api-samples)

---

## Project Overview

**iShamba** is a Progressive Web App (PWA) that connects smallholder farmers and vendors through two main verticals:

* **Farmer Inventory**: farmers manage farm assets, produce stock, input inventory, and logistics.
* **Vendor Marketplace**: vendors list goods and buy produce from farmers; buyers (local merchants, consumers) can search, order and pay.
* **Community Post System**: a social feed where users post updates, ask questions, share tips, and trade.

The system is authenticated, supports offline usage as a PWA, records analytics to inform decisions, and produces downloadable reports (CSV/PDF) for accounting, inventory, and marketplace transactions.

## Goals & Success Metrics

**Goals**

* Provide a lightweight offline-first experience usable on low-end Android devices and slow networks.
* Improve market access for farmers and local vendors.
* Provide actionable analytics: stock levels, sales, top products, busiest markets.
* Provide tools to document transactions (receipts, invoices) and export them.

**Success metrics**

* DAU/MAU for farmers and vendors
* Number of transactions per week
* Average time-to-sale for listed produce
* Rate of successful offline-to-online syncs
* Report generation frequency

## User Personas

1. **Smallholder Farmer (primary)** — manages inventory (harvest, seeds, fertilizers), lists produce for sale, checks orders, receives payments.
2. **Vendor / Aggregator** — browses marketplace, places bulk orders, manages vendor storefront, fulfills orders.
3. **Buyer (consumer/retailer)** — browses product listings, places orders.
4. **Moderator / Admin** — verifies listings, resolves disputes, generates platform-wide reports.
5. **Field Agent / Extension Officer** — creates posts, advises farmers, inspects inventories.

## Core Features

**Farmer Inventory**

* CRUD for farm assets and inventory items (name, quantity, unit, expiry/harvest date, quality grade).
* Batch import/export (CSV)
* Stock movement history (in/out transactions)
* Alerts for low stock or expiry

**Vendor Marketplace**

* Product listings (photos, quantity, unit, location, price)
* Search, filter (by crop, distance, price, seller rating)
* Cart, checkout, order management, order history
* Ratings & reviews
* Payments (integrations with mobile money APIs or manual mark-as-paid)

**Post System (Community Feed)**

* Create posts (text, images, categories: question, tip, event)
* Commenting, liking, bookmarking
* Moderation tools, post reporting

**Analytics & Reports**

* Dashboards: sales, inventory, top products, revenue per period
* Exportable CSV/PDF reports (per user, per property, or platform-wide)
* Scheduled report generation (daily/weekly/monthly)

**Authentication & Profiles**

* Email/phone + OTP (preferred for mobile-first markets)
* Social logins (optional)
* Role-based profiles (farmer, vendor, buyer, admin)

**PWA & Offline**

* Service worker with caching strategies (shell, runtime, images)
* Local storage / IndexedDB for queued actions (create listing, place order) with background sync

## Functional Requirements & User Flows

**Farmer lists produce (offline-first flow)**

1. Farmer opens "Add Listing" -> enters details -> takes photo -> taps "Publish".
2. If offline, listing is queued locally; UI shows queued status. When online, background sync pushes to server and updates listing ID.
3. Farmer receives notification when order is placed.

**Vendor browses & purchases**

1. Vendor searches for "maize" -> filters by location and grade -> adds items to cart -> checks out -> selects payment method.
2. Order is created and tracked; seller gets notified.

**Admin generates weekly marketplace report**

1. Admin chooses date range -> selects metrics -> server aggregates and produces CSV/PDF -> admin downloads or schedules email.

## Data Model (high-level)

* **User**: id, name, phone, email, role, profile\_id, created\_at
* **Profile**: user\_id, type (farmer/vendor), farm\_name, location (lat/lon), address, rating, KYC info
* **Farm**: id, profile\_id, name, size, location
* **InventoryItem**: id, farm\_id, name, quantity, unit, grade, expiry\_date, batch\_no
* **Listing/Product**: id, seller\_id (profile), inventory\_item\_id (optional), title, description, images\[], price\_per\_unit, min\_order, available\_quantity, location
* **Order**: id, buyer\_id, seller\_id, items\[{listing\_id, qty, price}], total, status, payment\_status, created\_at
* **Transaction**: id, order\_id, amount, method, provider\_ref, status, created\_at
* **Post**: id, author\_id, body, media\[], category, created\_at
* **Comment**: id, post\_id, author\_id, body, created\_at
* **AnalyticsEvent**: id, user\_id (nullable), event\_type, payload (json), timestamp
* **ReportJob**: id, owner\_id, type, params, status, result\_url

## API Design (examples)

Use RESTful endpoints (or GraphQL if you prefer). Example REST endpoints:

**Auth**

* `POST /api/auth/login/` — credentials or phone/OTP
* `POST /api/auth/register/` — create account
* `POST /api/auth/otp/verify/` — verify phone OTP

**Profile & Farm**

* `GET /api/profiles/me/`
* `PATCH /api/profiles/me/`
* `POST /api/farms/` `GET /api/farms/{id}/`

**Inventory & Listings**

* `GET /api/inventory/` — list farm inventory
* `POST /api/inventory/` — add item
* `POST /api/listings/` — create marketplace listing
* `GET /api/listings/?q=maize&lat=...&lng=...&radius=50`

**Orders & Payments**

* `POST /api/orders/` — create order
* `GET /api/orders/{id}/`
* `POST /api/payments/webhook/` — payment provider webhook

**Posts**

* `GET /api/posts/` `POST /api/posts/`
* `POST /api/posts/{id}/comments/`

**Analytics**

* `POST /api/analytics/track/` — track event
* `GET /api/analytics/dashboard/?range=30d&metrics=sales,orders`

**Reports**

* `POST /api/reports/` — create report job
* `GET /api/reports/{id}/download/`

Include pagination, filtering, and rate limiting.

## Frontend (PWA) Architecture & UX

**Tech suggestions**

* React (Vite) or Next.js (for hybrid SSR if SEO for marketplace pages matters)
* TypeScript
* Tailwind CSS for rapid UI
* Workbox for service worker and advanced caching
* IndexedDB (via idb-keyval or localForage) for offline storage and queued actions
* React Query or SWR for data fetching + cache
* Map provider: Leaflet or Mapbox (Mapbox for small quota costs, or OpenStreetMap tiles)

**Key pages/components**

* Onboarding / role selection
* Home dashboard (quick stats for farmers/vendors)
* Inventory manager
* Create listing wizard (photos, weights, grades)
* Marketplace list & product detail
* Cart & Checkout
* Community feed (posts, filters)
* Profile & KYC upload
* Admin dashboard (users, listings, disputes, reports)

**PWA specifics**

* Add `manifest.webmanifest` with icons and theme colors
* Register service worker with Workbox: precache shell, runtime caching for images and API responses
* Provide "Add to home screen" prompts and guidance for Android users

## Backend Architecture & Tech Stack

**Core stack (recommended, aligns with your Django background)**

* **Backend**: Django + Django REST Framework
* **DB**: PostgreSQL (PostGIS if heavy geospatial queries)
* **Caching**: Redis (rate-limiting, background queues)
* **Background jobs**: Celery + Redis or Django-Q for scheduled tasks (report generation, email)
* **File storage**: S3-compatible (DigitalOcean Spaces, AWS S3)
* **Payments**: Integrate M-Pesa, Tigo Pesa, Stripe or Paystack depending on target country

**Alternative (Node)**

* Node.js + Fastify or NestJS + TypeORM

## Authentication & Authorization

* Use JWTs (access + refresh) or Django sessions + secure cookie if only web.
* For mobile-first users, phone OTP via SMS gateway (Twilio, Africa's Talking, or local provider)
* Role-Based Access Control (RBAC): farmer, vendor, buyer, admin
* Enforce strong password rules, account lockout after repeated failures
* Email/Phone verification required for listings and payments

## Analytics, Telemetry & Reporting

**Event tracking**

* Track domain events: product\_view, listing\_create, order\_create, order\_complete, inventory\_low, post\_create
* Send events from frontend to `POST /api/analytics/track/` and also mirror to an analytics platform

**Analytics platforms**

* **PostHog** (self-hosted, privacy-friendly) — great for event analytics and funnels
* **Matomo** — open-source web analytics
* **Google Analytics 4** — optional, but less privacy-friendly

**Reports**

* Server-side aggregation endpoints: `GET /api/reports/sales?from=...&to=...`
* Scheduled jobs (Celery) to generate CSV/PDF and store the results with `ReportJob` for download
* Export formats: CSV for spreadsheets, PDF for printable reports (use wkhtmltopdf or WeasyPrint)

**Sample dashboard widgets**

* Total sales (period)
* Sales by product / crop
* Inventory by farm (low stock alerts)
* Orders by status

## Offline & PWA-specific Behaviors

* **Caching strategy**

  * App shell: precache (index.html, core JS/CSS)
  * Runtime caching: API responses (stale-while-revalidate), images (cache-first), map tiles (LRU)
* **Data sync**

  * Use IndexedDB to persist queued actions (create listing, place order)
  * Background Sync (when supported) to flush queue when connection returns
  * Conflict resolution policy: last-write-wins for non-critical fields; for orders/stock, check server-side validation and return clear UI messages to retry
* **Storage limits**

  * Keep payloads small; limit offline queue length and inform users if queue is full

## Notifications & Real-time features

* **Push notifications** (Web Push for PWA) — notify about new orders, low stock, accepted offers
* **Real-time** (optional) — WebSockets / Django Channels for live chat between buyer and seller or live order updates

## Admin & Moderation Tools

* Listing approval queue (optional moderation step)
* User reports & dispute resolution UI
* Bulk operations: bulk CSV upload for inventory
* Admin reports and audit logs

## Security Considerations

* HTTPS everywhere (redirect HTTP to HTTPS)
* Secure cookies, CSRF protection (if using cookies)
* Input validation & output encoding to prevent XSS
* Rate limiting for public endpoints to prevent brute-force abuse
* Use CSP headers and security HTTP headers
* Encryption at rest for sensitive files and database backups
* Audit logging for critical actions (financial transactions, KYC uploads)

## Testing Strategy

* **Unit tests** for business logic (DRF serializers, Django models)
* **Integration tests** for API endpoints (pytest + Django)
* **E2E tests** for critical flows: create listing, place order, offline sync (Cypress or Playwright)
* **Performance testing** around image uploads and heavy listing searches
* **Security scanning**: dependency checks, vulnerability scans

## Deployment, CI/CD & Ops

* Dockerize backend and frontend
* CI pipeline (GitHub Actions / GitLab CI): run tests, lint, build images
* CD: build and push images to registry, deploy to platform (DigitalOcean App Platform, AWS ECS, Railway, or Kubernetes cluster)
* Use environment configuration with secrets manager (Vault, AWS Secrets Manager, or GitHub Actions secrets)
* Monitoring: Prometheus + Grafana, or NewRelic for application monitoring
* Backups: automated DB backups to offsite storage

## Roadmap & Milestones (suggested)

**MVP (4–8 weeks)**

* Basic auth (phone OTP), user profiles
* Inventory CRUD + local storage sync
* Marketplace: create/listing/search, cart, order flow (manual payment)
* Simple post system (create, comment)
* Basic analytics events and a simple dashboard
* PWA add-to-home + offline caching for listings and posts

**Phase 2 (8–16 weeks)**

* Payment integration (M-Pesa / Paystack)
* Background sync improvements & conflict handling
* Push notifications
* Admin moderation panel
* Scheduled reports & PDF exports

**Phase 3 (optional, 16+ weeks)**

* Advanced analytics and ML suggestions (predictive restocking, price recommendations)
* Multi-language support
* Agent/extension workflows and field inspection modules

## Deliverables

* Functional PWA (production-ready) with listed features
* REST API with documentation (OpenAPI/Swagger)
* Admin dashboard
* Test suite and CI pipeline
* Deployment manifest (Docker, k8s manifests as needed)
* Documentation: developer docs (README, setup), user guides, operations runbook

## Appendix — Example ERD & API samples

### Example ERD (textual)

```
User --1:1--> Profile
Profile --1:N--> Farm
Farm --1:N--> InventoryItem
Profile (seller) --1:N--> Listing
Listing --1:N--> OrderItem
Order --1:1--> Transaction
Post --1:N--> Comment
AnalyticsEvent attached to User or anonymous
```

### Example API request (create listing)

**POST /api/listings/**

```json
{
  "title": "Maize - Grade A",
  "description": "Well-dried white maize, 50kg bags",
  "inventory_item_id": 123,
  "price_per_unit": 12000,
  "unit": "50kg_bag",
  "available_quantity": 10,
  "location": {"lat": -1.2921, "lng": 36.8219}
}
```

### Example Analytics event (frontend)

**POST /api/analytics/track/**

```json
{
  "event_type": "listing_view",
  "user_id": 345,
  "payload": {"listing_id": 987, "referrer": "homepage"},
  "timestamp": "2025-09-14T12:00:00Z"
}
```

---

> *If you want, I can also produce:*
>
> * a clickable OpenAPI spec for the API,
> * a component-by-component frontend breakdown (React code scaffold),
> * an ERD diagram (PNG or SVG) and migration-ready Django models,
> * or a one-page product brief for stakeholders.

*Document created on: 2025-09-14.*
