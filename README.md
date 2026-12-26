# Investment and referral system

A full-stack assignment with a Next.js client and an Express/MySQL server. The server exposes authentication, transaction and admin routes; the client includes registration, login and dashboard pages.

## Local setup

Install dependencies separately in `server/` and `client/`. Configure the server's database and JWT settings using the environment variables referenced in [`server/src/`](server/src/), then start each side in a separate terminal:

```sh
cd server
npm install
npm run dev
```

```sh
cd client
npm install
npm run dev
```

The server defaults to port 5500. Its startup code synchronizes database tables with `alter: true` and creates a default admin account when there are no users. Use a disposable local database and review that behaviour before running it against existing data or deploying.
