# Half Marathon Plan — installable web app

A 3-tab PWA (16-Week Plan / Daily Breakdown / Training Paces) for a 1:40 half
marathon goal. Works fully offline once installed. No backend — just static
files.

## Files
- `index.html` — the app (all data is inline, no API calls)
- `manifest.json` — makes it installable ("Add to Home Screen" becomes a real app icon)
- `sw.js` — service worker, caches everything for offline use
- `icons/` — app icons (180/192/512px)

## What's needed to finish this

This project is complete and ready to deploy — it just needs to be hosted at
a real HTTPS URL (iOS Safari won't install a PWA from a local file). Ask
Claude Code to:

1. Deploy this folder as a static site — GitHub Pages is a good default
   (free, permanent, no ongoing cost). Netlify or Vercel work too if you
   already have an account with one of those.
2. Confirm the live URL loads correctly and the service worker registers
   (check browser console for errors).
3. Give you the final URL to open in Safari on your iPhone, where you can
   use Share → Add to Home Screen as normal.

Suggested prompt to give Claude Code once you're in this folder:

> Deploy this static site to GitHub Pages using my GitHub account, and give
> me the live URL when it's done.

If you'd rather use a different host, or want the plan's data edited first
(mileage, dates, paces), just ask Claude Code to change `index.html` — the
data for each tab is defined near the top of the generating logic and easy
to find by searching for "Week 1" or similar.
