# Meeting Room Availability Dashboard

Shows real meeting-room availability for Groww employees by syncing Google Workspace room calendars. Employees see calendar buffer blocks (what Google Calendar shows); admins see actual booking times vs buffer overhead.

## Features

- Live timeline (8 AM–8 PM) per room with a “now” indicator
- Employee view: amber buffer blocks, “next free” times, free-room count
- Admin view: green actual bookings + amber buffer tail, organizer/team/title on hover, buffer overhead stat
- Google OAuth login restricted to `@groww.in`
- Background sync every 60 seconds via service account
- Slack `/rooms` slash command with Block Kit responses

## Project structure

```
├── main.py              # FastAPI app (OAuth, API, Slack, static)
├── calendar_sync.py     # Google Calendar polling
├── models.py            # SQLModel tables
├── config.py            # Environment settings
├── static/index.html    # Single-page dashboard
├── requirements.txt
├── Dockerfile
├── railway.toml
├── render.yaml
└── .env.example
```

## Prerequisites

1. **Google Cloud project** with Calendar API and Admin SDK API enabled
2. **Service account** with domain-wide delegation (for calendar + optional directory lookup)
3. **OAuth 2.0 client** (Web application) for user login
4. **Room resource calendar IDs** from Google Workspace Admin → Resources
5. **Slack app** with a slash command (optional)

## Service account setup

1. In [Google Cloud Console](https://console.cloud.google.com/), create a service account and download the JSON key.
2. Enable **Google Calendar API** and **Admin SDK API**.
3. In Google Workspace Admin → Security → API controls → Domain-wide delegation, add the service account client ID with scopes:
   - `https://www.googleapis.com/auth/calendar.readonly`
   - `https://www.googleapis.com/auth/admin.directory.user.readonly`
4. Set `GOOGLE_DELEGATED_USER` to a user who can read all room calendars (e.g. `rooms-bot@groww.in`).
5. Share each room resource calendar with that user, or ensure domain-wide access covers resource calendars.

### Actual vs buffer end times

Calendar events usually block until `buffer_end` (what employees see). To expose true meeting end times to admins, set private extended properties on events when booking:

- `actualEnd` — ISO datetime of real end (e.g. `2026-05-19T13:20:00+05:30`)
- or `actualDurationMinutes` — integer minutes from start

Without these, the syncer estimates `actual_end` from the calendar block.

## OAuth setup

1. Create an OAuth client (Web application).
2. Authorized redirect URI: `https://YOUR_DOMAIN/auth/callback` (and `http://localhost:8000/auth/callback` for local dev).
3. Set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `SECRET_KEY` in `.env`.
4. Restrict OAuth consent to internal users if possible.

## Local development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your credentials and ROOM_CALENDAR_IDS
uvicorn main:app --reload
```

Open http://localhost:8000 and sign in with a `@groww.in` account.

### Room metadata

Optional `ROOM_METADATA` JSON (see `.env.example`) sets display name, capacity, and floor per calendar ID.

## Slack app setup

1. Create an app at https://api.slack.com/apps
2. Add a slash command:
   - Command: `/rooms`
   - Request URL: `https://YOUR_DOMAIN/slack/rooms`
   - Short description: Check meeting room availability
3. Copy the **Signing Secret** to `SLACK_SIGNING_SECRET`
4. Install the app to your workspace

**Usage**

- `/rooms` — which rooms are free right now
- `/rooms Alpha 3pm` — is room “Alpha” free at 3 PM, and when is it free next

## Deploy to Railway

1. Push this repo to GitHub.
2. Create a new project on [Railway](https://railway.app) → Deploy from GitHub.
3. Add environment variables from `.env.example` (paste service account JSON path or mount the file as a secret volume; for Railway you can set `GOOGLE_SERVICE_ACCOUNT_JSON` to the raw JSON string).
4. Set `APP_URL` to your Railway public URL.
5. Add the same URL to Google OAuth redirect URIs.
6. Railway sets `PORT` automatically; `railway.toml` configures the start command.

## Deploy to Render

Use the included `render.yaml` blueprint or create a Web Service from the Dockerfile and set the same environment variables.

## API

| Endpoint | Description |
|----------|-------------|
| `GET /` | Dashboard UI |
| `GET /auth/login` | Start Google OAuth |
| `GET /api/me` | Current session user |
| `GET /api/rooms` | All rooms + today’s events (auth required) |
| `POST /slack/rooms` | Slack slash command handler |

## Environment variables

See `.env.example` for the full list.

## License

Internal use — Groww.
# -rooms
