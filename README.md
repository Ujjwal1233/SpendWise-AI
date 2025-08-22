# Full Stack AI Fianace Platform with Next JS, Supabase, Tailwind, Prisma, Inngest, ArcJet, Shadcn UI Tutorial 🔥🔥


### Make sure to create a `.env` file with following variables -

```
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

# SpendWise AI

**Tagline:** “Smarter tracking. Wiser spending.”

---

SpendWise AI is an intelligent expense tracker designed to help you take control of your finances effortlessly. Powered by advanced AI, SpendWise automatically categorizes your spending, reads bills using OCR (just snap a photo for instant entry), and highlights monthly overspending with personalized alerts. Stay on top of your finances with recurring expense management, email notifications, and witty reminders that make budgeting fun.

---

## ✨ Features

- **AI-Powered Categorization:** Automatically sorts your expenses for smarter insights.
- **OCR Bill Scanning:** Snap a photo of your bill—SpendWise reads and records it instantly.
- **Overspending Alerts:** Personalized notifications when you exceed your monthly budget.
- **Recurring Expense Management:** Track subscriptions and regular payments with ease.
- **Email Notifications:** Stay updated with timely summaries and alerts.
- **Witty Reminders:** Friendly nudges to help you stay on track—without the guilt.
- **Modern UI:** Built with Next.js, Tailwind CSS, and Shadcn UI for a seamless experience.
- **Secure & Private:** Authentication powered by Clerk, with data stored securely via Supabase and Prisma.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Ujjwal1233/SpendWise-AI.git
cd spendwise-ai
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and add the following variables:

```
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

> **Note:** Refer to the documentation of each service (Clerk, Supabase, Gemini, Resend, ArcJet) for instructions on obtaining API keys.

### 4. Run the Development Server

```bash
npm run dev
# or
yarn dev
```

Visit [http://localhost:3000](http://localhost:3000) to view the app.

---

## 🛠️ Tech Stack

- **Frontend:** Next.js, Tailwind CSS, Shadcn UI
- **Backend:** Supabase, Prisma, Inngest, ArcJet
- **Authentication:** Clerk
- **AI & OCR:** Gemini API
- **Email:** Resend API

---

## 📦 Project Structure

```
/components      # Reusable UI components
/pages           # Next.js pages
/prisma          # Prisma schema and migrations
/utils           # Utility functions
/styles          # Tailwind CSS and global styles
```

---

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request for any improvements or bug fixes.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 💡 Inspiration

SpendWise AI was built to make personal finance management effortless, insightful, and even a little fun. Smarter tracking. Wiser spending.
