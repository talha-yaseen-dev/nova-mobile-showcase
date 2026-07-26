# Nova Mobile — Feature Tour

A closer look at what the native app does. (High-level only — the implementation lives in a
private repository.)

## 🔐 Authentication

- **Sign in / register / forgot / reset** flows, matching the web account model.
- **Bearer-JWT sessions** stored in the device's secure keystore (`expo-secure-store`), not
  in plain async storage.
- The token is attached to every API call; the server re-validates the user on each request,
  so a deactivated account is locked out immediately.

## 🛍️ Storefront

- **Catalog** browsing with a pinned header — Nova wordmark, account and cart shortcuts, and a
  full-width search bar echoing the web storefront.
- **Search, filters, and sort** — a native filters sheet and sort menu over the product list.
- **Product detail** — image gallery, variant selection, price, availability, and reviews.
- **Wishlist** — save and revisit products.

## 🛒 Cart & Checkout

- **Native cart** with quantity controls and live totals.
- **Checkout** — address selection, order review, and placement.
- **Payment** — card-demo and cash-on-delivery, mirroring the web demo (no real charge).
- Pricing, tax, and shipping are always computed **server-side** — the app only displays them.

## 👤 Customer Account

- **Order history & tracking** — status timeline per order.
- **Returns** — request a return on eligible orders.
- **Addresses** — manage the address book.
- **Reviews** — leave and view product reviews.
- **Profile & settings** — profile details, appearance, and account controls.

## 🧑‍💼 Staff Admin

- **Role-gated admin screens** — visible only to staff with the right permissions.
- **Products** — browse and inspect the catalog and variants.
- **Orders & fulfillment** — review orders and move them through the fulfillment flow.
- Authorization is enforced by the **server** on every action; the app just surfaces what a
  given role is allowed to do.

## 🎨 Design System

- Nova's **OKLCH design tokens** mapped to a native hex palette (teal storefront, indigo
  admin accent).
- **Light and dark** themes driven by the system setting.
- Shared UI primitives (buttons, inputs, cards, sheets) for a consistent look, and the same
  **sparkle brand mark** as the web app.

## 🧱 Architecture & Platform

- **Expo Router** file-based navigation with typed routes.
- **TanStack Query** for server-state: caching, background refetch, and optimistic updates.
- **One codebase** targets iOS, Android, and web.
- Talks to Nova exclusively over the **`/api/v1`** REST API — a clean client/server split with
  no business logic duplicated on the device.
