# CareFirst Pharmacy

A modern online pharmacy storefront built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, and **Tailwind CSS v4**.

## Features

- **Product Catalog & Category Browsing**: Browse by health categories (`/category/[slug]`), search (`/search`), and view detailed product pages (`/product/[slug]`).
- **Shopping Cart & Wishlist**: Persistent client-side cart and wishlist state (`/cart`, `/wishlist`).
- **Prescription Upload**: Dedicated prescription submission flow (`/prescription-upload`).
- **Checkout & Account Pages**: Multi-step checkout (`/checkout`, `/checkout/confirmation`), account dashboard (`/account`), login (`/login`), and signup (`/signup`).

## Tech Stack

- **Framework**: Next.js 16 (App Router), React 19, TypeScript
- **Styling & UI**: Tailwind CSS v4, Lucide Icons, Embla Carousel

## Prerequisites

- **Node.js** 20+ and **npm**

## Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/Ali-HF/carefirst-pharmacy.git
cd carefirst-pharmacy

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Next.js development server |
| `npm run build` | Create production build |
| `npm start` | Serve production build |
| `npm run lint` | Run ESLint |

## Project Structure

```text
├── app/                 # Next.js App Router pages (cart, checkout, category, product, search, etc.)
├── components/
│   ├── layout/          # Header, Footer, MegaMenu, SearchBar
│   └── ui/              # ProductCard, ProductCarousel, FilterSidebar, Breadcrumbs, etc.
├── data/                # Static catalog data (categories.ts, products.ts)
└── lib/                 # Cart context, product helpers, and utilities
```
