# 🍳 Recipe Dashboard & Smart Grocery Planner

**🌐 Live App:** [https://isuckatdeving.github.io/tube-to-table/](https://isuckatdeving.github.io/tube-to-table/)

A single-page, local-first, mobile-friendly interactive dashboard for managing recipes, planning weekly meals, matching pantry ingredients, and generating smart combined grocery lists — powered by **IndexedDB (Dexie.js)** and **Google Gemini AI**.

---

## 🔒 100% Free, Private & Ad-Free

Unlike bloated recipe and grocery apps packed with paywalls, pop-up ads, forced logins, and user tracking, this app runs completely free right in your browser:

- **No ads, no subscriptions, no accounts** — open the link and start using it immediately.
- **Zero tracking or third-party servers** — all recipes, grocery lists, pantry selections, and settings stay privately on your device in local IndexedDB.
- **Bring Your Own Key (optional)** — AI recipe importing uses your own Google Gemini API key, stored locally on your device and sent only directly to Google's API.

---

## 🚀 Quick Start

1. **Open the Dashboard:**
   * Launch the live app at **[https://isuckatdeving.github.io/tube-to-table/](https://isuckatdeving.github.io/tube-to-table/)** (or open [index.html](index.html) locally in any modern browser).
   * On first launch, **17 starter recipes** are automatically seeded into your browser's local IndexedDB database.

2. **Add New Recipes (In-App with Gemini AI):**
   * Click **⚙️ Settings** to add your Google Gemini API key and pick a model (stored locally in IndexedDB).
   * Click **➕ Add Recipe** to import recipes directly from a **YouTube / Shorts URL**, **Pinterest Pin (`pinterest.com` / `pin.it`)**, **recipe webpage URL**, or **pasted recipe text** — no build step required.

3. **Back Up or Transfer Your Data:**
   * Open **⚙️ Settings → IndexedDB Data Management** to export a timestamped JSON backup (`Recipes-Backup-YYYY-MM-DD.json`) or restore a previous backup on another device/browser.

---

## 📱 Install as an App on Your Phone

You can install the dashboard straight to your Home Screen so it launches **full-screen with its own app icon** — no app store required:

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

### 🤖 Gemini AI Recipe Importer & Management
- **Multi-Source URL Extraction:** Paste a YouTube video or Short (analyzes video frames & audio), Pinterest pin, or web recipe link. Automatically detects thumbnails and source badges (`▶ Watch`, `📌 View Pin`, `🔗 Recipe`).
- **Paste Text Mode:** Paste raw ingredients, captions, or recipes from TikTok, Instagram, or any site with an optional dish title.
- **Re-analyze & Delete Cards:** Click **🔄 Re-analyze** on any recipe card to re-extract measurements using another Gemini model or additional creator notes, or **🗑️** to remove a recipe from local storage.
- **Configurable AI Settings:** Choose between `gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-2.5-pro`, or a custom model ID, with **↻ Fetch Available Models** and **⚡ Test API Connection** built into the Settings modal.

### 💾 Local-First IndexedDB Storage & Backups
- **Zero-Backend Persistence (Dexie.js):** Recipes, selected meals, weekly plans, batch multipliers, checked grocery items, pantry selections, theme, and API settings are saved automatically in your browser's IndexedDB (`RecipePlannerDB`).
- **One-Click Backup & Restore:** Export everything to JSON, restore from a JSON backup, **↺ Restore Starter 17** recipes at any time, or **🗑 Wipe Recipes** (while keeping your API key and settings intact).

### 🍳 Three Integrated Views
- **📋 Recipes & Shopping List:** Browse, search, select, and scale recipes alongside a live, sticky grocery sidebar (or mobile slide-up drawer).
- **🧊 Pantry — What Can I Cook?:** Search and filter ingredients by category, tap what you already have at home, and rank recipes by match percentage using **Best Match** or **Must Have All** modes. Includes a **Hide Pantry** toggle in the Shopping List so you don't buy items you already own.
- **🍳 Cook This Week:** Tap **🍳 + Week** on any recipe card to build your weekly meal plan. Adding, removing, or clearing weekly recipes automatically syncs with your Shopping List.

### 🛒 Smart Grocery Aggregation, Checklist & Printing
- **Batch Multipliers (`1x`, `2x`, etc.):** Scale any selected recipe up for meal prep.
- **Smart Numerical Quantity Aggregation:**
  - Combines identical ingredients across all selected recipes.
  - **Whole items & fractions:** Adds whole and fractional counts and shows how many to buy (e.g., $1\frac{1}{2}$ onions $\rightarrow$ **$1\frac{1}{2}$ (buy 2)**).
  - **Automatic Unit Conversions:** Consolidates weights (`g`, `kg`, `oz`, `lb`), volumes (`tsp`, `tbsp`, `cup`), garlic cloves, and countable units cleanly.
- **Aisle Categorization:**
  - 🥦 Produce & Citrus
  - 🥩 Meat, Poultry & Seafood
  - 🥛 Dairy & Eggs
  - 🍞 Bakery, Bread & Wraps
  - 🧂 Pantry, Grains & Seasoning
  - 📦 Other Essentials
- **In-Store Grocery Checklist Controls:**
  - Interactive checkboxes that sort checked items to the bottom as you shop.
  - **Hide Checked / Show Checked** toggle to focus only on remaining items, plus **Reset** to clear checkmarks.
- **🖨️ Selectable Print Styles (Classic 2-Column & Cursive Checklist):**
  - Click **🖨️ Print ▾** to choose between the **Classic 2-Column** ink-saving aisle sheet (with dotted leaders, date, and recipe summary) or the **Cursive Checklist** (a simple single-column handwritten-style checkbox list).
  - Includes an **Include checked-off items** toggle and remembers your preferred print style in IndexedDB.
- **1-Click 📋 Copy to Clipboard:**
  - Exports a clean, formatted shopping list with `[ ]` checkboxes and recipe credits ready to paste into Apple Notes, Google Keep, or a text message.

### 🎨 UI & Mobile Experience
- **Default Dark Mode + Light Mode Toggle:** Modern dark theme by default with a 1-click theme switcher saved in IndexedDB.
- **Independent Expand / Collapse:** Tap **▾ Show Ingredients** on any card, or use the header **▾ Expand** / **▴ Collapse** and **✓ All** / **✕ Clear** controls.
- **Live Search & Filter:** Instant filtering by recipe title or ingredient (e.g., typing "chicken" or "onion").
- **Mobile & Standalone App Optimized (iPhone & Android):** Floating shopping bar, smooth slide-up grocery drawer, safe-area viewport support, dynamic PNG app icons, and an inline Web App Manifest (`display: standalone`) for full-screen Home Screen installation.
