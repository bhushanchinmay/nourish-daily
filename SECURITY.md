# Security Policy

Nourish Daily is a static web app (HTML, CSS and JavaScript) hosted on GitHub Pages. It has no backend, accounts or API keys. Meals, recipes and settings are stored in the browser's `localStorage`.

## Current protections

- **Content Security Policy**: a meta tag in `index.html` limits scripts to the app's own origin and inline code. Styles may also come from `fonts.googleapis.com` and fonts from `fonts.gstatic.com`.
- **Escaping**: text entered in the meal form is escaped before it is stored.
- **Import cleaning**: backup files are treated as untrusted. Only known fields are kept, text in meals and recipes is escaped, ids and meal types are checked, and invalid entries are skipped. Stored custom meals and recipes are cleaned again when the app loads.
- **External resources**: the only third-party resource is Google Fonts (a stylesheet and font files). There are no third-party scripts or analytics.
- **Transport**: the live site is served by GitHub Pages over HTTPS.

## Known limits

- The policy allows `'unsafe-inline'` for scripts and styles, so it does not block injected inline code. Protection against script injection relies on escaping.
- Loading Google Fonts sends a request from the visitor's browser to Google.
- `localStorage` is not encrypted. It is shared by every page on the same origin, including other GitHub Pages projects under the same account. Anyone with access to the browser profile can read it.
- All code and built-in data are public, as with any client-side app.

## Reporting a problem

Use GitHub private vulnerability reporting (the **Report a vulnerability** button on the repository's Security tab). If that button is not available, open an issue that asks for a private contact and leave out sensitive details.
