# Nestar — Real-Estate Marketplace API

Backend for **Nestar**, a property marketplace where agents list properties and members browse, like, comment, follow each other and post on a community board.

Built as a **NestJS monorepo** with two apps:

| App | What it does |
|---|---|
| `apps/nestar-api` | GraphQL API (about 40 queries and mutations): members and auth, properties, board articles, comments, likes, follows, views; plus a WebSocket chat |
| `apps/nestar-batch` | Scheduled worker that recalculates top properties and top agents every night |

## Tech stack
NestJS 10 · TypeScript · GraphQL (Apollo Server) · MongoDB + Mongoose · JWT + bcrypt · WebSockets (`ws`) · `@nestjs/schedule` · class-validator · file uploads (`graphql-upload`)

## Highlights
- **Roles:** `USER`, `AGENT`, `ADMIN`, enforced with `@Roles`, `AuthGuard`, `RolesGuard` and an optional-auth `WithoutGuard`
- **Validation:** DTOs with class-validator on every input, plus a global logging interceptor
- **Real-time chat:** WebSocket gateway that checks the JWT on connect, broadcasts messages and online counts, and sends the last messages to new clients
- **Batch ranking:** cron jobs at 01:00 roll back old ranks, then rank top properties and top agents, so heavy work never slows the API
- **Uploads:** images up to 15 MB (10 per request) through GraphQL, served from `/uploads`

## Project structure
```
apps/
  nestar-api/src/
    components/   # auth, member, property, board-article, comment, like, follow, view
    schemas/      # Mongoose models
    libs/         # DTOs, enums, types, interceptors
    socket/       # WebSocket gateway
  nestar-batch/src/   # ranking cron jobs
```

## Run locally
```bash
npm install
touch .env                # fill in the variables below
npm run start:dev         # API   → http://localhost:<PORT_API>/graphql
npm run start:dev:batch   # batch worker
```

`.env` variables: `MONGO_DEV`, `MONGO_PROD`, `PORT_API`, `PORT_BATCH`, `SECRET_TOKEN`, `NODE_ENV`

## What I learned
Designing a GraphQL schema with NestJS code-first resolvers, role-based guards, splitting background jobs into their own process, and authenticating WebSocket connections with the same JWT as the API.

## Related
- Web prototype: [nestar-demo](https://github.com/husseinrakhmat/nestar-demo)
- Full Next.js client: `nestar-next` (private for now)
