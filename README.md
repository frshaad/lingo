# Lingo

A gamified vocabulary-learning web app with interactive lessons, quizzes, progress tracking, and a course-based learning flow.

**[Live Demo](https://lingo-kohl-gamma.vercel.app/)** · **[Source Code](https://github.com/frshaad/lingo)**

## Screenshots

| Landing page | Courses |
| --- | --- |
| ![Landing page](./public/screenshots/lingo-shot-1.webp) | ![Courses](./public/screenshots/lingo-shot-2.webp) |
| Learning dashboard | Quests |
| ![Learn](./public/screenshots/lingo-shot-3.webp) | ![Quests](./public/screenshots/lingo-shot-8.webp) |
| Lesson — incorrect answer | Lesson — correct answer |
| ![Incorrect answer](./public/screenshots/lingo-shot-5.webp) | ![Correct answer](./public/screenshots/lingo-shot-6.webp) |
| Lesson completion | Shop |
| ![Lesson completion](./public/screenshots/lingo-shot-7.webp) | ![Shop](./public/screenshots/lingo-shot-9.webp) |

## Features

- Course-based learning organized into units and lessons
- Interactive vocabulary challenges and answer feedback
- Lesson completion and learning progress tracking
- Hearts-based learning system
- Quests and leaderboard
- Shop with heart refills and subscription UI
- Authentication and user account management
- Responsive layouts for desktop and mobile
- Audio and visual feedback during lessons

## Tech Stack

| Area | Technologies |
| --- | --- |
| Framework | Next.js 15 (App Router, Server Actions) |
| UI | React 19, TypeScript |
| Styling | Tailwind CSS, shadcn/ui, Radix UI |
| Authentication | Clerk |
| Database | Neon (PostgreSQL) |
| ORM | Drizzle ORM |
| Validation | Zod |
| State management | Zustand |
| Icons | Lucide |
| Package manager | pnpm |
| Deployment | Vercel |

## Project Structure

```text
src/
├── app/
│   ├── (app)/          # Courses, learning, quests, leaderboard, shop
│   ├── (landing)/      # Landing page
│   └── lesson/         # Interactive lesson experience
├── components/          # Shared UI components
├── db/
│   ├── queries/        # Database queries
│   ├── schema/         # Drizzle schema
│   └── seed.ts        # Seed data
├── hooks/
├── lib/
├── services/
└── types/
```

## Getting Started

### Prerequisites

- Node.js 20.11+
- pnpm
- A Neon PostgreSQL database
- A Clerk application

### 1. Clone and install

```bash
git clone https://github.com/frshaad/lingo.git
cd lingo
pnpm install
```

### 2. Configure environment variables

Copy the example file and fill in the Clerk keys and database connection string:

```bash
cp .env.example .env
```

Required variables:

```env
NEXT_PUBLIC_APP_URL=http://localhost:3000

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/learn
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/learn
NEXT_PUBLIC_CLERK_AFTER_SIGN_OUT_URL=/

DATABASE_URL=
```

### 3. Set up the database

Push the Drizzle schema and seed the database:

```bash
pnpm db:push
pnpm db:seed
```

### 4. Start the development server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm build` | Build for production |
| `pnpm start` | Start the production server |
| `pnpm lint` | Run linting |
| `pnpm format` | Format source files |
| `pnpm db:generate` | Generate Drizzle migrations |
| `pnpm db:push` | Push the schema to the database |
| `pnpm db:seed` | Seed courses and learning content |
| `pnpm db:studio` | Open Drizzle Studio |

## License

This project is licensed under the [MIT License](./LICENSE).
