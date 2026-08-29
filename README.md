# AI Job Hunt Copilot

Track every application, recruiter email, OA deadline, interview, follow-up, and resume version in one dashboard.

## Features

- **Application Tracker** – Kanban + table view of all applications with status pipeline
- **Email Summaries** – Gmail integration that auto-categorizes and summarizes recruiter emails
- **Deadline Reminders** – OA / interview / follow-up alerts
- **Resume Versioning** – Multiple resume versions with AI job-match scoring
- **Job Board** – Curated + searchable job listings with match scores
- **AI Insights** – OpenAI-powered match scoring, email summaries, and follow-up suggestions

## Tech Stack

- **Frontend**: Next.js 15 (App Router), TypeScript, Tailwind CSS, Radix UI
- **Backend**: Next.js API Routes / Server Actions
- **Database**: PostgreSQL + Prisma
- **AI**: OpenAI API (GPT-4o)
- **Email**: Gmail API (Google OAuth)

## Getting Started

### 1. Clone & Install

```bash
git clone <your-repo-url>
cd ai-job-hunt-copilot
npm install
```

### 2. Environment Variables

Copy `.env.example` → `.env` and fill in:

```env
DATABASE_URL="postgresql://..."
OPENAI_API_KEY="sk-..."
GOOGLE_CLIENT_ID="..."
GOOGLE_CLIENT_SECRET="..."
GOOGLE_REDIRECT_URI="http://localhost:3000/api/auth/callback/google"
NEXTAUTH_SECRET="..."
NEXTAUTH_URL="http://localhost:3000"
```

### 3. Database

```bash
npx prisma generate
npx prisma db push
# optional seed
npm run db:seed
```

### 4. Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Project Structure

```
app/
  (dashboard)/          # Protected dashboard pages
    applications/
    emails/
    jobs/
    resume/
    settings/
  api/
    applications/
    emails/
    jobs/
    resume/
    ai/                 # OpenAI helpers
  components/
  lib/
    prisma.ts
    openai.ts
    gmail.ts
prisma/
  schema.prisma
```

## Key API Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/api/applications` | GET/POST | List / create applications |
| `/api/applications/[id]` | PATCH/DELETE | Update / delete |
| `/api/emails/sync` | POST | Sync Gmail + AI summarize |
| `/api/ai/match-score` | POST | Score resume vs job description |
| `/api/ai/summarize-email` | POST | Summarize recruiter email |

## License

MIT
