# stash.

**Know what's safe to spend today, with your bills and savings already covered.**

stash. is a tiny, doodle-styled money app that answers one question:

> *How much can I spend today while keeping my upcoming bills and savings covered?*

No sign-up, no bank login, no app store. It's a single web page you can install on your phone's home screen. Your data stays on your device.

---

## What it solves

| Problem | What stash. does |
|---|---|
| **"My bank balance makes me feel richer than I am."** | A *reality check* subtracts unpaid bills and savings that haven't been moved yet from your balance, and shows what's actually free. |
| **"I run short before payday."** | Works in **payday-to-payday cycles** and gives a daily *safe to spend* number that updates every time you spend. |
| **"I don't know where my money went."** | One-tap logging, a "where it went" breakdown, and **balance checks** that catch spends you forgot to log. |
| **"I save whatever's left, but nothing's left."** | Savings come out **first**. Planned savings and money **actually put aside** are shown separately. |
| **"One expensive day ruins my budget."** | After an expensive day you pick how to bounce back: spread it out, take a no-spend day, or use savings this once. |
| **"Tracking expenses feels like homework."** | Type the amount, tap a category sticker, done. Frequent spends become one-tap chips. You can skip logging and just update your balance now and then. |

Two rules it sticks to:

- **Planned savings aren't actual savings.** The piggy bank only fills up with money you've really moved.
- **An income shortfall isn't a budgeting failure.** If bills are bigger than pay, stash. explains the gap instead of showing a daily limit that can't work.

## Features

- Daily *safe to spend* number until your next payday
- Reality check: bank balance − bills still to pay − savings not yet moved
- "Heads up" nudges: confirm payday income, overdue bills, savings not yet moved, days with nothing logged, old balance checks
- Bounce-back options after overspending
- Keypad logging with category stickers, Today/Yesterday, and frequent-spend chips
- Undo for adds and deletes
- Light and dark mode (doodle switch, top right)
- Installable as an app (PWA) that works offline
- ₹ / $ / € / £

## Run it locally

It's plain HTML with no build step:

```bash
# any static server works
python3 -m http.server 8000
# then open http://localhost:8000
```

(Opening `index.html` directly also works. Installing as an app and offline mode need `http://localhost` or `https://`.)

## Deploy free with GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute your app is live at `https://<your-username>.github.io/<repo-name>/`.

All paths are relative, so it works from a sub-folder like `/stash/`.

## Install on your phone

- **Android (Chrome):** open the link and tap **Add to home screen** (the button appears in the app, or use the ⋮ menu).
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

It opens full-screen with its own icon and works offline.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: markup, styles and logic |
| `manifest.webmanifest` | App name, icons and colours for installing |
| `sw.js` | Service worker for offline support |
| `icon-*.png`, `apple-touch-icon.png` | App icons |
| `vercel.json` | Optional headers if you deploy to Vercel instead |

## Your data

Everything is stored in your browser's `localStorage` on your device. Nothing is sent to a server. Clearing site data or switching phones starts fresh. *(Cloud sync and backup are on the roadmap.)*

## Roadmap

- **Can I afford this?** Preview a purchase's effect on the coming days
- **Sinking funds** for annual subscriptions, gifts, repairs and trips
- **Flexible weekly budgets** (more for weekends, less on weekdays)
- Backup / restore and cross-device sync
- Bank sync through India's Account Aggregator framework (requires a licensed FIU partner)
