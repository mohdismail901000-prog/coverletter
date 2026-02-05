# CoverLetterGen

This is a Next.js SaaS application for generating cover letters using AI.

## Prerequisites

- **Node.js 18+** is required. [Download here](https://nodejs.org/)
- **Clerk Account** for authentication.
- **Neon Database** for PostgreSQL.
- **GitHub Account** for GitHub Models (AI).

## Setup

1.  **Install Dependencies**
    Since Node.js was missing during setup, you must run this first:
    ```bash
    npm install
    # or
    npm i
    ```

2.  **Environment Variables**
    Open `.env.local` and fill in your keys:
    ```env
    NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=...
    CLERK_SECRET_KEY=...
    DATABASE_URL=...
    GITHUB_TOKEN=...
    ```

3.  **Database Migration**
    Push the schema to your Neon database:
    ```bash
    npm run db:push
    ```

4.  **Run Development Server**
    ```bash
    npm run dev
    ```

    Open [http://localhost:3000](http://localhost:3000) to see the app.

## Features

- **Authentication**: Powered by Clerk.
- **AI Generation**: Uses GPT-4o via GitHub Models.
- **Database**: Stores history in Neon (PostgreSQL).
- **UI**: Built with Tailwind CSS and Glassmorphism design.
