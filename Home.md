# The Voting Game — Digital

Deployment guides for the three supported auth setups. Each page is a
complete, self-contained `docker-compose.yml` you can copy straight into
an empty directory and run — no local clone needed (`build:` points at
the repo's git URL directly).

- **[Deploy: Password + OIDC](Deploy-Password-and-OIDC)** — both login
  paths active at once
- **[Deploy: OIDC only](Deploy-OIDC-only)** — single sign-on is the only
  way in
- **[Deploy: Password only](Deploy-Password-only)** — no external
  identity provider, the simplest option

For everything else — game modes, the question bank, security notes,
running from a local clone instead — see the
[main README](https://github.com/scotCW/vgde#readme).
