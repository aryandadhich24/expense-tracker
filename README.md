# Expense Tracker

A full-featured personal expense tracking web application built with **Next.js 16**, **TypeScript**, and **Tailwind CSS**.

## Features

- Add expenses with name, amount, category, and date
- Filter transactions by category
- Real-time summary dashboard (total spent, transaction count, categories used)
- Visual category breakdown with proportional progress bars
- Persistent storage using browser localStorage — no backend required
- Fully responsive design

## Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Storage:** localStorage (client-side persistence)

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
app/
├── layout.tsx   # Root layout with metadata
├── page.tsx     # Main expense tracker UI
└── globals.css  # Global styles
```

## Screenshots

Add expenses using the form on the left, filter by category using the dropdown, and view a live breakdown of spending by category.
