# Bookshelf

A personal reading tracker. Keep your books on shelves, follow your progress, and work towards a yearly reading goal.

**[Live demo](https://reading-list-ruby-tau.vercel.app/)** · **[Backend repository](https://github.com/gummymule/reading-list-api)**

![Bookshelf library page](docs/screenshot.png)

> The backend runs on a free plan and sleeps when idle, so the first request may be slow.

## Features

- Register, log in, and log out, with a private library for each account
- Add, edit, and delete books, including cover image and genre
- Three shelves: Want to Read, Currently Reading, and Read
- Reading progress and favorites
- Search by title, author, or genre, and sort by date added or title
- Yearly reading goal with a progress bar

## Tech stack

| Area | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Server state | TanStack Query |
| Forms | React Hook Form, Zod |
| UI | Tailwind CSS 4, shadcn/ui, Lucide icons |
| Backend | Go, PostgreSQL ([separate repository](https://github.com/gummymule/reading-list-api)) |
| Hosting | Vercel (frontend), Railway (API and database) |

## Architecture

```mermaid
flowchart LR
    Browser -->|"/api/*"| Next["Next.js on Vercel"]
    Next -->|rewrite| API["Go API on Railway"]
    API --> DB[(PostgreSQL)]
```

### Technical decisions

- **API requests go through a Next.js rewrite.** The browser only talks to the frontend's domain, so the `HttpOnly` login cookie is first-party and isn't affected by third-party cookie blocking.
- **Favorites update optimistically.** The heart changes immediately and rolls back if the request fails.
- **Search and sort live in the URL.** A filtered view survives a refresh and can be bookmarked. Search input is debounced.
- **Data access is layered.** Components call hooks, hooks call repositories, and repositories share one typed API client.

## Run locally

You need Node.js 20.9 or later and the [backend](https://github.com/gummymule/reading-list-api) running on port 8080.

```bash
git clone https://github.com/gummymule/reading-list.git
cd reading-list
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment variables

| Name | Description | Default |
|---|---|---|
| `API_URL` | Backend origin, without `/api` or a trailing slash | `http://localhost:8080` |

`API_URL` is read at build time, so redeploy after changing it.

## Project structure

```
src/
├── app/            Pages and layouts
├── components/     UI and feature components
├── constants/      Form schemas, query keys, labels
├── hooks/          Queries and mutations
├── lib/            API client and utilities
├── repositories/   API calls grouped by resource
└── types/          Shared TypeScript types
```

## Known limitations

- Password reset is turned off in production until email delivery is added.