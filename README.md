# Code Pinga

Code Pinga is a multiplayer bingo-style game. The repository contains an Angular
frontend, a NestJS API with Socket.IO support, and a PostgreSQL database managed
with Prisma.

## Requirements

- Node.js 20.19 or later and npm
- Docker Desktop with Docker Compose, or a local PostgreSQL 15+ server
- Git

## Run locally

The steps below run the database in Docker and the frontend and backend directly
on your machine.

### 1. Start PostgreSQL

From the repository root, start only the database service:

```powershell
docker compose up -d postgres
```

The Compose file sets the database name, user, password, and host port. Use
those same values in the backend connection string below. If you use your own
PostgreSQL server instead, create a database and use its connection details.

### 2. Configure and migrate the backend database

Create `backend/.env` with:

```dotenv
DATABASE_URL="postgresql://postgres:<password-from-docker-compose>@localhost:5432/CODE_PINGA?schema=public"
JWT_SECRET="replace-with-a-long-random-local-secret"
PORT=3000
```

Replace the password placeholder with the value configured for PostgreSQL in
`docker-compose.yml`. Keep this file local; do not commit secrets.

In a new terminal, install the backend dependencies and apply the checked-in
Prisma migrations:

```powershell
cd backend
npm install
npx prisma generate
npx prisma migrate dev
```

`migrate dev` creates/updates the local schema from `backend/prisma/migrations`.
Run it again after pulling new migrations. There is currently no seed script, so
register a user in the app to create initial application data.

### 3. Start the backend

In the same `backend` terminal:

```powershell
npm run start:dev
```

The API listens on `http://localhost:3000` and uses the `/api` prefix. For
example, authentication routes are under `http://localhost:3000/api/auth`.

### 4. Point the frontend to the local backend

The frontend environment currently defaults to the deployed API and socket
server. Before running locally, edit `frontend/src/environment/environment.ts`
to use local URLs:

```typescript
export const environment = {
  production: false,
  googleClientId: 'YOUR_GOOGLE_CLIENT_ID',
  apiUrl: 'http://localhost:3000/api',
  socketUrl: 'http://localhost:3000',
};
```

Google sign-in is optional. Email/password registration and login do not need a
Google client ID. To enable Google sign-in, set `GOOGLE_CLIENT_ID` in
`backend/.env` to the same OAuth web client ID used for `googleClientId` above,
and authorize `http://localhost:4200` as a JavaScript origin in that Google
OAuth client.

### 5. Start the frontend

Open another terminal:

```powershell
cd frontend
npm install
npm start
```

Open `http://localhost:4200`. Register or log in to start using the app.

## Database and Prisma commands

Run Prisma commands from `backend` so they load `backend/.env` and
`backend/prisma.config.ts`:

```powershell
# Regenerate the Prisma client after schema changes
npx prisma generate

# Create and apply a migration during local development
npx prisma migrate dev --name describe-your-change

# Check migration status
npx prisma migrate status
```

Commit new migration files under `backend/prisma/migrations` with the schema
change. Do not edit an already-applied migration; create another migration
instead.

## Tests and builds

Run commands from the relevant project directory:

```powershell
# Backend unit tests, e2e tests, and production build
cd backend
npm test
npm run test:e2e
npm run build
```

```powershell
# Frontend tests and production build
cd frontend
npm test
npm run build
```

## Docker Compose

`docker-compose.yml` also defines backend and frontend containers. For the
local development workflow above, start only `postgres`: the frontend currently
builds with the deployed API URLs unless its environment configuration is
changed before building.

## Troubleshooting

- **Prisma cannot connect:** confirm PostgreSQL is running (`docker compose ps`)
  and that `DATABASE_URL` uses `localhost` and the matching database credentials.
- **Backend fails during startup with a JWT configuration error:** set a
  non-empty `JWT_SECRET` in `backend/.env`.
- **Browser requests fail:** check that the frontend environment uses
  `http://localhost:3000/api` and that the API is running. The backend allows
  the Angular development origin `http://localhost:4200`.
- **History or replay requests return 404:** those requests currently use
  hard-coded URLs in the history page that omit the backend's `/api` prefix.
- **Google sign-in is unavailable:** verify the same `GOOGLE_CLIENT_ID` is set
  in the backend and frontend and that the local origin is authorized in Google
  Cloud.
