# droppdd

Lifestyle accountability and habit tracking: keto/OMAD personas, daily strength check-ins, guided workouts, and commitment contracts. 

Built to hold yourself accountable on what you eat, how you exercise, and daily mindfulness—with peer wagers to put actual skin in the game.

Live instance: [droppdd.alwaysgivealwaysget.com](https://droppdd.alwaysgivealwaysget.com) (currently in a closed 33-seat beta).

## What's here

- **Daily Check-In & Habits** — tracks 6 strength exercises (pushups, situps, pullups, floor press, overhead press, planks), movement, eating rules by persona, optional mindfulness streak, and a floating 7-day rest pass. Streaks are recomputed dynamically from raw history on every submission.
- **Commitment Contracts & Peer Wagers** — solo or peer challenges resolving deterministically against real tracked weight or streak records.
- **AI Meal Planner** — generates custom keto/OMAD meals via Anthropic's Claude API with hard per-user limits and a global daily spend circuit breaker.
- **Native Web Push** — lock-screen reminders on iOS PWAs and desktop browsers via standard VAPID keys, zero third-party push services.
- **Workouts & Attack Protocol** — guided exercise routines with set tracking and rest timers.
- **Self-Serve Feedback Board** — built-in bug and discovery reporting for beta testers.

## Stack

- **Framework**: Next.js 16 (App Router), React 19, TypeScript
- **Styling**: Tailwind CSS v4
- **Database & ORM**: SQLite via `@prisma/adapter-better-sqlite3`, Prisma 7
- **Auth**: NextAuth / AuthJS v5 (Google OAuth with allowlist + Turnstile-protected request queue)
- **Push**: `web-push` (Node VAPID sender) + custom Service Worker (`public/sw.js`)
- **Hosting & Infrastructure**: Self-hosted on isolated Proxmox LXC, Tailscale, Cloudflare Tunnels

## Local Development

```sh
npm install
npx prisma migrate dev
npx prisma db seed
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). `npm install` automatically regenerates the Prisma client via `postinstall`.

Run the unit test suite:

```sh
npm test
```

## Architecture & Documentation

- [`docs/SECURITY-BASELINE.md`](docs/SECURITY-BASELINE.md) — input validation with Zod, session-derived ownership rules, CI audit gates, and staging prerequisites.
- [`docs/WEB-PUSH-SPEC.md`](docs/WEB-PUSH-SPEC.md) — iOS PWA push architecture, service worker requirements, and systemd cron trigger.
- [`docs/STAGING.md`](docs/STAGING.md) — staging environment setup on an isolated Proxmox container with separate database and systemd service.
- [`docs/FUTURE-WAGERS.md`](docs/FUTURE-WAGERS.md) — roadmap and phased specs for honor-system and peer wagers.
