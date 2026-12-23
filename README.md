# Our Little Corner

A private-style web app for couples: shared photos, a shared calendar, a game scoreboard and name lists in one place. Built for two real users with plain HTML, CSS, JavaScript and Supabase.

## Features

- **Home:** a counter of time together, a photo carousel and photo uploads.
- **Games:** a running head-to-head scoreboard across the games we play.
- **Names:** shared lists of baby and pet name ideas.
- **Calendar:** a month view that combines several iCalendar feeds.
- **Inspo pics:** photo folders with a gallery view and downloads.
- **Everywhere:** light and dark themes, a mobile-friendly layout and a QR code to open the page on a phone.

## Tech stack

| Area | Choice |
|---|---|
| Front end | HTML, CSS, vanilla JavaScript |
| Backend | Supabase (database and storage) |
| Libraries | supabase-js, ical.js, qrcode |
| Deployment | GitHub Actions to GitHub Pages |

## Running it locally

1. In Supabase, create `Games` and `Names` tables, plus `Homepage` and `Inspo Pics` storage buckets.
2. Copy `config.example.js` to `config.js` and add your project URL and anon key.
3. Serve the folder, for example with `python3 -m http.server`, and open `http://localhost:8000`.

The database schema is not included. See [DEPLOYMENT.md](DEPLOYMENT.md) for hosting.

## Privacy

The app has no sign-in yet, so it is not suitable for sensitive content as it stands. Adding authentication is the next step.

## Credits

Built by Abigail Barnhardt. Deployment guide and configuration templates contributed by [@DranzerZERogue56](https://github.com/DranzerZERogue56).
