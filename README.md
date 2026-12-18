# Sourdough Bake Log

A small web app for dialling in a sourdough loaf. You log each bake's settings and how it turned out, then change one setting at a time and compare.

## What it does

- **New bake:** ingredients (flour, water, starter, salt, vital wheat gluten), with hydration, starter % and salt % worked out for you. Also the process times (autolyse, mixing at power 2 and power 4, coil fold, bulk fermentation, cold proof) and the oven settings (preheat, bake temperature, covered and uncovered time).
- **Results:** final baked weight, water loss, and 1–10 scores for crust colour, cut crumb and taste, plus notes.
- **Changes since last bake:** any setting you change from the last bake turns gold.
- **History:** your best bake, a chart of overall scores, and each bake with what changed from the one before.
- **Timer:** a step-by-step bake-day countdown with alarms, from autolyse to cooling. "Log this bake" fills in the real times.
- **Photos** (Claude version only): saved to your Google Drive in a *Sourdough bakes* folder.

## Two ways to run it

| | Claude version | This GitHub copy |
|---|---|---|
| Where it runs | Your Claude account (claude.ai or the Claude app) | GitHub Pages, or opening `index.html` |
| Where bakes are saved | Your Claude account, on every device | In that browser, on that device only |
| Photos | Saved to Google Drive | Not available |
| Timer, maths, history | Yes | Yes |

The GitHub copy keeps its bakes in the browser's storage. If you clear that browser's data, its bakes are gone, and it doesn't share bakes with the Claude version.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `manifest.json`, `icon-192.png`, `icon-512.png`: let Android install it as an app ("Add to Home screen")
- `Change log.txt`: what changed and when

Based on the Keep It Simple (KIS) sourdough recipe by Jim Challenger, Challenger Breadware.
