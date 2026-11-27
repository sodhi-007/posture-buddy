# Posture Buddy

A small rigatoni named Buddy who reminds you to sit up straight. He stands in a countdown ring and slouches a little more as the minutes pass. When the timer runs out, he hops up and tells you to fix your posture.

**Live demo:** https://sodhi-007.github.io/posture-buddy/

## Features

- Reminders every 15, 20, 30, 45 or 60 minutes, or any custom interval from 1 to 180 minutes
- Buddy leans more as the timer runs down, then hops upright when it goes off
- "I'm sitting tall" or "Snooze 5 min" when a reminder fires
- A daily tally of check-ins and how many times you sat up
- A chime made with the Web Audio API (no audio files)
- A blinking tab title so you notice the reminder from another tab
- Settings and today's tally saved in `localStorage`

### Extra features in the Claude desktop app

When the page runs as an installed Claude artifact app, it also uses the artifact runtime's `desktop` and `tts` capabilities:

- **Floating mode:** a frameless, transparent, always-on-top window that sits in the bottom-right corner of the screen and stays visible on every desktop space. You can drag it anywhere.
- **Menu bar timer:** shows the minutes left on the macOS menu bar (or the Windows system tray), with Pause, Remind me now and Show actions.
- **System notifications** and a Dock badge when a reminder fires.
- **Voice:** Buddy can say the reminder out loud.

In a regular browser, these features turn themselves off and the page works as a normal web timer.

## How it's built

It's one self-contained `index.html` with no build step and no dependencies:

- **Character and ring:** hand-written inline SVG. The lean, arm positions and countdown ring are updated from JavaScript on every tick.
- **Timer:** based on timestamps (`endAt - Date.now()`), so it stays accurate when the browser slows background tabs.
- **Fonts:** Lilita One and Nunito from Google Fonts.
- **Desktop integration:** `claude.use("desktop")` and `claude.use("tts")`. Every call is feature-detected and wrapped so it fails quietly anywhere else.

## Run it locally

```bash
git clone https://github.com/sodhi-007/posture-buddy.git
cd posture-buddy
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a browser.

## License

MIT
