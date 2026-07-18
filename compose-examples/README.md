# compose-examples

Sanitized `docker-compose` snippets for services behind the [Traefik + Authentik](../traefik-authentik) edge.
The pattern is always the same: put the app on the external `proxy` network, add Traefik labels for the host +
TLS, and (optionally) `middlewares=authentik@file` to gate it behind single sign-on.

- **[`docker-compose.yml`](docker-compose.yml)** — Uptime Kuma (behind SSO) and Vaultwarden (its own auth), as
  two worked examples of the pattern.

Swap the image and host, keep the label pattern. Secrets go in a gitignored `.env`.
