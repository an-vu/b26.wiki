# Dev login and accounts

**The switch you may remember as “dev mode” is `APP_AUTH_REQUIRE_PASSWORD=false`.** It tells the backend to accept an existing user's email without checking a password. It is separate from the Spring `dev` / `prod` / `postgres` profile.

## Sign in as the seeded local administrator

Use this only with your own local development app and database.

1. In `backend/.env.dev`, set:

   ```dotenv
   APP_AUTH_REQUIRE_PASSWORD=false
   ```

2. Apply the setting:
   - Host development: stop and rerun `npm run dev` or `npm run dev:backend`.
   - Docker:

     ```bash
     docker compose -f docker-compose.yml -f docker-compose.db.yml up -d --force-recreate backend
     ```

3. Open **http://localhost:4200/signin**.
4. Enter **`anvu@local`** and any placeholder password. The form displays a password field, but the backend ignores it in this mode.
5. Open **http://localhost:4200/b/default** to edit, or use the account menu to choose another board.

A fresh database seeds the `anvu` administrator with email `anvu@local` and **no password hash**. There is no default admin password to remember. If you changed that account's email in an existing database, use its current email instead.

The bypass does not create a missing user. “Invalid email or password” can mean the email is absent from the connected database, the flag was not applied, or you are contacting a different backend.

## Use normal authentication

Set `APP_AUTH_REQUIRE_PASSWORD=true` and restart/recreate the backend. Go to Sign In → “Don't Have an Account?” to create a normal user.

Signup creates the account, a starter board, its main-board preference, and a session in one transaction. It opens `/b/<new-board-slug>` so the board can be edited. The public main-board URL is `/<username>`.

| Account | Access |
|---|---|
| Signed out | Public boards and public read endpoints |
| Signed-in user | Create boards, edit/delete owned boards, change own profile/preferences |
| Administrator | Edit any board and change system route mappings |

A new signup has the `USER` role, not `ADMIN`. The account-menu Sign Out action works. Password reset/change and account deletion are not implemented yet; see [Feature status](Features).

## Common confusion

- **No Edit button?** Open `/b/<slug>`, not `/settings` or `/<username>`. You also need ownership or admin access.
- **Have an admin token?** `APP_ADMIN_TOKEN` is an alternative credential for system route writes. It does not sign you in or replace owner/admin session checks on board edits.
- **Remember Me?** The checkbox currently does not change session behavior; the bearer token is stored in browser local storage.
- **Testing from a phone?** Prefer a normal test account. Password bypass would allow reachable clients to sign in as an existing user by email.

Keep password checking enabled for deployed or shared environments. [Page URLs](Pages-and-Editing) · [Configuration](Runtime-Config-%28Dev-vs-Prod%29) · [Troubleshooting](Troubleshooting)
