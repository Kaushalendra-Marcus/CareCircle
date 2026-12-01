# CareCircle Lite

**Care is easier when everyone is in the loop.**

[![Live UI](https://img.shields.io/badge/UI-Live-success?style=for-the-badge&logo=vercel)](https://care-circle-pink.vercel.app)
[![API Docs](https://img.shields.io/badge/API-Docs-blue?style=for-the-badge&logo=fastapi)](https://carecircle-api-e6ge.onrender.com/docs)
[![Video Walkthrough](https://img.shields.io/badge/Walkthrough-Loom-red?style=for-the-badge&logo=loom)](https://www.loom.com/share/e0c5cf1e81de42c8bc2739fcfb9e9ad4)
![Tests](https://img.shields.io/badge/tests-10_passed-success?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

<img src="https://skillicons.dev/icons?i=react,ts,vite,py,fastapi,postgres,docker,nginx" alt="Tech stack icons" />

## Links

* **Live app:** https://care-circle-pink.vercel.app
* **API + interactive docs:** https://carecircle-api-e6ge.onrender.com/docs
* **Video walkthrough (5 min):** https://www.loom.com/share/e0c5cf1e81de42c8bc2739fcfb9e9ad4
* **Repository:** https://github.com/Kaushalendra-Marcus/CareCircle

## The problem

Families looking after an ageing parent coordinate over WhatsApp and phone
calls: who gave the evening medicine, whether the doctor visit is booked,
what changed today. Details scatter, doses get missed or doubled, and nobody
holds one reliable picture of the day.

## The solution

CareCircle Lite gives one family one shared place. Today's tasks are grouped
as overdue, due and done. Marking done records who did it and when. An
"Ask about today" assistant answers from the day's real records over a live
stream, and every answer is logged for review.

## Features

* **Today dashboard:** overdue, due and completed groups with live counts,
  progress bar, empty states, relative times, assignee and completion credit
* **Task management:** validated add and edit form, two-tap delete, snooze a
  task by 2 hours, reopen from done
* **One-tap Taken:** member picker records who and when; stale edits and
  double completion return 409 instead of silent overwrites
* **Assistant:** real server-sent streaming, prompt chips, stop button,
  session history on its own tab plus a compact box on Today; Groq LLM when a
  key is set, grounded templates otherwise
* **Interaction logs:** question, exact context, answer, latency and model
  stored per stream, viewable in history
* **Meds tab** with adherence ring, **Activity** timeline, **Family** tab with
  per-member counts and relationship-aware member creation
* **Design:** warm Aurviz-inspired theme, Inter type, dark pill actions,
  Lucide SVG icons only, real caregiving photography, responsive from phones
  to desktops

## How to run it

One command starts the database, API and UI:

```bash
docker compose up --build
```

* UI on http://localhost:5173
* API on http://localhost:8000 (docs on `/docs`)
* Postgres on localhost:5432
* If port 5432 is taken: `DB_HOST_PORT=5433 docker compose up --build`

Fresh boot auto-migrates (Alembic) and seeds the demo family. Stop with
`docker compose down` (data persists; `down -v` wipes it).

Local development without Docker:

```bash
cd backend && pip install -r requirements.txt && SEED_DEMO=true uvicorn app.main:app --reload
cd frontend && npm install && npm run dev
```

## Environment variables

See `.env.example`. Main ones: `DATABASE_URL`, `SEED_DEMO`, `DB_HOST_PORT`,
optional `GROQ_API_KEY` plus `GROQ_MODEL` (default `openai/gpt-oss-20b`).
Without a key the template assistant is used, still streamed and logged.
Never commit `.env`; it is gitignored.

## How to run tests

```bash
cd backend && pip install -r requirements.txt && python -m pytest -q
```

10 tests, all deterministic: today grouping and summary, timezone-aware
overdue, completion credit plus double-done 409, missing-task 404, creation
validation, cancelled-task exclusion, delete flow, assistant answers from real
data with logging, and no invented completions. Migrations are verified
separately against real Postgres.

## Seed data and reset

* Auto-seed on boot: Mum (Asia/Kolkata) with Ravi, Priya and Ananya; 6 tasks
  relative to now, always a mix of overdue, due and done with who plus when.
  Strictly idempotent, one demo task per title.
* `POST /api/v1/seed` tops up demo data any time.
* `POST /api/v1/seed/reset` deletes Mum's tasks and re-seeds cleanly.

## API endpoints (`/api/v1`)

* `GET /health`, `POST /seed`, `POST /seed/reset`
* `GET /recipients`, `GET /recipients/{id}`
* `GET /family-members`, `GET /family-members/{id}`, `POST /family-members`
* `POST /tasks`, `GET /tasks`, `GET /tasks/{id}`, `PATCH /tasks/{id}`,
  `DELETE /tasks/{id}`, `POST /tasks/{id}/complete`, `POST /tasks/{id}/reopen`
* `GET /today?care_recipient_id=` returns date, recipient,
  summary (total, completed, pending, overdue), overdue, due, done
* `POST /assistant/ask` (SSE: token, done, error JSON events),
  `GET /assistant/history`

## Database schema

* `care_recipients`: id, name, date of birth, timezone, notes, timestamps
* `family_members`: id, recipient link, name, relationship, avatar url
* `care_tasks`: id, recipient link, title, description, task type, due time
  (timestamptz), status (pending, completed, cancelled), priority, assignee
  link, completed-by link, completed time, optimistic version; indexes on
  status and due time
* `assistant_interactions`: id, recipient and member links, question, context
  sent, answer, latency ms, model name, timestamp

## AI streaming and logging

`POST /assistant/ask` gathers today's tasks plus recipient and member
context, builds a text context, calls Groq when configured else a grounded
template with intent matching (pending, overdue, morning, evening, medicine,
per-person, per-member lists) plus a medical-advice refusal. The answer
streams word by word as SSE JSON events, then the full interaction is stored
with latency and model name. Disconnects are still logged as interrupted.

## Design choices and assumptions

* Overdue and due are derived, never stored. Done means completed today in
  the recipient's local date, so a late finish still shows as completed.
  Cancelled tasks never appear. Naive datetimes are treated as UTC.
* Optimistic concurrency with a version column instead of logins fits a
  no-password family pilot; the member picker records credit without signup
  friction.
* The template assistant answers only from SQL rows and says plainly when
  information is missing; the LLM path carries the same grounding rules in
  its system prompt.
* Alembic owns upgrades; `create_all` stays so plain `uvicorn` still works
  for local runs.
* Custom CSS instead of Tailwind, a small typed API client instead of TanStack
  Query, controlled forms instead of form libraries, tabs instead of a
  router. Each cuts weight with no UX loss at this scope.
* Stream latency includes pacing between words, so it measures interaction
  time, not pure model time.

## What I would do next with more time

1. Real login with per-family data scoping
2. Recurring schedules plus reminders for long-overdue tasks
3. Voice input for "Ask about today"
4. CI migrations check and a nightly overdue carry-forward job

## AI tools used

Muse Spark (OpenCode agent): repo and compose scaffolding, FastAPI and React
drafts from my direction, test and migration debugging, theme extraction from
reference CSS, deployment wiring. I reviewed, ran and can explain every file;
grouping rules, concurrency design, template wording and trade-offs are my
own decisions.

## Time spent

About 5 hours on the core build, plus theming, compliance and deployment
iterations on top.

## Credits

* Icons: Lucide (`lucide-static`, ISC license)
* Photography: Unsplash License (pills, senior portrait) and Flickr works
  used unmodified with credit: "A Caregiver Finds the Time" by fairfaxcounty
  (CC BY-ND), "Medical Care at the Aged Persons Center" by UN Women Gallery
  (CC BY-NC-ND), doctor consultation by ILO in Asia and the Pacific
  (CC BY-NC-ND)
