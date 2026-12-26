# ecommerce

Node.js/Express + MongoDB backend for an e-commerce site. Work in progress: the
API-key / JWT authentication module is here; product, cart and order modules are not yet.

## Stack

- Node.js + Express 4
- MongoDB with Mongoose
- JWT + bcrypt, API keys (`x-api-key`) and key tokens
- `compression`, `morgan`, `dotenv`

## Getting started

```bash
npm install
# create a .env with the database settings below
npm start          # runs `nodemon server.js`
```

The server listens on `DEV_APP_PORT` (default `3055`). MongoDB connection settings
are read in `src/configs/config.mongodb.js`:

| Variable | Purpose |
|---|---|
| `DEV_DB_HOST` | MongoDB host |
| `DEV_DB_PORT` | MongoDB port |
| `DEV_DB_NAME` | Database name |

## What's implemented

- `POST /v1/api/shop/signup` — shop sign-up: validates the payload, hashes the
  password with bcrypt and creates the account (`src/controllers/auth.controller.js`,
  `src/services/auth.service.js`).
- API-key and permission middleware in `src/auth/checkAuth.js`.
- Mongoose models for `user`, `apikey` and `keytoken`.
- A ready-to-send request in `src/postman/auth.post.http`.

## Project layout

```
server.js              starts the HTTP server
src/
  app.js               Express app: middleware, DB init, routes
  auth/                checkAuth.js (api key + permission checks)
  configs/             MongoDB config
  controllers/         auth controller
  dbs/                 Mongoose connection initialisation
  models/              user, apikey, keytoken
  routes/              router index + auth routes
  services/            apikey, keyToken and auth services
  utils/               helpers
```

## Known gaps

- The auth router (`src/routes/auth/index.js`) is not mounted in `src/routes/index.js`
  yet, so the sign-up route is not reachable as-is.
- In `src/auth/checkAuth.js` the API-key guard returns `403` when `x-api-key` is
  present — the condition looks inverted and should be fixed before relying on it.
- Error handling in `src/app.js` is a placeholder.

## License

MIT
