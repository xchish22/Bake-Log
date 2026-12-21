# Sourdough Bake Log

**Version V1.11.0.** See `Change log.txt` for what changed in each version.

A small web app for dialling in a sourdough loaf. You log each bake's settings and how it turned out, then change one setting at a time and compare.

## What it does

- **Scale for more loaves:** set the number of loaves and the app shows the total amounts to weigh. Tap any amount to type what you actually weighed; the app works out the one-loaf recipe for you.
- **New bake:** ingredients (flour, water, starter, salt, vital wheat gluten), with hydration, starter % and salt % worked out for you. Also the process times (autolyse, mixing at power 2 and power 4, coil fold, bulk fermentation, cold proof) and the oven settings (preheat, bake temperature, covered and uncovered time).
- **Results:** final baked weight, water loss, and 1–10 scores for crust colour, cut crumb and taste, plus notes.
- **Changes since last bake:** any setting you change from the last bake turns gold.
- **History:** your best bake, a chart of overall scores, and each bake with what changed from the one before.
- **Timer:** a step-by-step bake-day countdown with alarms, from autolyse to cooling. "Log this bake" fills in the real times.
- **Photos:** in the Claude version they're saved to your Google Drive (*Sourdough bakes* folder). In the installed app they're saved on the phone.
- **Backup and restore** (installed app): saves all bakes and photos to one file, and restores them on any phone.
- **Works offline** once installed.

## Two ways to run it

| | Claude version | This GitHub copy |
|---|---|---|
| Where it runs | Your Claude account (claude.ai or the Claude app) | GitHub Pages, or opening `index.html` |
| Where bakes are saved | Your Claude account, on every device | In that browser, on that device only |
| Photos | Saved to Google Drive | Saved on the phone |
| Backup file | Not needed (saved in the cloud) | Yes, on the History tab |
| Works offline | No | Yes |
| Timer, maths, history | Yes | Yes |

The installed app keeps its bakes and photos on the phone. Save a backup file now and then (History tab), because clearing the browser's data or uninstalling the app erases them. It doesn't share bakes with the Claude version.

## Install on Android

Open the GitHub Pages link in **Chrome**, tap **⋮**, then **Install app**. Only Chrome can do a full install (the app appears in your app drawer); other browsers like Brave make a shortcut instead.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `manifest.json`, `icon-192.png`, `icon-512.png`: let Android install it as an app
- `sw.js`: lets the installed app open without internet, and picks up updates when online
- `Change log.txt`: what changed and when

Based on the Keep It Simple (KIS) sourdough recipe by Jim Challenger, Challenger Breadware.
