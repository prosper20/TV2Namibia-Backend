# TV2Namibia API

A REST API for **TV2Namibia**, a video streaming platform. It manages the video catalogue (including live streams and preview scheduling), content categories, private creator channels and ad placements. Built with Node.js, Express, TypeScript and MongoDB.

## Architecture

```mermaid
flowchart LR
    Client["Web / mobile client"] -->|HTTP JSON| API

    subgraph API["Express API (TypeScript)"]
        direction TB
        MW["Middleware<br/>CORS · body-parser · cookie-parser · mongo-sanitize"]
        R["Routers<br/>/videos · /categories · /private · /ads"]
        F["Generic CRUD controller factory<br/>+ APIFeatures (filter · sort · fields · paginate)"]
        T["Response transformers"]
        E["Central error handler (AppError)"]
        MW --> R --> F --> T
        F -.-> E
    end

    F -->|Mongoose| DB[("MongoDB")]
```

**Design notes**
- **Controller factory**: one generic `create / all / one / update / delete` implementation is reused by every resource, so adding a new resource only needs a model and a router.
- **Query features**: list endpoints support filtering (including `gte/gt/lte/lt` operators), `sort`, `fields` projection, `page` and `limit`, and `search`.
- **Transformers** whitelist which fields go back to clients, so the API never leaks internal document fields.
- **Security**: `express-mongo-sanitize` blocks NoSQL injection, and a central `AppError` handler gives consistent error responses.

## Endpoints

Every resource exposes the same CRUD shape:

| Resource | Base path | Model highlights |
|---|---|---|
| Videos | `/videos` | category, sources (quality/src/type), `isLive`, preview date and time, active flag |
| Categories | `/categories` | category name and sub-categories |
| Private channels | `/private` | creator profile, role, social links, info blocks and the channel's videos |
| Ads | `/ads` | title, image/url, placement `space`, upload flag |

| Method | Path | Action |
|---|---|---|
| `GET` | `/<resource>` | List (supports `?sort=-createdAt&fields=title&page=1&limit=20&category=news`) |
| `POST` | `/<resource>` | Create |
| `GET` | `/<resource>/:id` | Get one |
| `PUT` | `/<resource>/:id` | Update |
| `DELETE` | `/<resource>/:id` | Delete |

## Tech stack

Node.js · Express 4 · TypeScript 5 · MongoDB / Mongoose 8 · lodash · nodemon / ts-node

## Getting started

```bash
git clone https://github.com/prosper20/TV2Namibia-Backend.git
cd TV2Namibia-Backend
npm install
```

Create a `.env` file:

```bash
PORT=3000
DB_URL=mongodb+srv://<user>:<password>@<cluster-host>/tv2namibia
```

```bash
npm run dev      # ts-node + nodemon
npm run build    # compile to ./build
npm start        # run compiled build
```

## Project structure

```
src/
  controllers/   # factory.ts (generic CRUD) + per-resource controllers, error controller
  core/          # config, db connection, shared types
  models/        # Mongoose schemas: video, category, privateChannel, ads
  routes/        # Express routers
  transformers/  # response shaping
  utils/         # APIFeatures, AppError, asyncHandler
```

## Author

**Bobson Prosper Paebi** ([@prosper20](https://github.com/prosper20)), backend developer. Portfolio: [bubstack-dev.vercel.app](https://bubstack-dev.vercel.app)
