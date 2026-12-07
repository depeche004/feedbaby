# Feeding Your Baby Day by Day — Pantry Companion

A mobile-first web app that matches weaning recipes to the ingredients you already have. Tap what's in your kitchen and recipes are ranked by how close you are to cooking them.

**Live site:** https://depeche004.github.io/feedbaby/

## Features
- **Pantry matcher:** tap ingredients, no quantities needed. Recipes show "Ready to cook" or what you're missing. Water and baby's usual milk are always assumed.
- **Baby profile:** enter a date of birth to filter recipes by weaning stage automatically.
- **Filters:** stage, meal type, allergen exclusions (including celery), pork-free, halal-friendly (also excludes alcohol), freezer-friendly, saved recipes.
- **Use-soon stars:** star a pantry item and recipes that use it rank higher among equally cookable recipes.
- **Safety and label check** on every recipe: choking-risk cuts, honey, added sugar, salt-free stock, labels to check, and alcohol-based vanilla.
- **Recipe view:** 0.5× / 1× / 2× / 3× batch scaler and an ingredient checklist.
- **Cook mode:** one step per screen, screen stays awake, one-tap timers.
- **Shopping list:** add missing ingredients from any recipe.
- **Weekly plan:** add recipes to days of the week and build one shopping list of what is missing.
- **Allergen introduction log and foods tried:** record when each allergen was first tried and note any reaction.
- **Metric / US units**, **light / dark / auto theme** and an adjustable **text size**.
- **Backup and restore:** export your data to a file and import it on another device. A reminder shows when the last backup is over 30 days old.
- **Report an issue** link on every recipe, plus built-in How to use, Privacy and Terms.
- **Works offline** as an installable app (PWA). No accounts, no tracking; everything is stored in your browser.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app, including the recipe data |
| `sw.js` | Service worker (offline support) |
| `manifest.webmanifest`, `icon-*.png` | Install-to-home-screen support |
| `AUDIT.md` | Data checks done so far and what still needs verifying |

## Install on your phone
- **iPhone/iPad (Safari):** Share → Add to Home Screen
- **Android (Chrome):** ⋮ → Install app

## Source and copyright
Recipes and weaning guidance are adapted from ***Feeding Your Baby Day by Day: From First Tastes to Family Meals*** by **Fiona Wilcock** (DK Publishing).

- All recipe content remains the property of its author and publisher.
- This is an **unofficial personal project**. It is not affiliated with, authorised by, or endorsed by the author or publisher.
- If you like these recipes, please **buy the book**.
- If you are the rights holder and would like content changed or removed, please open an issue or contact the repository owner and it will be taken down promptly.

The app code (everything except the recipe content) was created by **Hafizul Aniq** ([@depeche004](https://github.com/depeche004)).

## Safety
This is a personal kitchen tool, not medical advice. Allergen and pork tags are entered by hand and may be incomplete, so always check ingredient labels. Test food temperature on the inside of your wrist, never add salt or honey for babies under 12 months, and talk to your pediatrician about readiness and allergens.
