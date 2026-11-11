# SwipEat

SwipEat helps a group of friends decide where to eat. One person creates a room and shares a link. Everyone joins from their phone, fills in private preferences (distance, budget, cuisine, dietary needs, allergies), and the app builds one shared, ranked list of places that respects every hard constraint.

This is the umbrella repository. It contains no application code of its own: it pins the exact backend and frontend versions that make up each release, as Git submodules.

| Folder      | Repository                                                  | What it is                                                                       |
| ----------- | ----------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `backend/`  | [SwipEat-BE](https://github.com/jesseng101/SwipEat-BE)      | REST API + Socket.IO realtime server (Express, TypeScript, PostgreSQL, Prisma)   |
| `frontend/` | [SwipEat-FE](https://github.com/jesseng101/SwipEat-FE)      | Mobile-first web app (Vite, React 18, TypeScript, Tailwind CSS, Zustand)         |

## Releases

Each release is a commit here that moves both submodules to the matching `main` commits.

| Epic   | Scope                                                                                                                                         | Status   |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| Epic 1 | Session and identity: create a room, share an invite link, join with a nickname, realtime lobby with reconnect grace period, leave, room expiry | Released |
| Epic 2 | Contextual filtering and hard constraints: Host starts a round, each member submits private criteria, group status, Master Deck generation (top 20 eligible places), No Match handling | Released |
| Epic 3 | Voting on the deck (swipe, ballot, vote status)                                                                                               | In development on `dev` |

## What you can do today

1. **Create a room** from a reference point (place search or a preset) and get a 6-character room code and invite link.
2. **Join** with a nickname. Rooms hold up to 10 people and expire after 24 hours. Disconnected people keep their place for 60 seconds.
3. **Collect context**: with at least 3 people the Host starts a round. Each member sets radius, budget, cuisines, dietary needs and allergies. Dietary needs and allergies are strict exclusions.
4. **Generate the Master Deck**: when everyone has submitted (or the Host proceeds with the people who have), the server ranks eligible places and every included member sees the same deck in the same order. If nothing matches, constraints are never relaxed; members review their criteria and try again.

## Getting the code

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/jesseng101/SwipEat.git
cd SwipEat
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

The submodules are checked out as a detached HEAD at the commit pinned by this repository. That is expected. To work on code, do it in the `SwipEat-BE` / `SwipEat-FE` repositories on a feature branch cut from `dev`, not in these folders.

## Running the whole app locally

You need Node.js 24 LTS, npm, and Docker (for PostgreSQL).

**1. Backend** (terminal 1):

```bash
cd backend
npm ci
cp .env.example .env        # PowerShell: Copy-Item .env.example .env
npm run db:up               # Postgres on :5432 + Adminer on :8080
npm run db:migrate          # create the tables
npm run db:seed             # load the demo place catalog (needed for deck generation)
npm run dev                 # API on http://localhost:4000
```

Check it: `curl http://localhost:4000/api/v1/health` returns `{"status":"ok"}`.

**2. Frontend** (terminal 2):

```bash
cd frontend
npm ci
cp .env.example .env
```

In `frontend/.env` set `VITE_USE_MOCK=false` so the app talks to the real backend (the default `true` answers from in-browser mock data and needs no backend). Then:

```bash
npm run dev                 # http://localhost:5173
```

Open <http://localhost:5173>. The backend only accepts requests from the origin in its `FRONTEND_URL` (default `http://localhost:5173`), so keep both ports at their defaults or change them together.

Each submodule has its own README with all scripts, environment variables, testing and conventions.

## Environments

| Environment | Branch | Frontend (Vercel)         | Backend (Render)                          | Demo place seed |
| ----------- | ------ | ------------------------- | ----------------------------------------- | --------------- |
| Production  | `main` | project `swipeat`         | `https://swipeat-be.onrender.com`         | never           |
| Staging     | `dev`  | project `swipeat-staging` | `https://swipeat-be-staging.onrender.com` | yes             |

The demo seed uses invented dietary and allergen tags. It is for development, demo and QA only and must never run against production data. The Render free tier sleeps when idle, so the first request after a pause can take about a minute.

## Updating the pinned versions

After a release is merged into `main` in both submodule repositories:

```bash
git submodule update --remote backend frontend   # move both to the latest main
git diff --submodule=log                          # review what changes
git add backend frontend
git commit -m "chore: bump backend and frontend to Epic <N> release"
git push origin main
```

## Branching

- `dev`: integration branch in each submodule repository. Feature branches (`feature/epic<N>-<name>`) are merged into it by PR with green CI and one approval.
- `main`: released code only. At the end of an epic, `dev` is released into `main` through a `release/epic<N>` PR.
- This repository only ever points at commits on `main` of the two submodules.
- Commit messages follow Conventional Commits with the Azure Boards id, for example `feat(room): create room API AB#123`.
