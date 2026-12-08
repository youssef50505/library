# Library Management System - project documentation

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

## Files

- `library-project-docs.html` - the documentation itself, about 2,000 lines of content.
- `index.html` - a one-line redirect to the docs page so the root URL works on static hosts such as
  Vercel.

This repository holds the documentation page only; the application source is not in it.

## View it

Open `library-project-docs.html` in a browser, or serve the folder:

```bash
python -m http.server
```

MIT licensed, © 2026 Youssef Hassan. See `LICENSE`.
