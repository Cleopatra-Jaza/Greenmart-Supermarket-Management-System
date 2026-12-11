<div align="center">

![Greenmart â€” Supermarket Management System](./public/banner.svg)

# Greenmart â€” Supermarket Management System

**A premium, 3D-styled dark emerald &amp; cyan retail operations showcase for supermarket POS, inventory, and analytics.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20App-10B981?style=for-the-badge&logo=vercel&logoColor=white)](https://greenmart-supermarket-management-sy.vercel.app)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Ready-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://greenmart-supermarket-management-sy.vercel.app)

<br />

## ðŸŒ Live Production Demo

<a href="https://greenmart-supermarket-management-sy.vercel.app">
  <img src="https://img.shields.io/badge/%F0%9F%9A%80%20OPEN%20LIVE%20APPLICATION-10B981?style=for-the-badge&logoColor=white&labelColor=064e3b" alt="Open Live Application" height="44" />
</a>

> **ðŸ”— Live Demo URL:** [**https://greenmart-supermarket-management-sy.vercel.app**](https://greenmart-supermarket-management-sy.vercel.app)  
> *Click the button above or the link to explore the full Greenmart experience.*

<br />

[3D Capabilities](#-3d-interactive-capabilities) Â· [Architecture](#-live-architecture--data-flow) Â· [Quick Start](#-quick-start) Â· [Project Structure](#-project-structure--database-schema) Â· [Author](#-author)

</div>
---


---

<div align="center">

### 🌐 Live Production Demo

<a href="https://greenmart-supermarket-management-sy.vercel.app" target="_blank">
  <img src="https://img.shields.io/badge/🚀_LAUNCH_LIVE_DEMO-OPEN_GREENMART_APP-10b981?style=for-the-badge&logo=vercel&logoColor=white" alt="Launch Live Demo" />
</a>

> 🔗 **Direct Live Link:** [**https://greenmart-supermarket-management-sy.vercel.app**](https://greenmart-supermarket-management-sy.vercel.app)

</div>

---
<div align="center">

### 🌐 Live Production Demo

<a href="https://greenmart-supermarket-management-sy.vercel.app" target="_blank">
  <img src="https://img.shields.io/badge/LAUNCH_LIVE_DEMO-OPEN_GREENMART_APP-10b981?style=for-the-badge&logo=vercel&logoColor=white" alt="Launch Live Demo" />
</a>

> **Direct Live Link:** [**https://greenmart-supermarket-management-sy.vercel.app**](https://greenmart-supermarket-management-sy.vercel.app)

</div>

---
## Overview

**Greenmart** is a supermarket management system built with **React 19, TypeScript, Vite, CSS, and a Supabase-ready data architecture**. It unifies day-to-day retail operations into one modern workspace â€” from POS checkout and product catalog management to inventory control, orders, customers, suppliers, and real-time business reporting.

The application ships with a **local demo dataset** for instant exploration, while the repository also includes **Supabase SQL migrations, typed database definitions, and public environment configuration hooks** for backend integration.

## ðŸ§Š 3D Interactive Capabilities

<div align="center">

![Greenmart 3D capabilities â€” POS terminal, inventory cube, and revenue analytics towers](./public/features-3d.svg)

</div>

| 3D Capability | What it delivers |
|---|---|
| **Smart POS Terminal** | Fast sales flow with product lookup, cart handling, checkout totals, and receipt-oriented transaction UX. |
| **3D Inventory Control** | Stock visibility with in-stock/low/out status, reorder awareness, and movement-driven inventory tracking. |
| **Revenue Analytics Towers** | Revenue trends, category mix, hourly sales, and payment insights for confident retail decisions. |
| **Unified Operations Hub** | Products, categories, orders, customers, suppliers, reports, and settings in one consistent interface. |

## âš¡ Live Architecture & Data Flow

<div align="center">

![Greenmart live architecture â€” React and Vite to Supabase Cloud to Vercel Edge](./public/architecture-3d.svg)

</div>

- **React 19 + Vite** powers the typed, component-driven front end with lazy-loaded routes.
- **Supabase Cloud (PostgreSQL + RLS)** provides the planned secure data layer with migrations, functions, and policy definitions.
- **Vercel Edge** delivers the production build globally for fast access to the live demo.

## ðŸ§° Tech Stack

<table>
  <tr>
    <td align="center"><strong>Frontend</strong></td>
    <td>React 19, TypeScript, React Router 7</td>
  </tr>
  <tr>
    <td align="center"><strong>Build Tool</strong></td>
    <td>Vite 8</td>
  </tr>
  <tr>
    <td align="center"><strong>Styling</strong></td>
    <td>Custom CSS (layout/components/pages), responsive UI</td>
  </tr>
  <tr>
    <td align="center"><strong>Charts &amp; Icons</strong></td>
    <td>Recharts, Lucide React</td>
  </tr>
  <tr>
    <td align="center"><strong>Data Layer</strong></td>
    <td>Local demo dataset + Supabase SQL migrations / typed schema definitions</td>
  </tr>
  <tr>
    <td align="center"><strong>Quality</strong></td>
    <td>TypeScript build checks, Oxlint</td>
  </tr>
  <tr>
    <td align="center"><strong>Deployment</strong></td>
    <td>Vercel</td>
  </tr>
</table>

## ðŸš€ Quick Start

### Prerequisites

- **Node.js** 18+ (recommended: latest LTS)
- **npm** 9+

### 1. Clone the repository

```bash
git clone https://github.com/Cleopatra-Jaza/greenmart-supermarket-management-system.git
cd greenmart-supermarket-management-system
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file from the example:

```bash
# Windows PowerShell
Copy-Item .env.example .env

# macOS / Linux
cp .env.example .env
```

Update `.env` with your public Supabase values (optional for the demo):

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-public-anon-key
```

> **Note:** Greenmart currently runs with the bundled local demo dataset by default. The environment values are read by the app's backend configuration helper for future/backend-ready integration. Do not place service-role or private secrets in frontend environment variables.

### 4. Run the development server

```bash
npm run dev
```

Open the local URL shown by Vite (typically `http://localhost:5173`).

### 5. Build for production

```bash
npm run build
npm run preview
```

## ðŸ“œ Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Vite development server with HMR. |
| `npm run build` | Runs TypeScript project build checks and creates a production bundle. |
| `npm run preview` | Serves the production build locally. |
| `npm run lint` | Runs Oxlint across the project. |

## ðŸ—‚ï¸ Project Structure & Database Schema

<details>
<summary><strong>Open the architecture map</strong></summary>

<br />

### Application structure

```text
greenmart/
â”œâ”€â”€ public/                     # Static assets (3D banner, feature, architecture, footer SVGs)
â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ components/
â”‚   â”‚   â”œâ”€â”€ charts/             # Revenue, sales, category, hourly, sparkline charts
â”‚   â”‚   â”œâ”€â”€ layout/             # Sidebar and header shell
â”‚   â”‚   â”œâ”€â”€ ui/                 # Reusable UI primitives (Button, Card, Modal, Table, etc.)
â”‚   â”‚   â”œâ”€â”€ categories/         # Category form dialog
â”‚   â”‚   â”œâ”€â”€ customers/          # Customer form/details dialogs
â”‚   â”‚   â”œâ”€â”€ inventory/          # Stock adjustment dialog
â”‚   â”‚   â”œâ”€â”€ orders/             # Order details dialog
â”‚   â”‚   â”œâ”€â”€ products/           # Product form dialog
â”‚   â”‚   â””â”€â”€ suppliers/          # Supplier form dialog
â”‚   â”œâ”€â”€ data/                   # Local demo dataset (products, orders, analytics, etc.)
â”‚   â”œâ”€â”€ features/pos/           # POS-oriented hooks/auth API helpers
â”‚   â”œâ”€â”€ hooks/                  # Shared hooks (theme, media query)
â”‚   â”œâ”€â”€ layouts/                # Auth layout and main app layout
â”‚   â”œâ”€â”€ lib/                    # Utilities, constants, validators, Supabase config
â”‚   â”‚   â””â”€â”€ supabase/           # SQL migrations, seed, edge function placeholder
â”‚   â”œâ”€â”€ pages/                  # Route-level screens
â”‚   â”œâ”€â”€ services/               # Checkout/dashboard/returns service modules
â”‚   â”œâ”€â”€ store/                  # Global store provider/context
â”‚   â”œâ”€â”€ styles/                 # Component/layout/page CSS
â”‚   â”œâ”€â”€ types/                  # App and database TypeScript types
â”‚   â”œâ”€â”€ App.tsx                 # Route configuration (lazy-loaded pages)
â”‚   â””â”€â”€ main.tsx                # App entry point
â”œâ”€â”€ tests/                      # Integration test(s)
â”œâ”€â”€ .env.example                # Public environment variable template
â”œâ”€â”€ package.json                # Scripts and dependencies
â””â”€â”€ vite.config.ts              # Vite configuration
```

### Route map

| Route | Screen | Purpose |
|---|---|---|
| `/login` | Login | Authentication entry screen. |
| `/` | Dashboard | Business overview and KPIs. |
| `/products` | Products | Product catalog management. |
| `/inventory` | Inventory | Stock levels and adjustments. |
| `/categories` | Categories | Category management. |
| `/sales` | Sales | POS/sales flow. |
| `/orders` | Orders | Order tracking and details. |
| `/customers` | Customers | Customer records and profiles. |
| `/suppliers` | Suppliers | Supplier management. |
| `/reports` | Reports | Analytics and performance reporting. |
| `/settings` | Settings | Store and UI configuration. |

### Supabase-ready schema (migrations)

The `src/lib/supabase/migrations` and related SQL files define the planned backend model for Greenmart:

| SQL file | Responsibility |
|---|---|
| `migrations/0002_enums.sql` | Core enums/status types. |
| `migrations/0003_profiles_stores.sql` | Profiles/stores foundation. |
| `migrations/0004_catalog.sql` | Product catalog structures. |
| `migrations/0005_inventory.sql` | Inventory and stock movement model. |
| `0006_suppliers_purchasing.sql` | Suppliers and purchasing entities. |
| `migrations/0007_sales.sql` | Sales/order-related structures. |
| `migrations/0008_returns.sql` | Returns data model. |
| `migrations/0009_expenses_notifications_audit.sql` | Expenses, notifications, and audit support. |
| `migrations/0010_functions_checkout.sql` | Checkout-related DB functions. |
| `migrations/0011_functions_purchasing_returns.sql` | Purchasing/returns DB functions. |
| `0012_functions_reports.sql` | Reporting functions. |
| `0013_grants_rls.sql` | Grants and row-level security policies. |
| `0014_storage.sql` | Storage configuration. |
| `seed.sql` | Seed data for backend setup. |

### Data model snapshot (UI/domain types)

Core entities used by the app include:

- **Product** â€” SKU, category, price/cost, stock, reorder level, supplier, sales.
- **Category** â€” name, color, product count, revenue/growth.
- **Order** â€” customer, line items, totals/tax/discount, status, payment method, channel.
- **Customer** â€” contact details, tier, total spent, order count, status.
- **Supplier** â€” contact/company details, rating, product count, delivery status.
- **Stock Movement** â€” in/out/adjustment events with reason, reference, and date.
- **Transaction / Analytics** â€” revenue series, category share, top products, payment split.

</details>

## ðŸ” Environment Variables

| Variable | Required | Description |
|---|---:|---|
| `VITE_SUPABASE_URL` | Optional (for backend integration) | Your Supabase project URL. |
| `VITE_SUPABASE_ANON_KEY` | Optional (for backend integration) | Your Supabase public anon key. |

The template is provided in [`.env.example`](./.env.example).

## âœ… Quality Checks

```bash
npm run lint
npm run build
```

## ðŸ“Œ Deployment

The project is Vercel-friendly and can be deployed as a static Vite app.

1. Push the repository to GitHub.
2. Import the project in [Vercel](https://vercel.com/).
3. Use the default Vite settings:
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Vercel environment settings only if you are connecting a backend.

**Live Demo:** https://greenmart-supermarket-management-sy.vercel.app

## ðŸ‘©â€ðŸ’» Author

**M.M. Fathima Jaza**  
GitHub: [@Cleopatra-Jaza](https://github.com/Cleopatra-Jaza)

<div align="center">

![Footer â€” Designed and engineered by M.M. Fathima Jaza](./public/footer-3d.svg)

<sub>Built with care for modern retail operations â€” Greenmart.</sub>

</div>


