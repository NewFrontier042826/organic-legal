# organic-legal

The four pages Google Play requires Organic to host publicly, plus a landing page.

| File | Used by |
| --- | --- |
| `privacy.html` | Play Console → App content → **Privacy policy** (and linked inside the app) |
| `delete-account.html` | Play Console → App content → **Data safety** → account deletion URL |
| `child-safety.html` | Play Console → App content → **Child safety standards** |
| `terms.html` | Linked from the app and from the store listing |
| `index.html` | Landing page that links to all four |

## 1. Fill in the placeholders

Two values are missing on purpose. Replace them everywhere before publishing:

- `REPLACE_WITH_SUPPORT_EMAIL` — the support inbox
- `REPLACE_WITH_CONTACT_NAME` — the named child-safety point of contact

```bash
node fill.mjs "support@example.com" "Juan Dela Cruz"
```

Then check nothing is left:

```bash
grep -r REPLACE_WITH . && echo "still unfilled" || echo "all filled"
```

## 2. Publish on GitHub Pages

1. Create a **new public** repository called `organic-legal` on the account that owns the app.
2. Upload every file in this folder to the repository root (drag and drop in the GitHub web UI is fine).
3. Repository → **Settings** → **Pages** → Source: *Deploy from a branch*, Branch: `main`, Folder: `/ (root)` → Save.
4. Wait a minute, then open `https://<account>.github.io/organic-legal/`.

The app expects exactly that base URL. If you host somewhere else, set
`EXPO_PUBLIC_LEGAL_BASE_URL` in `.env` to the new base (no trailing slash) and rebuild.

## 3. Check it the way Google will

Open each page **in a private window**, signed out, and confirm:

- it loads over `https://` with no certificate warning;
- it does not ask for a login, and is not geo-blocked;
- it is a normal web page, not a PDF or a download;
- it names the app (Organic) and the developer.

A page that fails any of these is the single most common reason a Play review is delayed.
