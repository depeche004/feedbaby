# Feeding Your Baby Day by Day — Kitchen & Pantry Companion

A warm, mobile-first Progressive Web App (PWA) adapted from **Fiona Wilcock's** *Feeding Your Baby Day by Day: From First Tastes to Family Meals* (DK Publishing). Designed as a practical personal kitchen assistant that matches recipes against the ingredients currently in your pantry without requiring you to measure what you already have on hand.

Created & developed by **Hafizul Aniq** ([GitHub: @depeche004](https://github.com/depeche004)).

---

## Features

- **Item-Only Pantry Matcher ("What's in your kitchen right now?")**
  - Select ingredients you have on hand across *Vegetables & Fruit*, *Proteins & Dairy*, *Grains, Pasta & Baking*, and *Oils, Herbs & Pantry* without needing to input quantities.
  - Automatically ranks recipes by match percentage (`Ready to Cook 100%` or `Missing 1 item` with the exact missing item highlighted).
- **Exact Scaled Recipe Measurements**
  - Displays exact Imperial and Metric measurements from the book, with a **0.5× / 1× / 2× / 3×** batch scaler for meal prep and freezing.
- **Practical Dietary & Stage Filters**
  - **Pork-Free Only** filter enabled by default.
  - **Weaning Stage Filter**: Stage 1 (Up to 7 months), Stage 2 (7–9 months), and Stage 3 (9–12 months).
  - **Meal Type Filter**: Purées & Blends, Breakfast, Dips & Finger Foods, Mains, and Desserts.
  - **Allergen Exclusions**: One-tap exclusion for Dairy, Egg, Fish, Gluten, Nuts, Soy, and Sesame.
  - **Freezer-Friendly** filter and **Saved Favorites**.
- **Hands-Free Cook Mode & Kitchen Timer**
  - Enlarged typography for messy-hands kitchen reading, tap-to-check ingredients, and a built-in countdown timer with a gentle audio chime.
- **Mobile-Ready Progressive Web App (PWA)**
  - Single-file architecture (`index.html`) with inline Web App Manifest, Service Worker caching, iOS safe-area insets, persistent `localStorage` state, and a sticky mobile bottom navigation bar.
- **Built-In Documentation**
  - Interactive **User Manual**, **Privacy Policy**, and **Terms of Use** drawers in the footer.

---

## Running as a Web App on Your Phone

1. **Host or Open `index.html`**:
   - Deploy `index.html` to GitHub Pages, Netlify, Vercel, or open it directly in your mobile browser.
2. **iOS / iPadOS (Safari)**:
   - Tap the **Share** icon at the bottom of the screen.
   - Scroll down and select **Add to Home Screen**.
3. **Android (Chrome)**:
   - Tap the **⋮ Menu** icon in the top-right corner.
   - Select **Add to Home screen** or **Install app**.

---

## Privacy & Credits

- **100% Offline & Private**: All pantry selections and saved recipes are stored locally in your browser's `localStorage`. Zero external analytics, cookies, or tracking servers are used.
- **Book & Recipe Attribution**: Adapted from *Feeding Your Baby Day by Day* by **Fiona Wilcock** (DK Publishing).
- **Developer**: **Hafizul Aniq** — [https://github.com/depeche004](https://github.com/depeche004)