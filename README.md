# 🍳 Recipe Dashboard & Smart Grocery Planner

**🌐 Live App:** [https://isuckatdeving.github.io/tube-to-table/](https://isuckatdeving.github.io/tube-to-table/)

A lightweight, single-file, local-first, mobile-friendly dashboard for managing recipes, planning weekly meals, matching pantry ingredients, printing checklists, and sending clean grocery prompts to Amazon Rufus — powered by **IndexedDB (Dexie.js)** and **Google Gemini AI**.

---

## 🔒 100% Free, Private & Ad-Free

Unlike bloated recipe and grocery apps packed with paywalls, pop-up ads, forced logins, and user tracking, this app runs completely free right in your browser:

- **No ads, no subscriptions, no accounts** — open the link and start building your own recipe library immediately.
- **Clean empty-skeleton start** — zero hard-coded starter recipes baked into the file; import your own recipes via Gemini AI or restore your personal JSON backup in Settings.
- **Zero tracking or third-party servers** — all recipes, grocery lists, pantry selections, and settings stay privately on your device in local IndexedDB.
- **Bring Your Own Key (optional)** — AI recipe importing uses your own Google Gemini API key, stored locally in IndexedDB and sent only directly to Google's Gemini API.

---

## 🚀 Quick Start

1. **Open the Dashboard:**
   * Launch the live app at **[https://isuckatdeving.github.io/tube-to-table/](https://isuckatdeving.github.io/tube-to-table/)** (or open [index.html](index.html) locally in any modern browser).
   * Starts clean with an empty local recipe database ready for your recipes.

2. **Add Recipes with Gemini AI:**
   * Click **⚙️ Settings** to add your Google Gemini API key, fetch available models for your key, and test the connection.
   * Click **➕ Add Recipe** to import recipes directly from a **YouTube / Shorts URL**, **Pinterest Pin (`pinterest.com` / `pin.it`)**, **recipe webpage URL**, or **pasted recipe text** — no build step required.

3. **Back Up, Restore & Normalize Your Data:**
   * Open **⚙️ Settings → IndexedDB Data Management** to export a timestamped JSON backup (`Recipes-Backup-YYYY-MM-DD.json`, including your recipes and settings), restore a backup on another device, or run **✨ Normalize Recipes** to standardize naming, keys, units, and aisles across all saved recipes.

---

## 📱 Install as an App on Your Phone

Install the dashboard straight to your Home Screen so it launches **full-screen with its own app icon** — no app store required:

- **Android (Chrome):**
  1. Open [https://isuckatdeving.github.io/tube-to-table/](https://isuckatdeving.github.io/tube-to-table/) in **Chrome**.
  2. Tap the **`⋮`** menu in the top-right corner.
  3. Tap **Add to Home screen** (or **Install app**) → **Add**.
- **iPhone / iPad (Safari):**
  1. Open [https://isuckatdeving.github.io/tube-to-table/](https://isuckatdeving.github.io/tube-to-table/) in **Safari**.
  2. Tap the **Share** button (square with an up arrow).
  3. Scroll down and tap **Add to Home Screen** → **Add**.

---

## ✨ Features

### 🤖 Gemini AI Recipe Importer & Cross-Model Consistency
- **Multi-Source Extraction:** Paste a YouTube video or Short (analyzes video frames & audio), Pinterest pin, or web recipe link (uses `url_context` + `google_search` with automatic fallback), or switch to **📝 Paste Text** for TikTok, Instagram, or custom notes.
- **Seamless Free-Model Swapping:** Automatically adapts `thinkingConfig`, `temperature`, `maxOutputTokens`, `responseSchema`, and web tools across `gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-2.5-pro`, `gemini-3*`, `gemini-2.0-flash`, and text-only `gemma-3` models, with **↻ Fetch Available Models** (cached locally) and **⚡ Test API Connection**.
- **Deterministic Ingredient Normalization:** Every imported recipe passes through a shared client-side normalizer that standardizes grocery names, ASCII keys, units (including `ml`/`l` and butter sticks), and aisle categories — keeping ingredients consistent even when switching between different free models.
- **Re-analyze & Delete Cards:** Click **🔄 Re-analyze** on any recipe card to re-extract measurements with another model or extra notes, or **🗑️** to delete a recipe locally.

### 🛍️ Send to Amazon (Rufus AI Prompt)
- **Storefront Selector:** Target **Amazon Fresh**, **Whole Foods**, or **Amazon.com**.
- **Smart Grocery Cleanup:** Automatically drops non-grocery items (water, ice), merges duplicate entries, converts garlic cloves to bulbs/heads, strips prep adjectives, and keeps quantities only where helpful for shopping (meats/seafood weights & cans, bulk produce, countable produce, and eggs) while dropping recipe-level `tsp`/`tbsp` measurements for spices, herbs, oils, and condiments.
- **Quick Filters:** Toggle **Smart grocery list**, **Skip kitchen basics (salt, pepper, oils)**, **Skip spices & dried seasonings**, **Skip items already in my Pantry**, and **Include checked-off items**, with a live item counter and editable prompt preview.
- **1-Click Send:** Tap **🛍️ Copy & Open Amazon** (or **📋 Copy Only**) and paste directly into Amazon Rufus to add your list to your cart.

### 🍳 Three Integrated Views
- **📋 Recipes & Shopping List:** Browse, search, select, and scale recipes alongside a unified responsive shopping panel (sticky sidebar on desktop, slide-up drawer on mobile).
- **🧊 Pantry — What Can I Cook?:** Search and filter standardized ingredients by category, tap what you already have at home, and rank recipes by match percentage using **Best Match** or **Must Have All** modes. Includes a **Hide Pantry** toggle in the Shopping List.
- **🍳 Cook This Week:** Tap **🍳 + Week** on any recipe card to build your weekly meal plan, synced automatically with your Shopping List, with a quick **🛒 View Shopping List** jump button.

### 🛒 Smart Grocery Aggregation, Checklist & Printing
- **Batch Multipliers (`1x`–`10x`):** Scale any selected recipe up for meal prep.
- **Canonical Quantity Aggregation:**
  - Combines identical ingredients into a single row across recipes without splitting across aisles or unit families.
  - **Whole items & fractions:** Adds whole and fractional counts and shows how many to buy (e.g., 1 ½ onions → **1 ½ (buy 2)**).
  - **Automatic Unit Conversions:** Consolidates weights (`g`, `kg`, `oz`, `lb`), volumes (`tsp`, `tbsp`, `cup`, `ml`, `l`), garlic cloves, and packaged units (`can`, `packet`, `bunch`, etc.).
- **Aisle Categorization:**
  - 🥦 Produce & Citrus
  - 🥩 Meat, Poultry & Seafood
  - 🥛 Dairy & Eggs
  - 🍞 Bakery, Bread & Wraps
  - 🧂 Pantry, Grains & Seasoning
- **In-Store Checklist & Export:**
  - Interactive checkboxes (keyboard & touch accessible) that sort checked items to the bottom, plus **Hide Checked / Show Checked** and **Reset**.
  - **🖨️ Selectable Print Styles:** Choose between **Classic 2-Column** (ink-saving aisle sheet with dotted leaders) or **Cursive Checklist** (single-column handwritten-style checkboxes), with an option to include checked items.
  - **📋 Copy to Clipboard:** Exports a clean `[ ]` checklist ready for Apple Notes, Google Keep, or text messages.

### 💾 Local-First Storage & Runtime Dependencies
- **Dexie.js / IndexedDB (`RecipePlannerDB`):** Persists all recipes, weekly plans, batch multipliers, checked items, pantry selections, theme, print style, Amazon preferences, cached model list, and Gemini settings locally on your device.
- **Single-File Architecture:** Entire app lives in [index.html](index.html) with lightweight CDN runtime links for Dexie.js (`unpkg.com`) and Google Fonts (`Plus Jakarta Sans` & `Caveat`).
