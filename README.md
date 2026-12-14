# SabiBoss

SabiBoss is a business-management web app designed to help small business owners keep track of day-to-day operations from one place.

It focuses on practical tools for small businesses such as shops, food vendors, tailors and other independent operators.

## What it includes

- **Business dashboard** — a snapshot of sales, expenses, customers, loans and stock levels.
- **Sales tracking** — record sales, quantities, prices and optional customer details.
- **Expense tracking** — record business spending and review expense totals.
- **Inventory** — keep product quantities and reorder levels organised.
- **Customer records** — maintain customer information.
- **Loans and wallet views** — track loan information and view wallet-related activity.
- **Voice notes** — attach a voice recording while recording a sale.
- **Language support and engagement features** — language context, business tips and gamification components.

## Tech stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- Supabase (JavaScript client, authentication and data integration)
- React Router
- TanStack Query
- Recharts
- shadcn/ui and Radix UI

## Run locally

```bash
git clone https://github.com/Ammar-git-face/sabiboss.git
cd sabiboss
npm install
npm run dev
```

The development server URL is printed by Vite in the terminal.

## Environment variables

Create a local `.env` file in the project root. The Supabase client reads:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
```

Use the values from your own Supabase project. Do not commit real credentials or private keys. Configure Supabase Row Level Security policies before using real business data.

## Useful scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build locally |

## Project status

SabiBoss is an evolving project. Review the current implementation and configure the required Supabase services before deploying it for real business use.

## Links

- [Live application](https://sabi-vercel.app)
- [Source code](https://github.com/Ammar-git-face/sabiboss)

## Security note

A root-level `.env` file is currently tracked in this repository. Remove it from version control, add it to `.gitignore`, and rotate any credentials that were stored in it. Removing a file in a new commit does not erase it from Git history.
