# Sweet Home — Monthly Budget Dashboard

A responsive, browser-based personal finance dashboard for reviewing monthly income, expenses, savings, and transaction history. The interface is built with HTML, CSS, and vanilla JavaScript and retrieves its data from a Google Apps Script web app.

## Features

- Choose a month and view its budget summary and income/expense breakdowns.
- Browse transaction history.
- Upload a receipt image or PDF using file selection, drag and drop, or a mobile device's camera. Receipt uploads are limited to 15 MB.
- Cache previously loaded dashboard data in the browser for faster subsequent visits.
- Use the dashboard on desktop and mobile screens.

## Run locally

No build step or package installation is required. Serve the repository as static files, for example:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a browser. The dashboard needs an internet connection to load its Google Apps Script backend and external styles/scripts.

## Backend configuration

The Apps Script web app URL is configured by `GOOGLE_SCRIPT_URL` near the top of `script.js`. The frontend uses this endpoint to load available months and transaction data, and to submit receipt uploads. The Apps Script backend itself is not included in this repository; its deployment and access settings must be managed separately.

If you use a different backend, update the URL and ensure it supports the actions and response formats expected by `script.js`.

## Privacy and security

This application handles personal financial information. The URL in the frontend is a public deployment identifier, not a private key; do not treat it as an access control mechanism. Review the Apps Script deployment permissions and the linked data/storage permissions before sharing or deploying the site. Anyone able to use the frontend may be able to access whatever the backend makes available.

Fetched budget and transaction data is also cached in the browser's `localStorage` under `budgetDashboardCache_v1`. Avoid using shared devices for sensitive records, and clear the site's stored data when needed. Before sharing this repository, review its Git history as well as the current files for any real financial information or credentials.

## Project files

- `index.html` — dashboard layout and external stylesheet/script references.
- `style.css` — responsive visual styling.
- `script.js` — data loading, dashboard rendering, caching, navigation, and receipt uploads.
- `favicon.ico`, `apple-touch-icon.png` — browser and device icons.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
