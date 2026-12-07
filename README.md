# Sync Automations

A marketing site and small API for an agency-automation service, built as a Turborepo monorepo.

**Live site:** https://sync-automation-web.vercel.app

## What's inside

| Path | Purpose |
|------|---------|
| `apps/web` | Next.js landing page with an audit-request form that sends email over SMTP |
| `apps/api` | Next.js route handlers: health, leads, contact |
| `packages/types` | Zod schemas shared across apps |
| `packages/utils` | Shared helpers, including input sanitising |
| `packages/ui` | Shared components |

## API safeguards

- Input validation with Zod
- Security headers, including a Content Security Policy
- CORS limited to the web app's origin
- In-memory rate limiting: 50 requests per minute per IP

## Run it

```bash
pnpm install
cp apps/web/.env.example apps/web/.env.local   # SMTP settings for the form
pnpm run dev                                   # web :3000, API :3001
```

## Limitations

- Leads and contact messages are held in memory and lost on restart
- Rate limiting is per instance

## Stack

Next.js, TypeScript, Tailwind CSS, Zod, Turborepo, pnpm
