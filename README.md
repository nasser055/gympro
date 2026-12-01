# GYM PRO — official website

Static site (HTML + CSS + a tiny language-switch script). No build server, no external fonts, no trackers.

| Page | File |
|---|---|
| Home | `index.html` |
| Privacy Policy | `privacy.html` |
| Terms of Service | `terms.html` |
| Delete account & data (Google Play "account deletion URL") | `delete-account.html` |

Arabic is the default; the button switches to English (remembered). `?lang=en` opens a page in English directly.

## Editing

The pages are generated from `_src/` (bodies) and `_src/site.json` (contact email, developer name, governing law, minimum age, dates).

```
python _src/build.py
```

Any empty value in `site.json` appears on the page as a red **[يحتاج تأكيد] / [to be confirmed]** marker. `build.py` must print `values still to confirm: 0` before the links are used in Google Play Console.

## Publish (free, HTTPS) — GitHub Pages

1. Sign in at github.com → **New repository** → name `gympro` → **Public** → Create.
2. **Add file → Upload files** → drag everything inside this folder (including `assets/` and `.nojekyll`; `_src/` is optional) → Commit.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
4. After about a minute the site is at `https://<your-username>.github.io/gympro/`:
   - `https://<your-username>.github.io/gympro/privacy.html`
   - `https://<your-username>.github.io/gympro/terms.html`
   - `https://<your-username>.github.io/gympro/delete-account.html`

Alternative: Cloudflare → Workers & Pages → Create → Pages → **Upload assets** → drag this folder → `https://<name>.pages.dev/`.

## Google Play Console

- App content → **Privacy policy**: the privacy.html URL.
- App content → **Data safety → Account deletion URL**: the delete-account.html URL.
- Store listing → **Website** (optional): the home URL.
