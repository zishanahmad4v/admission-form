# Auth Backend

Simple Express + SQLite backend for signup/login with JWT.

## Run

```bash
npm install
npm run dev
# or
npm start
```

Env vars (optional):
- `PORT` (default 4000)
- `DB_PATH` (default `data.sqlite`)
- `JWT_SECRET` (default dev value)
- `CORS_ORIGIN` (default `*`)

## API

Base URL: `/api/auth`

- POST `/register`
  - body: `{ name, email, password }`
  - 201: `{ user, token }`
  - 409: `{ error }` when email exists

- POST `/login`
  - body: `{ email, password }`
  - 200: `{ user, token }`
  - 401: `{ error }` invalid creds

- GET `/me`
  - header: `Authorization: Bearer <token>`
  - 200: `{ user }`

- GET `/health` root health check