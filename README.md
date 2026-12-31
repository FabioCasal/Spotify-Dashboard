# My Spotify

A one-page dashboard: your last 50 plays, and your top
artists and tracks over about the last year. There is nothing to install and no backend. The
page talks to Spotify directly, and your sign-in stays in your browser's local storage.

## Setup (once)

1. Go to https://developer.spotify.com/dashboard and create an app. The account that owns the
   app needs Spotify Premium.
   - Redirect URI: `http://127.0.0.1:8888/` (exactly this; Spotify rejects `localhost`)
   - API: Web API
2. Copy the app's **Client ID**. You don't need the client secret.

## Run

From this folder:

```
python -m http.server 8888 --bind 127.0.0.1
```

Open http://127.0.0.1:8888/, paste the Client ID and connect.

## What Spotify doesn't provide

- Recently played stops at 50 tracks and leaves out podcasts.
- "Last year" is Spotify's own ranking (`long_term`, about a year). The API has no play
  counts, minutes or dates for it.
- Sign-in lasts 180 days, then you connect again.
