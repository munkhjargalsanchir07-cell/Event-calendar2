# Chronicle — History Calendar

Chronicle is a responsive, browser-based historical events calendar. It includes a calendar view, chronological timeline, searchable archive, category collections, event detail modals, bookmarks, and custom event creation.

## Run locally

No build tools or package installation are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local development server, you can also run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a new repository on GitHub, for example `chronicle-history-calendar`.
2. Upload `index.html`, `styles.css`, `app.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish your site. The published URL will appear in the Pages settings.

## Features

- Daily historical highlights
- Month calendar with marked event dates
- Chronological timeline
- Search across titles, descriptions, locations, categories, and years
- Category collections, including Mongolian history
- Event detail view with source links
- Bookmarks and user-created events
- Responsive desktop and mobile layouts
- Browser local storage for custom events and bookmarks

## Project structure

```text
chronicle-2/
├── index.html
├── styles.css
├── app.js
└── README.md
```

## Data notes

The included archive is a starter dataset, not a complete or exhaustive history database. Dates, descriptions, and source links should be independently checked before public or educational use. The Mongolian history section is intentionally a starting point and should be expanded using reliable Mongolian-language historical sources and academic references.

Custom events and bookmarks are stored in the current browser's local storage. They do not sync between devices or users.

## License

MIT — see `LICENSE`.
