# URL Shortener

A full-stack URL shortener that turns long `http`/`https` links into 6-character codes, redirects visitors with HTTP 302, and records click counts in MongoDB.

## Problem

Long URLs are awkward to share, hard to remember, and give no simple signal of how often they are used. This project provides a small REST API and a React UI that create short links, redirect to the original destination, and expose per-link click totals.

## Features

- Create a short link from a destination URL (`POST /api/urls`)
- Validate that the destination is a well-formed `http` or `https` URL
- Generate a random 6-character code from `A–Z`, `a–z`, and `0–9`
- Retry code generation on unique-index collisions (MongoDB duplicate key `11000`), up to 5 attempts
- Redirect `GET /:code` to the original URL with status 302 and increment the click counter with MongoDB `$inc`
- Fetch stats for a code without incrementing clicks (`GET /api/urls/:code`)
- List stored links newest-first with `page` and `limit` query parameters
- React client for shortening, copying, opening, filtering recent links, and showing a QR code via a public QR image API
- Health check at `GET /health`
- Production deploy path on Vercel: Express serves the built client and connects to MongoDB per request

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js (CommonJS) |
| HTTP server | Express 5 |
| Database | MongoDB via Mongoose |
| Config | `dotenv` |
| Client | React 19, Vite 6 |
| Hosting | Vercel (`framework: express`) |

## Architecture and request flow

The backend is layered: routes map HTTP methods to controllers, controllers validate input and shape responses, services talk to the Mongoose model, and the model defines the MongoDB document.

```
Browser (React)
    │
    ├─ POST /api/urls          create short link
    ├─ GET  /api/urls          list links
    ├─ GET  /api/urls/:code    read stats
    └─ GET  /:code             redirect
            │
            ▼
     Express (index.js)
            │
            ├─ JSON body parser and request logger
            ├─ GET /health (no database)
            ├─ static client from public/ or client/dist when a build exists
            ├─ connectDB() middleware for remaining routes
            ├─ /api/urls  →  urls router  →  urlsController  →  urlService  →  Url model
            └─ GET /:code →  redirectUrl  →  lookup, $inc clicks, 302
```

**Create.** The controller trims `originalUrl`, rejects empty values and non-`http(s)` URLs, then asks the service to insert a document. The service generates a code and saves. If MongoDB reports a duplicate `code`, it retries with a new code.

**Redirect.** The controller loads the document by `code`. A missing code returns 404. Otherwise it increments `clicks` with `findByIdAndUpdate` and `$inc`, then responds with `302` and `Location` set to `originalUrl`.

**Stats.** The same lookup returns the JSON representation and does not change `clicks`.

**Short URL host.** Responses build `shortUrl` from `BASE_URL` when it is set and is not a localhost value. On Vercel, the controller falls back to `VERCEL_PROJECT_PRODUCTION_URL` in production, then `VERCEL_URL`, then `http://localhost:3001`.

**Database connection.** `connectDB` reuses an open Mongoose connection and a shared connect promise, which suits Vercel's per-request function model. Local `npm start` connects once before listening.

## Folder structure

```
.
├── index.js                      Express app, static hosting, health, error handler
├── vercel.json                   Vercel Express build and function config
├── package.json                  API scripts and server dependencies
├── .env.example                  Sample local environment file
├── src/
│   ├── config/db.js              MongoDB connection helper
│   ├── routes/urls.js            /api/urls routes
│   ├── controller/urlsController.js
│   ├── services/urlService.js    Code generation, persistence, listing, clicks
│   └── models/url.js             Url schema
└── client/
    ├── index.html
    ├── vite.config.js            Dev server on 5173; proxies /api to port 3001
    ├── package.json
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── api.js                fetch helpers for the REST API
        ├── index.css
        └── components/
            ├── ShortenForm.jsx
            ├── RecentLinks.jsx
            └── Icons.jsx
```

Vite writes the production client build to `public/`. `index.js` serves `public/` when `public/index.html` exists, otherwise `client/dist/`.

## Setup

**Requirements:** Node.js, npm, and a MongoDB deployment (for example MongoDB Atlas).

1. Clone the repository and install API dependencies:

```bash
git clone https://github.com/surabhinavkashyap/url-shortener.git
cd url-shortener
npm install
```

2. Create a local env file from the example and set `MONGODB_URI`:

```bash
cp .env.example .env
```

3. Run the API:

```bash
npm run dev
```

The server listens on `PORT` (default `3001`). `GET /health` returns `{ "message": "Server is running" }`.

4. In a second terminal, install and start the React client:

```bash
npm --prefix client install
npm run client
```

Vite serves the UI at `http://localhost:5173` and proxies `/api` to `http://localhost:3001`. Short-link redirects (`GET /:code`) are handled by the Express server.

**Serve the built UI from Express:**

```bash
npm run build
npm start
```

`npm run build` installs client dependencies and runs the Vite production build into `public/`.

**Vercel:** set `MONGODB_URI` in the project environment. `vercel.json` builds the client and runs `index.js` as an Express app. Optionally set `BASE_URL` to the public origin used in `shortUrl` values.

## Environment variables

The application reads these variables:

| Variable | Required | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | Yes | MongoDB connection string. Missing values fail database connection. |
| `PORT` | No | Local listen port. Defaults to `3001`. Unused when Vercel invokes the exported app. |
| `BASE_URL` | No | Public origin prefixed onto short codes. Trailing slashes are stripped. Localhost values are ignored when a Vercel host is available. |
| `VERCEL_ENV` | No | Set by Vercel. When it is `production`, the controller may use `VERCEL_PROJECT_PRODUCTION_URL`. |
| `VERCEL_PROJECT_PRODUCTION_URL` | No | Set by Vercel. Used as the short-link host in production when `BASE_URL` is unset or localhost. |
| `VERCEL_URL` | No | Set by Vercel. Fallback host for preview deployments. |

## API

Successful link objects use this shape:

```json
{
  "id": "665f1c2e8a1b2c3d4e5f6789",
  "originalUrl": "https://example.com/docs",
  "code": "aB3xY9",
  "shortUrl": "http://localhost:3001/aB3xY9",
  "clicks": 0,
  "createdAt": "2026-01-15T12:34:56.789Z"
}
```

`id` is the MongoDB document id as a string. `shortUrl` uses the resolved public origin plus `code`. Error bodies are `{ "error": "<message>" }`.

| Method | Path | Description | Success |
| --- | --- | --- | --- |
| `GET` | `/health` | Liveness check. Does not connect to MongoDB. | `200` `{ "message": "Server is running" }` |
| `GET` | `/` | Serves the React `index.html` when a client build is present. Otherwise returns a small JSON map of API routes. | `200` |
| `POST` | `/api/urls` | Create a short link. | `201` link object |
| `GET` | `/api/urls` | List links, newest first. | `200` array of link objects |
| `GET` | `/api/urls/:code` | Read one link and its click count. Does not increment clicks. | `200` link object |
| `GET` | `/:code` | Look up the code, increment clicks, redirect. | `302` to `originalUrl` |

### `POST /api/urls`

Request:

```json
{ "originalUrl": "https://example.com/docs" }
```

The controller trims the string. Missing or non-string values return `400` `{ "error": "Original URL is required" }`. Values that are not valid `http` or `https` URLs return `400` `{ "error": "A valid http or https URL is required" }`. Persistence failures return `500` `{ "error": "Failed to create short URL" }`.

The same destination URL may be shortened more than once; each successful create stores a new code.

### `GET /api/urls`

Query parameters:

| Parameter | Default | Behavior |
| --- | --- | --- |
| `page` | `1` | 1-based page index. Parsed with `parseInt`; invalid values fall back to `1`. |
| `limit` | `10` | Page size. Parsed with `parseInt`; invalid values fall back to `10`. |

The handler returns a JSON array, not a pagination envelope. Failures return `500` `{ "error": "Failed to list URLs" }`.

The React client requests `GET /api/urls?limit=10` (page defaults to 1).

### `GET /api/urls/:code`

Returns the link object for `code`. Unknown codes return `404` `{ "error": "URL not found" }`. Failures return `500` `{ "error": "Failed to fetch URL stats" }`.

### `GET /:code`

On success, increments `clicks` and redirects with `302`. Unknown codes return `404` `{ "error": "URL not found" }`. Failures return `500` `{ "error": "Server error" }`.

### Other errors

- Malformed JSON bodies: `400` `{ "error": "Invalid JSON body" }`
- Missing `MONGODB_URI`: `500` `{ "error": "Database is not configured" }`
- Other unhandled errors: `500` `{ "error": "Server error" }`

## Data model

Collection documents are defined by the Mongoose `Url` model:

| Field | Type | Rules |
| --- | --- | --- |
| `originalUrl` | String | Required. Stored as submitted after trim. |
| `code` | String | Required. Unique index. 6 characters from the 62-character alphabet. |
| `clicks` | Number | Defaults to `0`. Incremented only on redirect. |
| `createdAt` | Date | Defaults to `Date.now`. Used to sort listings newest first. |

Mongoose also stores `_id`. The API exposes that value as `id`.

## Design decisions

**Layered backend.** Routes stay thin, controllers own HTTP validation and status codes, and services own persistence. That split keeps redirect, stats, and create flows using the same lookup and response mapping.

**Random codes with a unique index.** Codes are drawn independently of the destination URL, so identical long URLs can map to different short links. Uniqueness is enforced by MongoDB (`code: { unique: true }`). On duplicate key `11000`, create retries with a new code, up to 5 attempts, then fails.

**Atomic click counts.** Redirects increment with `$inc` rather than reading `clicks`, adding one, and writing the document back. Concurrent redirects therefore do not lose updates at the counter field.

**302 redirects.** A temporary redirect keeps browsers from treating the short URL as a permanent replacement, so later visits still hit this service and can be counted.

**`http`/`https` only.** Destinations are parsed with the URL constructor. Other schemes are rejected before insert.

**Paginated listing.** `listUrls` applies `sort`, `skip`, and `limit` so the list endpoint does not return the full collection by default.

**Serverless-friendly database access.** The connection helper caches the Mongoose connection. API routes connect through middleware so Vercel invocations can reuse a warm connection. `GET /health` stays independent of the database.

**Client and API on one origin in production.** Vercel builds the React app and Express serves those static files, so the browser can call `/api/urls` with relative paths.

## Future improvements

- Custom aliases, expiration, and deletion of short links
- Pagination metadata (`total`, `page`, `limit`) and UI controls beyond the first page of 10
- Per-link analytics beyond a single click counter (time series, referrer)
- Rate limiting on create and redirect
- Authentication and per-user link ownership
- Automated API and UI tests
- First-party QR generation instead of a third-party image URL
