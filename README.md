# Time-Analytics

A privacy-focused web application that visualizes how time is allocated across Google Calendar events.

**Time-Analytics does not store calendar events or analytics data.** It retrieves data from Google Calendar when the user requests an analysis and processes it in the browser.

## Features

- Google account sign-in using Google Identity Services
- Dynamically retrieves calendars available to the signed-in account
- Select calendars to include in an analysis
- Assign custom category names to calendars
- Combine calendars by assigning them the same category name
- Analyze the last 7 days, current week, last 30 days, current month, current year, or a custom date range
- Category, daily, weekday, and hourly summaries
- CSV export of category totals
- Read-only Google Calendar access

## Privacy and data handling

- No application database or dedicated server is required.
- Calendar event data and calculated analytics are held in browser memory while the page is open.
- The app does not persist event data, analytics, access tokens, or category settings.
- The access token is held in browser memory for the current page session.
- Closing or reloading the page clears in-memory data; users must reconnect and retrieve the data again.
- No refresh token is stored.
- The app requests read-only calendar scopes. It cannot create, edit, or delete calendar events.

Google's own services and the static hosting provider may process data according to their respective terms and privacy policies. This project does not control those services.

## Technology

- HTML, CSS, JavaScript
- Google Identity Services
- Google Calendar API v3
- Chart.js
- Static hosting (for example, Vercel)

The application is intentionally delivered as a single-page static site. There is no application backend, database, or server-side token exchange.

## Setup

### 1. Create a Google Cloud project

1. Create a project in Google Cloud Console.
2. Enable the **Google Calendar API**.
3. Configure the OAuth consent screen.
4. Create an OAuth 2.0 Client ID for a **Web application**.
5. Add the domains from which the app will be served to **Authorized JavaScript origins**. For local development, add `http://localhost:8000`. For production, add the deployed HTTPS origin.
6. Configure the consent screen and complete any Google verification required for public use of the requested scopes.

The app requests these scopes:

- `https://www.googleapis.com/auth/calendar.calendarlist.readonly`
- `https://www.googleapis.com/auth/calendar.events.readonly`

These scopes are read-only. Google may require OAuth verification before an app using these scopes can be made available to the general public. Check Google's current requirements before launch.

### 2. Configure the OAuth Client ID

Open `index.html` and find:

```js
window.TIME_ANALYTICS_GOOGLE_CLIENT_ID = "YOUR_GOOGLE_OAUTH_CLIENT_ID.apps.googleusercontent.com";
```

Replace the placeholder with the OAuth Client ID created in Google Cloud Console.

The Client ID is intended to be public in a browser application. **Never put a Google OAuth Client Secret in this project or in browser code.**

### 3. Run locally

Because the Google Identity Services library and Google APIs are loaded from HTTPS origins, use a local HTTP server rather than opening the file directly.

For example, with Python installed:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Make sure `http://localhost:8000` is listed as an authorized JavaScript origin in Google Cloud Console.

### 4. Deploy to Vercel

1. Create a GitHub repository and upload the project files.
2. Import the repository into Vercel.
3. Use the static site configuration. No build command is required; the output is the repository root.
4. Add the deployed HTTPS origin to the OAuth Client ID's authorized JavaScript origins.
5. Open the deployed site and test the Google sign-in and calendar retrieval flow.

No Vercel serverless function, database, or dedicated server is required by this implementation.

## Usage

1. Open the deployed site.
2. Select **Googleカレンダーを接続**.
3. Sign in and grant the requested read-only permissions.
4. Choose the calendars to analyze.
5. Assign category names. Calendars with identical category names are combined.
6. Choose a date range and select **分析する**.
7. Review the charts and optionally export category totals as CSV.

## Calculation notes and limitations

- All-day events are excluded because they do not represent a specific time interval.
- Events are expanded using Google Calendar's `singleEvents` option, so recurring events in the selected period are included.
- Event durations are summed as scheduled. Overlapping events are counted independently and can therefore make the total exceed actual clock time.
- The daily, weekday, and hourly charts split timed events across calendar-day and hour boundaries using the browser's local time zone.
- Cancelled events and events without usable start/end date-times are not included.
- This is a static browser application. Access-token lifetime and consent behavior are controlled by Google. Users may need to reconnect when a token expires.
- The app does not persist category names or selected calendars between page loads.
- The app has no account system and does not synchronize settings between devices.

## Security notes

- Do not add a Client Secret to `index.html` or any other browser-delivered file.
- Restrict authorized JavaScript origins to the domains you control.
- Use HTTPS in production.
- Review the Google OAuth verification requirements before public launch.
- Keep dependencies and third-party scripts under review. This page currently loads Google Identity Services and Chart.js from their respective CDNs.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

The MIT License permits commercial use, modification, distribution, and private use, subject to its conditions. It does not impose a non-commercial restriction.

## Disclaimer

The software is provided "AS IS", without warranty of any kind, express or implied, to the extent permitted by applicable law. See the warranty and liability provisions in `LICENSE`.
