# Welth — AI Finance Platform: Project Overview

## What is Welth?

Welth is a full-stack, AI-powered personal finance web app. It helps a user track income and expenses, manage multiple bank accounts, set a monthly budget, and get smart insights. The app is built with Next.js, Clerk, Prisma, PostgreSQL, Inngest, ArcJet, Resend, and Google Gemini.

## What problem does it solve?

Many people do not know where their money goes each month. Manual tracking is slow and easy to forget. Welth automates tracking, groups spending by category, and warns the user when the budget is close to running out. It also sends a monthly report with AI insights, so the user can act before money runs short.

## Who are its target users?

- People who want a simple view of income, expenses, and account balances.
- Freelancers and small business owners who track many transactions.
- Users who want recurring transactions handled automatically.
- Users who prefer AI help to read receipts and get spending advice.

## What makes it different?

- AI receipt scanning: upload a receipt image and Gemini extracts amount, date, merchant, and category.
- AI monthly insights: Gemini turns monthly stats into short, actionable advice.
- Automated background jobs: recurring transactions, monthly reports, and budget alerts run on a schedule via Inngest.
- Multi-account support with a default account and automatic balance updates.
- Built-in rate limiting and bot protection via ArcJet.
- Email reports and budget alerts via Resend.

## Tech stack

- Frontend: Next.js 15 (App Router), React 19, Tailwind CSS, shadcn/ui
- Auth: Clerk
- Database: PostgreSQL via Prisma
- Background jobs: Inngest
- AI: Google Gemini
- Email: Resend + React Email
- Security: ArcJet

## Implemented features

### Accounts
- Create accounts (Current or Savings).
- Set an initial balance.
- Mark one account as default (first account becomes default automatically).
- View account balance and transaction count.
- View per-account transaction history and a spending chart.

### Transactions
- Add income or expense transactions.
- Edit and delete transactions (single or bulk).
- Auto-update account balance on create, edit, and delete.
- Recurring transactions (daily, weekly, monthly, yearly) with auto-processing.
- Categorize transactions using a default category list.
- Scan a receipt image with AI to fill transaction fields.

### Budgets
- Set one monthly budget amount.
- Track current month expenses against the budget.
- Budget progress bar on the dashboard.
- Budget alert email when spending reaches 80% of the budget.

### Dashboard
- Account cards with balances.
- Transaction overview.
- Budget progress.
- Create new account from the dashboard.

### Reports and alerts (background jobs)
- Daily job processes due recurring transactions.
- Monthly job generates a report with Gemini insights and emails it.
- Every 6 hours, check budgets and send alert emails if needed.

### Security
- Clerk authentication for all protected routes.
- ArcJet rate limiting on account creation and transaction creation.

## Future / planned features

These are mentioned in the UI or roadmap but are not implemented in the current code:

- Multi-currency support with real-time conversion (landing page claims it; database has no currency field).
- Onboarding flow after sign-up (README points to /onboarding, but no route exists).
- Advanced analytics beyond the current chart (recharts is included, but deeper analytics are limited).
- In-app AI chat or assistant.
- Export reports (CSV/PDF).
- Shared or family accounts.
- Mobile app.

## How to run

1. Copy `.env.example` values into `.env` using the variables in README.md.
2. Run `npm install --legacy-peer-deps`.
3. Run `npx prisma generate` (also runs on install).
4. Run `npm run dev`.
5. Open http://localhost:3000.

## Notes

- The app name in the UI is "Welth", while the repo/package name is "finance-platform".
- The project uses a tutorial structure; some landing-page stats and testimonials are placeholder content.
