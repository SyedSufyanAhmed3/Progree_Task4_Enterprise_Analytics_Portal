# ApexAnalytics - Enterprise Analytical Administration Portal

A production-ready Enterprise SaaS Business Analytics Dashboard built with **React 19**, **Vite**, **React Router DOM**, **Recharts**, and **React Icons**.

![Enterprise Dashboard](/preview.png)

## Features

- **Executive Overview (`/dashboard`)**: 6 KPI cards with trend indicators, 5 interactive Recharts visualizations (Line, Bar, Donut, Area, Horizontal Bar), and dynamic timeframe filtering (7D, 30D, 3M, 6M, 1Y).
- **Analytics & Insights (`/analytics`)**: Conversion funnel drop-off tracker, Average Order Value (AOV) benchmark, regional breakdowns, and date range toolbar.
- **Customer Management (`/customers`)**: 50 realistic enterprise B2B customer records with live multi-field search, status filtering, country filtering, revenue range filtering, priority multi-column sorting (Shift+Click support), pagination, detail modal, and client-side CSV export.
- **Financial Ledger (`/transactions`)**: 60 financial transaction logs with status badges (Completed, Pending, Failed, Refunded), payment method filter, amount filter, summary metrics, and CSV export.
- **Reports Portal (`/reports`)**: Interactive reporting widgets for Revenue, Customers, Transactions, and Traffic, featuring one-click client-side CSV exports.
- **Portal Configuration (`/settings`)**: Theme mode selection (Light, Dark, System), dashboard density controls (Comfortable / Compact), widget visibility toggles, and notification settings persisted in `LocalStorage`.
- **Global Command Search (`⌘K` / `Ctrl+K`)**: Instant search across customers, transactions, and reports with live navigation.
- **Dark Mode Engine**: High-contrast theme system adapted across all tables, sidebars, Recharts graphs, and overlays.

---

## Getting Started

### Installation

```bash
npm install
```

### Running Locally

```bash
npm run dev
```

The portal will launch at `http://localhost:3000`.

### Production Build

```bash
npm run build
```

---

## Tech Stack

- **Framework**: React 19 + Vite
- **Routing**: React Router DOM (v7)
- **Data Visualization**: Recharts
- **Icons**: React Icons (`react-icons/fi`)
- **State Management**: React Context (`ThemeContext`, `SettingsContext`, `ToastContext`, `SearchContext`)
- **Styling**: Vanilla CSS tokens with CSS variables & responsive layout
