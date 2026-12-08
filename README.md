# Library Management System - project documentation

[![CI](https://github.com/youssef50505/library/actions/workflows/ci.yml/badge.svg)](https://github.com/youssef50505/library/actions/workflows/ci.yml)

A full documentation page for a library management system built with **Spring Boot (Java 21)**,
**Angular 19** and **PostgreSQL**. Written in Arabic with RTL layout, and published as one static
HTML page.

## What the documentation covers

- Project overview and the overall architecture (backend, frontend, database, how they talk).
- The backend: entities, the DTO pattern, repositories, the service layer, controllers, error
  handling and CORS setup.
- The frontend: models, services, components and routing.
- The database schema (`authors` and `books`, one-to-many) and a full API reference.
- How to run the project and the file structure.

## Screenshots

<img src="docs/screenshots/home.png" alt="The documentation site at the top of the page: the hero and the first section" width="860">

*Desktop at 1350px: the hero and the first section.*

<img src="docs/screenshots/mobile.png" alt="The same page on a phone at 390px wide" width="300">

*Phone at 390px: the same layout, with a code block scrolling inside its own box instead of widening the page.*

## Files

- `index.html` - the documentation itself, about 2,000 lines of content. It is the landing page, so `/` serves it directly.
- `library-project-docs.html` - a small redirect to `/`, kept so links to the old path keep working.
- `index.html` - a one-line redirect to the docs page so the root URL works on static hosts such as
  Vercel.

This repository holds the documentation page only; the application source is not in it.

## View it

Open `index.html` in a browser, or serve the folder and go to `/`:

```bash
python -m http.server
```

MIT licensed, © 2026 Youssef Hassan. See `LICENSE`.

## Production build and deploy

Everything below was run on this commit.

```bash
npm ci            # no dependencies, this only writes the lockfile check
npm run lint      # syntax check every script
npm run build     # publish gates, then dist/
npm test          # 7 checks against the build and the running server
PORT=8080 npm start
```

`npm run build` refuses to publish a page that uses a pictographic character, loads anything from a third party, or points at a file that is not in the tree. It strips HTML comments, stamps the commit into a `build` meta tag and prints the before/after size of every file. It writes `dist/`.

The server reads two variables, listed by name in `.env.example`:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORT` | `8080` | port to listen on |
| `HOST` | `0.0.0.0` | interface to bind; `127.0.0.1` on a laptop |

Run proof:

```bash
curl -fsS http://localhost:8080/healthz        # {"status":"ok","version":"1.1.0",...}
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/   # 200
```

`/healthz` is what a load balancer or a container health check should watch. Every response carries `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer` and a strict Content-Security-Policy. Text is gzipped, pages are revalidated by ETag, and a path that climbs out of `dist/` is refused.

Container (base image pinned by tag):

```bash
docker build -t library:1.1.0 .
docker run --rm -p 8080:8080 library:1.1.0
curl -fsS http://localhost:8080/healthz
```

Any static host also works: publish `dist/`.

## Changelog

### 1.1.0

- Added a production build (`npm run build`) with three publish gates, a `dist/` artifact, a commit stamp and a size report.
- Added a zero-dependency server with `PORT`/`HOST`, gzip, ETag, security headers and `/healthz`, a multi-stage `Dockerfile` with a `HEALTHCHECK`, `.env.example`, and a CI workflow that builds, tests, serves the build and builds the image on Node 20 and 22.
- Added seven tests: the build output and the running server.
- Removed every pictographic character from the interface.
- Replaced the Google Fonts links with local copies under assets/fonts/, so the page loads nothing from a third party.
