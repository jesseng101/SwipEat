# SwipEat

SwipEat helps a group of friends decide where to eat. One person creates a room and shares a link. Everyone joins from their phone, fills in private preferences, swipes on the same shortlist of places and gets one agreed place to eat. No sign-up, no app install.

### 👉 Try it: [swipeat-dusky.vercel.app](https://swipeat-dusky.vercel.app)

> The backend runs on a free plan and sleeps when idle. Open the [health check](https://swipeat-be.onrender.com/api/v1/health) first and wait for `{"status":"ok"}` (this can take 45–90 seconds). A round needs at least 3 participants.

This is the umbrella repository. It contains no application code of its own: it pins the exact backend and frontend versions that make up each release, as Git submodules.

| Folder      | Repository                                             | What it is                                                                     |
| ----------- | ------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `backend/`  | [SwipEat-BE](https://github.com/jesseng101/SwipEat-BE) | REST API + Socket.IO realtime server (Express, TypeScript, PostgreSQL, Prisma) |
| `frontend/` | [SwipEat-FE](https://github.com/jesseng101/SwipEat-FE) | Mobile-first web app (Vite, React 18, TypeScript, Tailwind CSS, Zustand)       |

## Releases

Each release is a commit here that moves both submodules to the matching `main` commits.

| Epic   | Scope                                                                                                     | Status   |
| ------ | --------------------------------------------------------------------------------------------------------- | -------- |
| Epic 1 | Session and identity: rooms, invite links, nicknames, realtime lobby, reconnect grace period, room expiry | Released |
| Epic 2 | Contextual filtering: private criteria, hard constraints, Master Deck generation, No Match handling       | Released |
| Epic 3 | Voting: swipe deck, review, Super Like, secret ballot submission, live vote status                        | Released |
| Epic 4 | Results: consensus scoring, tie roulette, force finish, abandon, rematch                                  | Released |

## What you can do today

1. **Create a room** from a reference point (place search or a preset) and get a 6-character room code and invite link.
2. **Join** with a nickname. Rooms hold up to 10 people and expire after 24 hours. Disconnected people keep their place for 60 seconds.
3. **Set your criteria.** With at least 3 people the Host starts a round. Each member privately sets radius, budget, cuisines, dietary needs and allergies.
4. **Generate the Master Deck.** Everyone gets the same shortlist of up to 20 places. Radius, dietary needs and allergies are never relaxed.
5. **Swipe and vote.** Like or pass each place, optionally give one Super Like, review and submit.
6. **Get the result.** The place with the highest score wins. A tie is settled by a random draw, shown as a roulette.
7. **Rematch.** Start another round with different places.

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
npm run db:deploy           # create the tables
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

In `frontend/.env` set:

```env
VITE_USE_MOCK=false
VITE_ENABLE_EPIC3_VOTING=true
```

The first makes the app talk to the real backend, the second enables voting and results. Then:

```bash
npm run dev                 # http://localhost:5173
```

Open <http://localhost:5173>. The backend only accepts requests from the origin in its `FRONTEND_URL` (default `http://localhost:5173`), so keep both ports at their defaults or change them together.

Each submodule has its own README with all scripts, environment variables, testing and conventions.

## Environments

| Environment | Branch | Web app                                                          | Backend health check                                                                     |
| ----------- | ------ | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Production  | `main` | [swipeat-dusky.vercel.app](https://swipeat-dusky.vercel.app)     | [swipeat-be.onrender.com](https://swipeat-be.onrender.com/api/v1/health)                 |
| Staging     | `dev`  | [swipeat-staging.vercel.app](https://swipeat-staging.vercel.app) | [swipeat-be-staging.onrender.com](https://swipeat-be-staging.onrender.com/api/v1/health) |

The demo seed (`npm run db:seed`) uses invented dietary and allergen tags. It is for local development, demos and QA only and must never run against production data.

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
