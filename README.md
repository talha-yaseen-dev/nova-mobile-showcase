<div align="center">

<img src="assets/nova-mobile-logo.png" alt="Nova Mobile" width="180" />

# Nova Mobile — Native iOS & Android Client

**The Nova marketplace in your pocket: a cross-platform Expo / React Native app for shoppers and staff, riding a versioned REST API.**

A companion to the [Nova web platform](https://github.com/talha-yaseen-dev/nova-showcase) —
same commerce core, same design language, delivered natively on the phone.

<br/>

![Expo](https://img.shields.io/badge/Expo_SDK_54-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Expo Router](https://img.shields.io/badge/Expo_Router-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)

<br/>

`iOS · Android · web` · `customer + staff admin` · `Bearer-JWT auth` · `light / dark` · `typed routes`

</div>

---

> **About this repository**
> This is a **showcase** of Nova Mobile — its feature set, architecture, and how it talks to
> the Nova backend. The application **source code is kept in a private repository**. For a
> walkthrough, a build, or code access for evaluation, see [Contact](#contact).

---

## What it is

Nova Mobile is a native client for the [Nova](https://github.com/talha-yaseen-dev/nova-showcase)
e-commerce platform — not a webview wrapper. It's a real Expo / React Native app that a
customer can shop from end to end (browse → cart → checkout → track orders → return), and that
staff can run the store from (products, orders, fulfillment) — all backed by the same server
and business rules as the web app, reached over a versioned REST API.

The design language is ported directly from the web: Nova's OKLCH color tokens are mapped to a
native theme (teal storefront, indigo admin accent) with full **light / dark** support, so the
brand feels identical across surfaces — down to the sparkle logo.

## Feature highlights

| Area | What it does |
|---|---|
| 🛍️ **Storefront** | Catalog browsing, search, filters & sort, product detail with variants, wishlist |
| 🛒 **Cart & Checkout** | Native cart, address selection, order review, card-demo & cash-on-delivery |
| 👤 **Account** | Order history & tracking, returns, addresses, wishlist, reviews, profile & settings |
| 🔐 **Auth** | Sign in / register / forgot / reset, secure token storage on-device |
| 🧑‍💼 **Staff admin** | Role-gated screens for products, orders and fulfillment — run the store from a phone |
| 🎨 **Design system** | Nova's tokens ported to native, light/dark themes, shared UI primitives |

See the full tour in **[docs/features.md](docs/features.md)**.

## How it connects to Nova

```mermaid
flowchart LR
    subgraph Device["📱 Nova Mobile · Expo / React Native"]
        UI["Screens<br/>Expo Router"]
        RQ["TanStack Query<br/>cache + fetching"]
        SS["expo-secure-store<br/>Bearer token"]
    end

    subgraph Backend["▲ Nova server · Next.js"]
        API["REST API<br/>/api/v1"]
        DOMAIN["Domain core<br/>authz · pricing · orders"]
        DB[("PostgreSQL<br/>Prisma")]
    end

    UI --> RQ
    SS -. "attaches JWT" .-> RQ
    RQ -->|"HTTPS · Bearer JWT"| API
    API --> DOMAIN --> DB

    style Device fill:#0a3537,color:#fff
    style API fill:#00736f,color:#fff
```

- **One backend, two clients.** The app never reimplements business logic — every price,
  permission check, and order transition happens server-side. The mobile client is a native
  front end over the same `/api/v1` surface any client could use.
- **Token auth, not cookies.** The app authenticates with a **Bearer JWT** (distinct from the
  web's cookie session) held in the device's secure store, so native sessions are first-class.
- **Fresh authorization.** Every request re-reads the user's role and status server-side —
  a deactivated or demoted account loses access immediately, no stale client state.

## Tech stack

- **Framework** — Expo **SDK 54**, React Native 0.81, React 19
- **Navigation** — Expo Router (file-based, typed routes)
- **Data** — TanStack Query (server-state caching, optimistic updates)
- **Auth** — Bearer-JWT sessions, `expo-secure-store` for token storage
- **Theming** — Nova's OKLCH tokens mapped to a native palette, light/dark via system setting
- **Language** — TypeScript throughout, React Compiler enabled
- **Targets** — iOS, Android, and web (single codebase)

## Screens

Auth · Storefront (shop) · Search & filters · Product detail · Cart · Checkout · Order history
& detail · Returns · Wishlist · Reviews · Profile & settings · Admin dashboard · Admin products
· Admin orders & fulfillment.

## Screenshots

> _Coming soon — storefront, product detail, checkout, and the admin screens (iOS & Android)._
> Drop captures into [`docs/screenshots/`](docs/screenshots) and reference them here.

<!--
![Storefront](docs/screenshots/storefront.png)
![Product](docs/screenshots/product.png)
![Checkout](docs/screenshots/checkout.png)
-->

## The rest of Nova

- **Web platform showcase** — [talha-yaseen-dev/nova-showcase](https://github.com/talha-yaseen-dev/nova-showcase)
- Storefront, checkout, admin back office, RBAC, Stripe, background workers — the full-stack
  system this app plugs into.

## Contact

Interested in a **live demo**, a **build**, or **code access** for evaluation?

- **GitHub** — [@talha-yaseen-dev](https://github.com/talha-yaseen-dev)

---

<div align="center">
<sub>Nova Mobile · native iOS/Android client · built with Expo & React Native</sub>
</div>
