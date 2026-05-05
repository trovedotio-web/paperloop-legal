# paperloop-legal

Public legal documents for [Paperloop](https://play.google.com/store/apps/details?id=io.trove.paperloop) — privacy-first PDF scanner.

- **Privacy Policy**: [privacy.md](./privacy.md)
- **Terms of Service**: [terms.md](./terms.md)
- **Index**: [index.md](./index.md)

These pages are required to be reachable at public URLs for the Google Play Store listing.

## Hosting on GitHub Pages

1. Create a public repo on GitHub (any name, e.g. `paperloop-legal`) under your account
2. Push these files to the `main` branch
3. Repo settings → **Pages** → Source: **Deploy from a branch** → Branch: **main** → Folder: **/ (root)** → Save
4. After ~2 min, GitHub gives you a URL like `https://YOUR_USERNAME.github.io/paperloop-legal/`
5. Test that these resolve in a browser:
   - `https://YOUR_USERNAME.github.io/paperloop-legal/privacy`
   - `https://YOUR_USERNAME.github.io/paperloop-legal/terms`
6. Update those URLs in the app at `src/screens/SettingsScreen.js` lines ~660–664

## Custom domain (later)

If you point a domain (e.g. `trove.io/paperloop`) at GitHub Pages, follow [GitHub's custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) and update the URLs in the app accordingly.

## License

Content of these pages may be freely copied and adapted for similar privacy-first apps.
