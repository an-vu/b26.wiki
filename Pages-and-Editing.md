# Find pages and edit boards

Most screens use the same board renderer. Some routes display a board in read-only mode; `/b/<slug>` exposes editing controls to the owner or an administrator.

## Default page map

Append these paths to `http://localhost:4200`:

| Page | View route | Editable board route on a fresh database |
|---|---|---|
| Home | `/` | `/b/home` |
| Default admin board | `/anvu` | `/b/default` |
| Settings | `/settings` | `/b/settings` |
| Insights | `/insights` | `/b/insights` |
| Sign-in / signup toggle | `/signin` | `/b/signin-board` |
| Any user's main board | `/<username>` | `/b/<that-board-slug>` |

There is no dedicated `/signup` route. Switch to signup inside the sign-in widget.

Admins can remap the four system routes in settings, and board slugs can change. The table shows initial defaults. `GET /api/system/routes` returns the current system mappings; `GET /api/users/<username>/main-board` resolves a user's current main board.

`/u/<slug>` redirects to `/b/<slug>` for compatibility. In URLs and API method names, a parameter sometimes called `boardId` is actually the **slug**; see [API reference](API-Reference).

## Everyday board editing

1. Sign in and open an owned board at `/b/<slug>`.
2. Choose Edit. The app loads a fresh board/widget snapshot.
3. Edit the displayed title/description, add or remove widgets, choose tile sizes, and use Up/Down to reorder.
4. Choose Done to save board details and widgets together. Choose Cancel to discard local widget edits.
5. To change the internal board name or URL, use the board-identity menu and its separate Save/Cancel controls.

The **board name** labels the board in menus. The **title** and **description** appear on the page. The **slug** is the changeable URL segment; the internal database ID stays stable.

If another tab changed the board, saving returns a conflict and keeps your local drafts. Copy any work you want to retain, then cancel and reopen the editor to load the latest version. Navigation and browser reload warn before discarding unsaved edits.

## Main board and deletion

Use the account menu's **Set Main Board**, or the main-board selector in settings, to choose the board shown at `/<username>`.

A board selected as a user's main board cannot be deleted; choose another main board first. System route references can also prevent deletion through database foreign keys; remap the system route before removing its board.

The appearance controls are still incomplete. Saving board identity does not persist theme, background, pattern, or radius. See [Feature status](Features) for what currently works.
