<p align="center"><img src="images/icon.png" width="160" alt="Purr app icon"></p>

<h1 align="center">Purr</h1>

<p align="center"><img src="images/states.png" width="720" alt="The five cat states: working, done, idle, needs you, offline"></p>

A little pixel cat in your Mac menu bar or Windows system tray that shows what the Claude desktop app is doing (Chat and Cowork). On Mac it can watch the **Gemini** app too, with a second, blue cat.

**Mac: [Download Purr.zip](https://github.com/fyj-creator/Purr/releases/latest/download/Purr.zip)** · Apple Silicon Mac (M1 or newer), macOS 13 or later.

**Windows (new, beta): [Download Purr-Windows.zip](https://github.com/fyj-creator/Purr/releases/latest/download/Purr-Windows.zip)** · Windows 10 or 11. See [Windows](#windows).

You also need the Claude desktop app.

## What the cat means

| | Cat | Meaning |
|---|---|---|
| <img src="images/working.png" width="72" alt="working"> | **Yellow, walking** | Claude is working (with a short status and timer) |
| <img src="images/done.png" width="72" alt="done"> | **Green with a heart** | Claude just finished (shown for 10 seconds) |
| <img src="images/idle.png" width="72" alt="idle"> | **Soft pink** | Claude is open and idle |
| <img src="images/needs.png" width="72" alt="needs"> | **Red** | Claude is waiting for your permission |
| <img src="images/offline.png" width="72" alt="offline"> | **Faint, asleep** | Claude is closed, or Purr has no access yet |

Click the cat to open its panel: a starry night scene, what Claude is doing right now, today's stats and recent steps.

## Gemini too (Mac)

<img src="images/gemini.png" width="72" alt="Gemini's blue cat" align="right">

If you also use the **Gemini** Mac app, Purr shows a second cat for it, right next to Claude's. Gemini's cat is **blue** when idle and uses the same colours as Claude's when it works (yellow) or finishes (green with a heart). It only appears while the Gemini app is open.

The panel then shows Claude on the left and Gemini on the right, and the recent list marks each step with "Claude" or "Gemini". Don't want it? Click the cat → **⚙︎** → turn off **Watch the Gemini app too**.

Purr checks only Gemini's Send/Stop button, so watching Gemini costs almost nothing.

## How to open (Mac)

Prefer a one-page printable guide? Get the **[How to open PDF](Purr-How-to-open.pdf)**.

### 1. Unzip and move it

Double-click **Purr.zip**, then drag **Purr** into your **Applications** folder.

### 2. Open it the first time

Purr isn't from the App Store, so your Mac asks you to confirm it once.

1. Double-click **Purr** in Applications. A warning says it can't be verified. Click **Done**, not "Move to Trash".
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Next to "Purr was blocked…", click **Open Anyway**, then **Open Anyway** again. Enter your password or use Touch ID.

On macOS 13 or 14 you can instead right-click Purr → **Open** → **Open**. You only do this once.

### 3. Let Purr see Claude

When asked, click **Open System Settings**. Otherwise go to **System Settings → Privacy & Security → Accessibility** and turn on **Purr**. Then click the cat in the menu bar once.

Purr reads the Claude window the way a screen reader does. It never clicks, types or sends anything, and nothing leaves your Mac.

### 4. Find the cat

Look at the top-right of your screen. Use the **⚙︎** button in the panel to turn on **Open at login**, notifications, or sounds: a chime when Claude finishes and a meow when it needs you.

## Updating

Click the cat, then the **↻** button at the bottom of the panel (or **⚙︎** → **Check for updates…**). If a newer version exists, press **Install**. Purr downloads it, checks it, replaces itself and reopens.

## Windows

Purr for Windows is new. It works the same way, but the cat lives in the system tray next to the clock.

1. Download **Purr-Windows.zip**, right-click it and choose **Extract All…**, then double-click **Purr.exe**.
2. If Windows says **"Windows protected your PC"**, click **More info**, then **Run anyway**. Purr isn't from the Microsoft Store, so Windows asks once.
3. Purr installs itself (to your user folder, no admin needed), adds itself to the Start menu and starts with Windows. You can delete the download afterwards.
4. Find the cat next to the clock. If it isn't there, click the **^** arrow and drag the cat onto the taskbar.

Click the cat for the panel. Right-click it (or use the gear in the panel) for notifications, sounds, **Open at login**, **Check for updates…**, **Copy debug info** and **Uninstall Purr…**. Updates work the same as on Mac: press **↻** in the panel.

Something not right, like the cat not turning yellow or red? Right-click the cat → **Copy debug info** and send it to us; it lists what Purr could read from the Claude window.

## Troubleshooting

- **Can't see the cat?** Your menu bar may be full; on MacBooks with a notch, extra icons get hidden. Hold **⌘** and drag other icons to make room, or turn off "Show status text in menu bar" in ⚙︎.
- **Cat stays faint?** Make sure Claude is open. Then check Accessibility: if Purr is on but still faint, remove it with **–**, add it again with **+**, and reopen Purr.
- **Quit or remove:** click the cat → ⚙︎ → **Quit Purr**. To remove it, quit it and drag Purr from Applications to the Trash.
- **Your data:** stats and recent steps stay on your Mac only, and reset every day at midnight.

## Credits

The meow that plays when Claude needs you is adapted from ["Meow normalized.opus"](https://commons.wikimedia.org/wiki/File:Meow_normalized.opus) on Wikimedia Commons (original recording "Meow.ogg" uploaded by Dcrosby at English Wikipedia, normalised version by Okterakt), licensed under [Creative Commons Attribution-ShareAlike 3.0 Unported](https://creativecommons.org/licenses/by-sa/3.0/). Changes: background noise removed, trimmed, faded and volume-adjusted. The adapted sound inside the app (`needs_you.wav`) is shared under the same licence.

The sound that plays when Claude finishes is "New Notification 07" by Universfield, from [Pixabay](https://pixabay.com/sound-effects/search/notification/), trimmed and volume-adjusted, used under the Pixabay Content License. It is not covered by the Creative Commons licence above and may not be redistributed on its own.

Purr is an independent hobby project. It is not made or endorsed by Anthropic.
