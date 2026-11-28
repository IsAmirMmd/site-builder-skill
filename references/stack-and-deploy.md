# Stack, Database and Deployment

## Contents
1. Stack
2. Backend placement
3. Prisma and migrations
4. Environment variables
5. Build command
6. Vercel, Neon and Cloudflare
7. Documentation to ship

## 1. Stack

TypeScript (strict), Next.js, Prisma ORM, PostgreSQL. Production-ready and scalable. Validate data at API boundaries and handle errors properly.

## 2. Backend placement

Before implementation ask: **"Do you want the backend inside the same Next.js application, or a separate backend project/folder?"**

- **Option A, same application**: `app/`, `components/`, `lib/`, `api/`, `prisma/`
- **Option B, separate backend**: `frontend/`, `backend/`, `database/`

If separate, explain deployment options:

1. **Personal server / VPS**: backend runs on their own server; explain the required deployment architecture.
2. **Cloudflare Workers**: only if the backend is compatible with the Workers runtime. Explain limitations and runtime compatibility (for example Node-only APIs, Prisma needing a compatible driver/adapter) before choosing it.

## 3. Prisma and migrations

Every schema change goes through a Prisma migration. Production uses `prisma migrate deploy`. Never use destructive development commands (`migrate dev`, `migrate reset`, `db push --force-reset`) against production.

## 4. Environment variables

Secrets live in environment variables: `DATABASE_URL`, `AUTH_SECRET`, `SMS_API_KEY`, `VERCEL_TOKEN`, other API keys. Never commit secrets, never expose server secrets to the client. Provide `.env.example` with no real credentials.

## 5. Build command

Production build must: (1) generate Prisma Client, (2) deploy migrations, (3) build the app.

```bash
prisma generate
prisma migrate deploy
next build
```

Wire this into the actual package scripts for the chosen architecture.

## 6. Vercel, Neon and Cloudflare

After core functionality is complete, ask: **"Would you like to deploy this project to Vercel?"**

If yes, ask for a **Vercel API Token**, and tell the user where to create it and which permissions are needed. Never hard-code the token, commit it, put it in frontend code, expose it publicly, or store it in regular source files. Use secure environment variables/secrets.

For Vercel, recommend **Neon Serverless Postgres** where appropriate. Configure credentials securely; database credentials must never reach the browser.

## 7. Documentation to ship

Local development, environment variables, database setup, Prisma migrations, authentication, CMS, e-commerce and orders (if present), deployment, Vercel, Neon, Cloudflare Workers (if applicable), security considerations.
