# Chatify — Full‑Stack Real‑Time Chat App

![Chatify screenshot](client/public/screenshot-for-readme.png)

One-line pitch: Chatify is a production-ready full‑stack chat application with JWT auth, real‑time messaging (Socket.IO), email onboarding, image uploads, and a modern React + Tailwind UI — built to showcase full lifecycle engineering: architecture, deployment, and production concerns.

This README is written as a recruiter-friendly overview and includes everything a reviewer or hiring manager needs to run, test, and deploy the project.

## Table of contents

- Demo
- Why this project (high level)
- Key features
- My role & notable technical decisions
- Tech stack
- Quick local setup (PowerShell)
- Environment variables
- Running in production locally (simulate deploy)
- Vercel (frontend) + Render/Railway (backend) deployment guide (recommended)
- If you want a single-host / monorepo deploy
- Testing & smoke checks
- File map / notable files
- Next steps / improvements
- Contact

## Demo

Live demo: (add your deployed URL here)

## Why this project

Recruiter-facing summary: Chatify demonstrates end-to-end product development — frontend UX, backend API design, real-time infrastructure, file uploads, email integration, secure authentication, and deployment automation. It showcases the ability to ship production-ready features, reason about security (cookies, CORS), and make pragmatic hosting choices for WebSockets.

## Key features

- JWT-based authentication (HTTP-only cookies)
- Real-time messaging with Socket.IO and online presence
- Welcome emails (Resend / Nodemailer depending on env)
- Image uploads via Cloudinary
- Responsive React UI with Tailwind CSS + DaisyUI
- Client state with Zustand
- REST API for messages & auth; MongoDB for persistence
- Health check endpoint and production static serving of client

## My role & notable decisions

- End-to-end ownership: architected API, realtime layer and React client.
- Chose cookie-based JWTs for simpler client logic and secure storage (httpOnly cookies). Ensured CORS and cookie settings are production-ready.
- Kept the frontend and backend in a monorepo for developer ergonomics; designed the system to deploy frontend to an edge CDN (Vercel) and backend to a long-running Node host (Render/Fly) because Socket.IO requires persistent connections.

## Tech stack

- Frontend: React (Vite), Tailwind CSS, DaisyUI, Zustand, axios, socket.io-client
- Backend: Node.js (ESM), Express, Socket.IO, Mongoose (MongoDB), dotenv, Cloudinary, Resend / Nodemailer
- Dev tooling: Vite, Nodemon, ESLint

## Quick local setup (PowerShell)

Clone and install dependencies, then run client and server in development mode:

```powershell
# from repo root
npm install --prefix client
npm install --prefix server

# Run frontend (Vite)
npm run dev --prefix client

# In another terminal, run server in dev mode
npm run dev --prefix server
```

Open the frontend (Vite should show the URL, e.g. http://localhost:5173) and the server health endpoint:

```powershell
Invoke-WebRequest http://localhost:3000/hello | Select-Object -ExpandProperty Content
```

## Environment variables

### Server (set in `server` host / .env on dev):

- PORT — port for the server (host overrides in many PaaS)
- MONGO_URI — MongoDB connection string
- JWT_SECRET — strong secret for signing JWTs
- NODE_ENV — set to `production` in deploys
- CLIENT_URL — the origin of the frontend (used for CORS)
- EMAIL_APP_PASSWORD or RESEND_API_KEY — email provider credentials
- EMAIL_FROM — address used for welcome emails
- EMAIL_FROM_NAME — name used for emails
- CLOUDINARY_CLOUD_NAME
- CLOUDINARY_API_KEY
- CLOUDINARY_API_SECRET
- ARCJET_KEY (optional)
- ARCJET_ENV (optional)

### Client (set in Vite / Vercel):

- VITE_API_URL — The full URL of the backend API (e.g. `https://chatify-server.onrender.com`). In development the client falls back to `http://localhost:3000`.

## Running a local production-like server (build client + serve from server)

This tests the server static-serving logic used in production.

```powershell
# build client
npm run build --prefix client

# set envs and start server (PowerShell)
$env:NODE_ENV='production'; $env:MONGO_URI='mongodb://127.0.0.1:27017/chatify'; node server/src/server.js

# Visit http://localhost:3000 (the server will serve the built client from client/dist)
```

## Vercel (frontend) + Render/Railway/Fly (backend) — recommended production flow

Why: Socket.IO needs a long-running Node process (WebSocket / Socket.IO servers don't fit serverless well). So deploy the static client to Vercel for fast CDN delivery and host the backend where persistent processes are supported.

1) Deploy backend to Render (or Railway/Fly):

- Create a new web service, connect your GitHub repository and point the service root to `/server`.
- Start command: `node src/server.js`
- Set environment variables on the host (MONGO_URI, JWT_SECRET, CLIENT_URL (your Vercel URL), CLOUDINARY_*, EMAIL_*, ARCJET_* etc.)
- Render will provide a secure URL (e.g. `https://chatify-server.onrender.com`).

2) Deploy frontend to Vercel (monorepo):

- Import the repo on Vercel.
- In Project Settings set:
	- Root Directory: `client`
	- Build Command: `npm run build`
	- Output Directory: `dist`
- Add Environment Variables (Vercel) for the project:
	- `VITE_API_URL` = `https://your-render-backend.example` (your backend's public URL)

3) Cross‑site cookies & CORS

- Server must set cookies with `sameSite: 'none'` and `secure: true` for cookies to be sent across domains in production (HTTPS required).
- Backend's CORS config should include `origin: CLIENT_URL` and `credentials: true` (the server already reads `CLIENT_URL` from env).

Optional: add a `vercel.json` rewrite if you want to proxy API calls via Vercel (note: WebSockets still require the backend host):

```json
{
	"rewrites": [
		{ "source": "/api/(.*)", "destination": "https://your-backend.example/$1" }
	]
}
```

## If you insist on hosting everything on Vercel (not recommended)

- Vercel is serverless-first and not a native fit for a Socket.IO server. You would need to either:
	- Move real-time functionality to a managed realtime provider like Pusher/Ably/Supabase Realtime, or
	- Host the backend elsewhere and keep frontend on Vercel.

## Testing & smoke checks

- Health check endpoint: `GET /hello` — returns `{message: 'Server is running'}`
- Auth endpoints (server): `/auth/signup`, `/auth/login`, `/auth/logout`
- Messages endpoints: `/messages` (check routes in `server/src/routes`)

### Quick CURL examples

```powershell
# Health
curl https://your-backend.example/hello

# Signup (example)
curl -X POST https://your-backend.example/auth/signup -H "Content-Type: application/json" -d '{"fullName":"Test","email":"test@example.com","password":"password123"}' -i
```

## File map / notable files

- `client/` — React Vite frontend
	- `client/src/lib/axios.js` — axios instance uses `VITE_API_URL` (frontend env) and `withCredentials: true`
	- `client/src/main.jsx` — React entry

- `server/` — Express + Socket.IO backend
	- `server/src/server.js` — app entry; serves `client/dist` in production
	- `server/src/lib/env.js` — environment variable mapping
	- `server/src/lib/db.js` — MongoDB connection
	- `server/src/lib/socket.js` — Socket.IO setup (auth middleware and mapping)
	- `server/src/controllers` — auth and message controllers

## Next steps & improvements

- Add E2E tests for authentication and messaging flows (Cypress or Playwright).
- Add CI pipeline that runs lint, unit tests, and builds client automatically.
- Add logging/monitoring (Sentry) and production-grade rate limiting.

## Contact

Add a short contact line here with your email, LinkedIn and GitHub profile so recruiters can reach you.

## License

MIT — feel free to reuse for interviews or demos.

——

If you want, I can:

- add a ready-to-commit `vercel.json` with the rewrite example,
- add a `.env.example` with all server env variable keys (no secrets), and
- run a local production simulation here and report any runtime errors I see.

Tell me which of the above you'd like next and I will implement it.

#   m i l o  
 #   m i l o - d e v  
 