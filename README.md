# Nourish Daily

**Meal planning web app with a weekly vegetarian meal plan**

A Progressive Web App for managing daily meals and recipes, with time-based highlighting, customization and offline support.

![Version](https://img.shields.io/badge/version-1.6.9-green)
![License](https://img.shields.io/badge/license-MIT-blue)

**Live demo**: [bhushanchinmay.github.io/nourish-daily](https://bhushanchinmay.github.io/nourish-daily/)

---

## Features

### Core
- **Progressive Web App**: add to the home screen on mobile and desktop
- **Dark mode**: toggle in the header
- **Time-based view**: greeting, focus, highlighted meal and snack suggestion follow the current time
- **Offline use**: a service worker caches the app files
- **Update notice**: shown when a new version is available

### Meals
- **Customize today**: pick breakfast, lunch and dinner for the day
- **Weekly view**: see the whole week's plan
- **Diet-friendly meals**: tag your own meals, and browse the built-in recipes
- **Custom meals**: add, edit and delete your own, with up to 5 ingredients added in the form
- **Recipes view**: filter by breakfast, lunch, dinner or diet-friendly
- **Prepare list**: night tasks, groceries and daily essentials as a checklist

### Data
- **Export**: downloads a JSON file with your custom meals, imported recipes, and the built-in and custom meal options grouped by meal type. It also writes three older used-meal lists, which are normally empty. Daily selections, checklist ticks and the theme setting are not included.
- **Import**: merges a JSON backup into the data already in the browser. Entries are validated and cleaned before saving.

### Security
- Content Security Policy set by a meta tag
- Text entered in the meal form or imported from a file is escaped before it is stored

See [SECURITY.md](SECURITY.md) for details and known limits.

---

## Quick Start

### Local development

```bash
# Clone repository
git clone https://github.com/bhushanchinmay/nourish-daily.git
cd nourish-daily

# Run locally (choose one, then open the address it prints)
python3 -m http.server 8000    # Python
npx serve                       # Node.js
```

The service worker is registered at `/nourish-daily/sw.js`, so offline support does not work when the app is served from the root of a local server.

### Deploy to GitHub Pages

```bash
git push origin main
# GitHub Actions deploys to GitHub Pages
```

The path `/nourish-daily/` is written into `index.html`, `manifest.json` and `sw.js`. Change it in all three if you deploy under another name.

---

## File Structure

```
nourish-daily/
├── index.html          # Main app interface
├── style.css           # Styling
├── script.js           # Application logic
├── data.js             # Meal plans, recipes and data
├── config.js           # Configuration constants (loaded, but not read by the app)
├── env.config.js       # Environment settings (not loaded by the app page)
├── sw.js               # Service worker (offline and cache updates)
├── manifest.json       # Web app manifest (installability)
├── package.json        # Version and change history
├── tests.html          # Browser-based checks
├── icons/              # App icons
├── SECURITY.md         # Security policy
├── LICENSE             # MIT License
└── .github/workflows/  # Deployment workflow
```

---

## Testing

Open `tests.html` in a browser and click **Run All Tests**. The page runs three groups:

- **Unit**: data and configuration structure
- **Integration**: storage, merge, filtering, deduplication and time-based logic
- **Security**: text escaping and storage key naming

The page loads `data.js`, `env.config.js` and `config.js`. It does not load `script.js`: helper logic is checked against copies written inside the test page, so a passing run does not verify the app code itself.

---

## Changelog

### v1.6.9 (2027-01-02) - Offline Fixes
- Updating shortly after a release no longer keeps files from the previous version
- Links with extra text after the address (such as `?source=x`) now open offline

### v1.6.8 (2026-12-31) - Edit Fixes
- Editing an imported recipe now saves its name and description. It used to report success without saving
- Editing a meal no longer picks up ingredients from an edit you cancelled

### v1.6.7 (2026-09-26) - Prepare Checklist Resets Daily
- Night Tasks, Groceries and Custom Ingredients ticks no longer carry over (they were kept per weekday or forever)
- Every Prepare list starts fresh each day. Old ticks are cleaned up so saved data stops growing

### v1.6.6 (2026-09-26) - Renamed Meals Update Everywhere
- Renaming a custom meal (or changing its description) now updates today's pick on the Today and Weekly tabs, immediately and after a reload

### v1.6.5 (2026-09-25) - Diet-Friendly Delete Fix
- Deleting a diet-friendly meal no longer deletes other meals (e.g. every imported meal of that type)
- Diet-friendly imported meals no longer disappear from Manage and Recipes
- Imported recipes can be deleted from Manage
- Prepare lists every diet-friendly meal that needs an ingredient

### v1.6.4 (2026-09-25) - Safe Imports
- Imported backups are cleaned: names, descriptions and ingredients can no longer run code
- Invalid entries are skipped (and counted) instead of failing or half-saving the import
- Data saved by earlier imports is repaired on load, fixing a crash that could break the app

### v1.6.3 (2026-09-24) - Deleted Meals Cleanup
- Deleted custom meals no longer linger in the Weekly tab
- Deleting a meal (from Manage or Customize) refreshes Today, Weekly, Recipes and Manage immediately

### v1.6.2 (2026-09-24) - Weekly Meal Rotation
- Customize no longer runs out of meals: only meals picked on other days this week are greyed out
- Rotation resets every Sunday. Today's pick can always be changed or reset
- Greyed-out meals show "Had this week"

### v1.6.1 (2026-09-24) - Bug Fixes
- Fixed "+" (Add Meal) button crashing and never opening the form
- Cancelling an Edit no longer makes the next "Add" overwrite that meal
- Editing a meal no longer re-escapes names with &, <, > or quotes
- "New version available" toast no longer shows on first visit
- Weekly tab escapes meal titles, and CSP now allows the Google Font
- Export confirmation shows line breaks instead of literal "\n"
- Added PWA app icons (all 8 sizes) so the app is installable

### v1.6.0 (2026-01-17) - Simplified Add Meal Form
- Always show meal type selector (Breakfast/Lunch/Dinner)
- Diet-friendly option now just adds a tag
- Single unified form for all meals

### v1.5.1 (2026-01-17) - Improved Export
- Export includes all meal options (editable backup)
- Export no longer includes daily selections
- Edit JSON and reimport workflow

### v1.5.0 (2026-01-17) - Export & Data Persistence
- Export button to download all user data
- Import now restores meal selections
- Fixed deleted meals appearing in Today tab
- Selection validation tests added

### v1.4.4 (2026-01-17) - Security & Quality
- Input sanitization on all user inputs
- Cache version synced to v1.4.4
- README updated, renamed to "Web App"

### v1.4.3 (2026-01-17) - Critical Bug Fixes
- Fixed Customize button crash
- Fixed Today tab layout

### v1.4.2 (2026-01-17) - Testing & Security
- Browser-based test page
- Content Security Policy

### v1.4.0 (2026-01-17) - Unified Recipes Tab
- All Meals & Recipes in one view
- Filter by meal type with tags

### v1.2.0 (2026-01-17) - Import/Export
- Import/Export functionality
- Download Sample Plan

### v1.1.0 (2026-01-16) - Meal Management
- Manage tab with edit/delete
- Fixed ingredient deduplication

### v1.0.0 (2026-01-16) - Initial Release
- Installable web app with offline support
- Dark mode, time-based recommendations

---

## Troubleshooting

### App not updating
- Hard refresh: `Cmd+Shift+R` (Mac) or `Ctrl+Shift+R` (Windows)
- Clear the service worker: DevTools → Application → Service Workers → Unregister

---

## License

[MIT](LICENSE)
