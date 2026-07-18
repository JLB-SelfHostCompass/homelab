# Traefik + Authentik forward-auth

The pattern I put in front of **every** app in the lab: [Traefik](https://traefik.io) terminates TLS and
routes by hostname, and [Authentik](https://goauthentik.io) gates access with single sign-on via Traefik's
**forward-auth** middleware. Add one label to a service and it's behind SSO — no per-app auth to configure.

## How it works

1. A request for `app.example.com` hits Traefik.
2. Traefik's `authentik@file` middleware forwards the request to Authentik's outpost
   (`/outpost.goauthentik.io/auth/traefik`) to check the session.
3. Not logged in → Authentik redirects to the login page. Logged in → Authentik returns `X-authentik-*`
   headers (username, groups, email) that the app can trust.

The upshot: **one login for the whole lab**, group-based access, and apps that never implement their own auth.

## Files
- [`docker-compose.yml`](docker-compose.yml) — Traefik + a demo protected app (`whoami`) wired to the middleware.
- [`dynamic/authentik.yml`](dynamic/authentik.yml) — the forward-auth middleware definition (`authentik@file`).

## Use it
1. Deploy Authentik separately (its own compose — server + worker + DB + Redis; see the Authentik docs) and
   create a **Proxy Provider** in "forward auth (single application)" mode.
2. Point the middleware's `address` at your Authentik outpost.
3. Copy `.env.example` → `.env`, set `ACME_EMAIL` and your domain, and bring it up:
   ```
   docker network create proxy   # once
   docker compose up -d
   ```
4. Gate any service by adding `traefik.http.routers.<name>.middlewares=authentik@file` to its labels.

> Sanitized: `example.com`, no real hosts/IPs, secrets via `.env`. Swap in your own.
