<div align="center">

# 💰 Welth — AI Finance Platform

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2563EB&center=true&vCenter=true&width=600&lines=Manage+your+finances+with+intelligence;Track+income+and+expenses+in+real+time;AI+receipt+scanning+and+smart+insights" alt="Typing SVG" />

<br/>

![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)
![Clerk](https://img.shields.io/badge/Auth-Clerk-6C47FF)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=google)
![License](https://img.shields.io/badge/License-MIT-green)

<br/>

<img src="./public/banner.jpeg" alt="Welth Dashboard Preview" width="100%" />

</div>

---

## 📌 About

Welth is a full-stack, AI-powered personal finance web app. It helps you track income and expenses, manage multiple accounts, set a monthly budget, and get smart insights. Built with Next.js, Clerk, Prisma, PostgreSQL, Inngest, ArcJet, Resend, and Google Gemini.

## ✨ What is Welth?

Welth is a full-stack, AI-powered personal finance web app. It helps you track income and expenses, manage multiple accounts, set a monthly budget, and get smart insights — all in one place.

## 🚀 Features

| Feature | Description |
|---|---|
| 📊 Dashboard | Account cards, transaction overview, and budget progress |
| 💳 Multi-Account | Create Current/Savings accounts with initial balance |
| ➕ Transactions | Add, edit, and delete income/expense transactions |
| 🔁 Recurring | Auto-process daily, weekly, monthly, and yearly recurring transactions |
| 📸 Receipt Scanner | Upload a receipt and let AI extract amount, date, merchant, and category |
| 💸 Budgets | Set a monthly budget and get alerts at 80% usage |
| 📧 Reports | Monthly email report with AI-generated insights |
| 🔐 Auth | Secure sign-in and sign-up with Clerk |
| 🛡️ Security | Rate limiting and bot protection with ArcJet |

## 🧰 Tech Stack

- **Frontend:** Next.js 15, React 19, Tailwind CSS, shadcn/ui
- **Auth:** Clerk
- **Database:** PostgreSQL + Prisma
- **Background Jobs:** Inngest
- **AI:** Google Gemini
- **Email:** Resend + React Email
- **Security:** ArcJet

## 📦 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/daveontrack/AI-FINANACE-PLATFORM.git
cd AI-FINANACE-PLATFORM
```

### 2. Install dependencies

```bash
npm install --legacy-peer-deps
```

### 3. Set up environment variables

Create a `.env` file and add:

```env
DATABASE_URL=
DIRECT_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

GEMINI_API_KEY=

RESEND_API_KEY=

ARCJET_KEY=
```

### 4. Generate Prisma client

```bash
npx prisma generate
```

### 5. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## 📁 Project Structure

```
app/            # Next.js routes and pages
actions/        # Server actions
components/     # Reusable UI components
data/           # Static data (categories, landing content)
emails/         # Email templates
lib/            # Prisma, Inngest, ArcJet, utils
prisma/         # Database schema and migrations
public/         # Static assets
```

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

This project is licensed under the MIT License.

---

<div align="center">
Made with 💗 by dawit
</div>
