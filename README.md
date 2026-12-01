# NOVA Public Web Hosting Platform

แพลตฟอร์มเว็บโฮสติ้งหลายโหนด (Multi-Node Public Web Hosting Platform) พร้อม Control Plane กลาง

## Stack

- **Node.js Control Plane** (Express + React/Vite) — SQLite local หรือ **PostgreSQL** เมื่อตั้ง `DATABASE_URL`
- **PHP 8.2+ bundle** (`nova-hosting/`) สำหรับ multi-node production
- Billing, Support Tickets, File Manager, Cloudflare DNS, Node Agent

## Quick start

```bash
npm install --legacy-peer-deps
cp .env.example .env
# optional: DATABASE_URL=postgres://...
npm run dev
```

## PostgreSQL

```bash
npm run migrate:pg
# or start server — schema/seed runs when DATABASE_URL is set
```

## Deploy

See `deploy/docker-compose.yml`, `deploy/Dockerfile`, `deploy/PRODUCTION_WORKFLOW.md`.

## CI

GitHub Actions: `.github/workflows/ci.yml` (lint/build + PHP syntax)
GitHub Pages: `.github/workflows/pages.yml`

## License

Private / project use.
