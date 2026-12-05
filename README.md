# SB Website

## Requirements

- Node.js 20.9 or newer (Node.js 22 LTS is recommended)
- npm
- The API/backend this storefront connects to
- Docker Desktop with Docker Compose, if running it in a container

This repository contains the Next.js storefront only; it does not start the API or a database.
Set `NEXT_PUBLIC_API_URL` to an API endpoint reachable from the user's browser.

## Run locally

1. Install Node.js, then create/update `.env` in the project root using the provided template.
2. Replace the placeholder values, especially `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_BASE_URL`,
   `NEXT_PUBLIC_MAP_API`, and the `NEXT_PUBLIC_FIREBASE_*` settings. Keep
   `NEXT_PUBLIC_SEO=true` when running the Next.js server.
3. Install dependencies and start the development server:

   ```sh
   npm install
   npm run dev
   ```

4. Open <http://localhost:3000>.

For a production run, build first with `npm run build`, then start the custom server. On
PowerShell:

```powershell
$env:NODE_ENV = "production"
$env:NODE_PORT = "8004"
node server.js
```

The production server listens on port `8004`. `npm start` currently uses Unix-style
environment-variable syntax, so use the PowerShell commands above on Windows.

## Run with Docker Compose

1. Make sure `.env` exists in the project root and replace its placeholder values. Docker
   Compose uses these values during the image build because Next.js embeds `NEXT_PUBLIC_*`
   settings in the client bundle. It also supplies `.env` to the running container.
2. Build and start the storefront:

   ```sh
   docker compose up --build
   ```

3. Open <http://localhost:8004>. Stop it with `Ctrl+C`, or use
   `docker compose down` in another terminal.

Rebuild the image after changing any `NEXT_PUBLIC_*` setting. These settings are public:
anything prefixed with `NEXT_PUBLIC_` can be included in browser assets, so do not put
private credentials or server-only secrets in them.
