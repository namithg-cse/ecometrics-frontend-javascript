# Ecometrics Frontend (JavaScript)

This repository contains the Ecometrics web frontend, converted from TypeScript/TSX to JavaScript/JSX. It is kept separate from the original full-stack repository so it can be reviewed or integrated later.

The frontend uses Next.js App Router and React. It calls the existing Express API for calculations, benchmarks, and saved footprints. Better Auth handles sign-in, with its local SQLite database stored in `sqlite.db`.

## Requirements

- Node.js 20.9 or newer
- npm
- The Ecometrics backend running at `http://localhost:4000`
- MongoDB running for backend footprint storage

Next.js 16 requires Node.js 20.9 or newer. See the [Next.js installation requirements](https://nextjs.org/docs/app/getting-started/installation).

## Install and configure

From the root of this repository:

```bash
npm install
cp .env.example .env.local
```

Open `.env.local` and replace `BETTER_AUTH_SECRET` with a new secret. On macOS or Linux, generate one with:

```bash
openssl rand -base64 32
```

The local `.env.local` settings should look like:

```dotenv
BETTER_AUTH_SECRET=paste-the-generated-secret-here
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=http://localhost:4000
```

Keep `.env.local` private; it is excluded from Git. The frontend uses SQLite for auth data and MongoDB is used by the separate Express backend for saved footprint records.

## Start locally

Start MongoDB and the backend from the original `FSD-Lab` repository in one Terminal window. The backend needs these values in its `backend/.env`:

```dotenv
PORT=4000
MONGODB_URI=mongodb://localhost:27017/ecometrics
FRONTEND_URL=http://localhost:3000
```

From the root of the original `FSD-Lab` repository, start its backend:

```bash
npm --prefix backend run dev
```

In a second Terminal window, go to this JavaScript frontend repository and run the auth table migration once:

```bash
npx @better-auth/cli migrate
```

Then start the frontend:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Keep both Terminal windows open while using the app. The backend API documentation is at [http://localhost:4000/docs](http://localhost:4000/docs).

## Available scripts

```bash
npm run dev     # Start the local Next.js development server
npm run build   # Build the frontend for production
npm start       # Start the production build
```

## Project layout

```text
app/                       Next.js routes, layouts, styles, and auth handler
  api/auth/[...all]/       Better Auth route handler
  dashboard/               Dashboard and calculator pages
  dashboard/goal/          Personal monthly target and progress page
  login/                   Login and sign-up page
components/                Navigation, charts, theme, and UI components
lib/                       API client, auth client, and theme helpers
auth.js                    Better Auth server configuration
jsconfig.json              JavaScript path alias configuration
```

## Integration notes

- The frontend remains dependent on the separate Express API for calculations, benchmarks, and saved footprints.
- The API must allow the frontend origin `http://localhost:3000` and receive credentials for protected footprint routes.
- Local auth accounts and sessions are stored in `sqlite.db`; footprint records remain in the backend's MongoDB database.
- The added `/dashboard/goal` page stores its goal in this browser's local storage; it is a frontend-only prototype and does not sync across browsers or devices.
- This repository contains frontend code only. It does not include the Express backend or MongoDB data.
- The calculator uses approximate emission factors. Refer to the original project README and backend methodology before presenting results as formal emissions accounting.

Original full-stack project: [owoist/FSD-Lab](https://github.com/owoist/FSD-Lab).
