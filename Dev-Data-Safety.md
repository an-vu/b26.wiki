## Dev Data Safety

### Stable Local DB Path

- Dev DB uses: `${user.home}/.b26/b26-dev.mv.db`
- This path is stable even if you run backend from different folders.
- Override path only if needed: `B26_DATA_DIR=/custom/path`

### Backup / Restore

Create backup:

```bash
npm run db:backup
```

Restore backup:

```bash
npm run db:restore -- ./backups/<backup-file>.tgz
```

Notes:
- Restore overwrites current local dev DB files.
- Restart backend after restore.