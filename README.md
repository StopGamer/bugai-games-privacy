# bugai-games-privacy

Static site hosting the Bugai Games privacy policy at **privacy.bugaigames.com**.

Served by GitHub Pages from the `main` branch root. The `CNAME` file binds the
custom domain.

## DNS setup (one-time, on Squarespace)

Add a CNAME record on `bugaigames.com`:

```
Host:   privacy
Type:   CNAME
Value:  stopgamer.github.io
TTL:    3600
```

Then in GitHub repo → Settings → Pages: verify custom domain `privacy.bugaigames.com` and enable **Enforce HTTPS** once the cert provisions (usually within minutes).

## Editing

Edit `index.html` and push to `main`. Pages redeploys automatically.
