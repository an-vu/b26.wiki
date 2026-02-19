## 

Suggested wiki outline:
1. Start app (`npm run dev`)
2. Find host machine IP (`ipconfig getifaddr en0` / `en1`)
3. Open `http://<host-ip>:4200` from phone/tablet
4. Troubleshooting:
   - same Wi‑Fi required
   - firewall permission
   - avoid `localhost` on phone

Find your Mac IP:

```bash
ipconfig getifaddr en0
```

If `en0` is empty:

```bash
ipconfig getifaddr en1
```

On iPhone/tablet (same Wi-Fi), open:
- `http://<your-mac-ip>:4200`
- `http://<your-mac-ip>:4200/b/default`