# Start here

BlueBerry 2026 (B26) is a board builder: users create pages, arrange widgets, and share a main board at `/<username>`.

**Returning after a while? Start with one of these:**

| I want to… | Read this |
|---|---|
| Run the app without installing Java, Node, or PostgreSQL | [Docker setup](Docker) |
| Edit code with the Angular development server | [Local development](Getting-Started-%28Local%29) |
| Sign in as the local admin / remember “dev mode” | [Dev login and accounts](Dev-Login-and-Accounts) |
| Find the pages and their editable URLs | [Page and editing guide](Pages-and-Editing) |
| Fix a startup or login problem | [Troubleshooting](Troubleshooting) |

## The essentials

- The website is at **http://localhost:4200**. Port **8080** is the API, not the website.
- Application data lives in **PostgreSQL**. H2 is used by the fast backend tests.
- The local password-bypass switch is `APP_AUTH_REQUIRE_PASSWORD=false`; it requires a backend restart/recreation. See the dev-login page before using it.
- `/settings`, `/insights`, `/signin`, `/`, and `/<username>` are read-only board views. Open `/b/<board-slug>` to edit as an owner or admin.
- The current Docker setup uses **two Compose files** for a complete local stack. Follow the Docker page rather than assuming plain `docker compose up` starts a database.

## Understand or maintain the project

[Architecture](Architecture-Overview) · [Project structure](Project-Structure) · [Feature status](Features) · [Tech stack](Tech-Stack) · [Why this stack](Why-This-Stack)

[Configuration](Runtime-Config-%28Dev-vs-Prod%29) · [API reference](API-Reference) · [Database and backups](Dev-Data-Safety) · [Testing](Testing) · [Deployment](Deployment) · [Phone / LAN access](How-to-Access-From-Another-Device-%28Same-Network%29)

This wiki was reconciled with published commit [`614e8e2`](https://github.com/an-vu/b26/commit/614e8e245021daf54c9157b6360e75a4569fce0a) on October 6, 2026. Older H2 setup instructions and “no auth” descriptions have been replaced. Unfinished UI controls are called out on the feature-status page.
