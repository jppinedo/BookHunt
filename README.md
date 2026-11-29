<p align="center">
  <img src=".github/assets/readme/hero.png" alt="Book Hunt — Find your next book for less. One search across campus listings and marketplace deals.">
</p>

Book Hunt is a price-comparison and campus marketplace app for textbooks. Search for a book once and see live eBay deals next to listings from students on your campus — with the real total, shipping included, before you commit.

Every screen is built with [**Lienzo**](https://lienzo.pinedo.cl), my own React + TypeScript design system. Book Hunt is where Lienzo stops being a component library and becomes a product.

[**🌐 Open the live app**](https://book-hunt-liard.vercel.app) · [**🎨 Explore Lienzo**](https://lienzo.pinedo.cl) · [**💻 Lienzo on GitHub**](https://github.com/jppinedo/lienzo)

## One search, every edition

Type a title — or paste an ISBN — and Book Hunt pulls the editions from the Google Books API. Pick the one you need and it goes hunting for deals.

<p align="center">
  <img src=".github/assets/readme/search-monitor.png" alt="Searching for a book and picking an edition, on desktop" width="820">
</p>

## Two marketplaces, one honest price

Each book's deals page puts **Campus listings** (students selling their own copies) next to **live eBay results** from the eBay Browse API. Prices show the true total: item + shipping, with import charges called out instead of hidden. Seller feedback, Top Rated badges, star ratings, and the book's facts (author, ISBN, format, language) come straight from eBay's item data.

<p align="center">
<img src=".github/assets/readme/deals-framed.png" alt="Deals page comparing campus listings and eBay offers, on a phone" width="340"><img src=".github/assets/readme/detail-framed.png" alt="Book detail with seller trust, shipping, and total, on a phone" width="340">
</p>

## Sell yours when you're done

List a book in under a minute, edit or delete it anytime, and save books you're watching to your shelf. Accounts are real: Supabase Auth with row-level security, so your listings are yours.

<p align="center">
  <img src=".github/assets/readme/listings-monitor.png" alt="My Listings, on desktop" width="820">
</p>

## Built with a design system — on purpose

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/readme/lienzo-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/readme/lienzo-logo-light.svg">
    <img alt="Lienzo" src=".github/assets/readme/lienzo-logo-light.svg" height="40">
  </picture>
</p>

Book Hunt's interface is built entirely with Lienzo components and design tokens. Building a real product on top of the system is what keeps the system honest — every rough edge in the app is a rough edge in the library, and both get fixed.

## How it works

```
┌────────────────────────────┐        ┌──────────────────────┐
│  Book Hunt (React + Vite)  │───────▶│  Google Books API     │  editions, covers,
│  Lienzo UI · Tailwind      │        └──────────────────────┘  ISBN lookup
│                            │
│                            │        ┌──────────────────────┐
│                            │───────▶│  book-hunt-server     │  OAuth token cache,
│                            │        │  (Express on Vercel)  │  eBay Browse API
│                            │        └──────────────────────┘
│                            │
│                            │        ┌──────────────────────┐
│                            └───────▶│  Supabase             │  Auth + Postgres,
└────────────────────────────┘        │  row-level security   │  listings & saves
                                      └──────────────────────┘
```

- **Front end** — React + Vite, React Router, infinite scroll for eBay results. Lienzo is vendored under `vendor/lienzo` until its first npm publish.
- **Backend** — a small Express service ([book-hunt-back](https://github.com/jppinedo/book-hunt-back)) that keeps the eBay credentials server-side, caches the OAuth token, and proxies Browse API searches.
- **Data** — Supabase Postgres with three tables (`profiles`, `listings`, `saved_books`) locked down with row-level security policies. Auth includes Cloudflare Turnstile CAPTCHA enforcement and a `delete_current_user()` database function for self-service account deletion.

## Run it locally

You need a recent Node.js (18+).

```bash
git clone https://github.com/jppinedo/BookHunt.git
cd BookHunt
npm install
npm run dev   # http://localhost:5173
```

**No keys? No problem.** With no environment variables the app boots in a demo mode with mock data and a demo sign-in, so you can explore the whole UI in a minute.

To run it connected, copy `.env.example` to `.env` and fill in:

| Variable | What it is |
|---|---|
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase publishable (anon) key — safe in the browser; RLS protects the data |
| `VITE_BACKEND_URL` | The book-hunt-server URL (eBay proxy) |
| `VITE_TURNSTILE_SITE_KEY` | Cloudflare Turnstile site key (public) |

The database schema — tables, signup trigger, RLS policies, and the account-deletion function — lives in the project repo under `supabase/schema.sql`.

## Project structure

```
src/
├── assets/          # Logo and static assets
├── components/
│   ├── custom/      # BookCard, SearchInput, BreadcrumbNav, AppRail,
│   │                # ShelveCaptcha, TurnstileWidget, Toasts, Modal…
│   └── pages/       # Search, BookList (deals), BookSinglePage, Sell,
│                    # SavedBooks, MyListings, Profile, Login, Registration
├── services/        # GoogleAPI, EbayAPI, BookFirestore (Supabase data layer)
├── state/           # AuthContext, SearchContext, AppContext
└── utils/           # search-utils (dedupe, ISBN), credential-store, turnstile
vendor/lienzo/       # The Lienzo design system, vendored
```

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/readme/bookhunt-lockup-dark.png">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/readme/bookhunt-lockup-light.png">
    <img alt="Book Hunt" src=".github/assets/readme/bookhunt-lockup-light.png" width="180">
  </picture>
</p>

Book Hunt was designed and built by **Juan Pablo Pinedo**, a software developer who's passionate about building UI.

[**Try the live app →**](https://book-hunt-liard.vercel.app)
