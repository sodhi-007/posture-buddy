# Posture Buddy

Meet Teabing, a small rigatoni who keeps an eye on your posture. Every few minutes a note pops up and he does a 10-second stretch with you. Then the timer starts over.

## Features

- **Stretch reminders** every 15, 20, 30, 45 or 60 minutes, or any custom interval from 1 to 180 minutes.
- **Guided 10-second stretches:** a chin tuck, a back stretch or an arm stretch, shown in a thought bubble with a countdown bar. Teabing does the stretch with you.
- **A cast of seven rigatoni:** Teabing, Chef Rigo, Shades, Dapper, DJ Spinach, Pierre and Queen Beet. Each one knows the three stretches plus two moves of their own, like a wave, finger guns, a bow or a twirl.
- **Character sheet:** rename your rigatoni and change the pasta color, face, accessory (chef hat, sunglasses, bow tie, beret, headphones, crown), and arm and leg color. "Surprise me" picks a random look.
- **A slouch you can see:** in the dashboard, he leans more as the countdown runs down.
- **Daily tally** of the stretches you finished.
- **The timer is saved.** Closing the window, reopening the app or switching views picks up where it left off.

### Extra features in the Claude desktop app

When the page runs as an installed Claude artifact app, it uses the artifact runtime's `desktop` capability:

- **Floating mode:** a tiny transparent, always-on-top widget with just the rigatoni and a small countdown. It stays visible on every desktop space. Drag it anywhere and it remembers where you put it. When a stretch is due, the window grows to fit the thought bubble. Double-click it to get back to the dashboard.
- **Menu bar timer:** the minutes left in the macOS menu bar (or the Windows system tray), with Pause, Stretch now and float/dashboard actions.
- **A Dock icon** drawn in your rigatoni's colors.

In a regular browser, these features turn themselves off and the page works as a normal web timer.

## How it's built

It's one self-contained `index.html` with no build step and no dependencies:

- **Characters:** drawn in inline SVG from code, so color, face, accessory and limbs are parameters. A front view is used for most poses and a side view for the chin tuck and the walk.
- **Animation:** every pose is a CSS keyframe animation. Arm movements animate the SVG path `d` property. Animations turn off under `prefers-reduced-motion`.
- **Timer:** based on timestamps, and saved to `localStorage` so it survives reloads and window changes.
- **Fonts:** Lilita One and Nunito from Google Fonts.
- **Desktop integration:** `claude.use("desktop")`, feature-detected so it fails quietly anywhere else.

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
