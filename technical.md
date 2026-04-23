# Technical Documentation: Your.space

This document outlines the technical architecture, design patterns, folder structure, and data management strategy for the Your.space SvelteKit application.

## 1. System Architecture Overview

The application is built as a **Local-First Progressive Web App (PWA)** prioritizing privacy, offline availability, and performance.

- **Frontend Framework**: SvelteKit (Client-Side Rendering configured via `adapter-static` using a fallback page to allow pure offline capabilities).
- **Styling Engine**: TailwindCSS driven by CSS Variables to allow dynamic, runtime theme switching.
- **Local Storage Layer**: SQLite WebAssembly (WASM) backed by the Origin Private File System (OPFS), interfaced through Drizzle ORM.
- **AI Layer**: Client-side inference via WebLLM (if feasible/enabled) OR API calls executed securely from the client-side using a user-provided BYOK (Bring Your Own Key) stored in LocalStorage.
- **Gamification/Animation**: Native Svelte transition directives augmented by `canvas-confetti` for celebratory triggers.

---

## 2. Folder Structure

The repository relies on standard SvelteKit conventions but introduces structured domains for local database and AI abstractions.

```text
your.space/
├── src/
│   ├── app.html              # Base HTML template
│   ├── app.d.ts              # Global TypeScript declarations
│   ├── lib/                  # Internal libraries & abstractions
│   │   ├── components/       # Reusable Svelte UI components
│   │   │   ├── ui/           # Atoms (Buttons, Inputs, Checkboxes, Icons)
│   │   │   └── layout/       # Macros (Sidebar, TopNav, ModuleLayout)
│   │   ├── db/               # Local Database Layer
│   │   │   ├── schema.ts     # Drizzle schema definitions (tables)
│   │   │   └── client.ts     # sqlocal initialization and query client
│   │   ├── store/            # Svelte Runes / Stores for global UI state
│   │   │   ├── theme.svelte.ts     # Active color theme management
│   │   │   └── settings.svelte.ts  # Enabled modules & keys
│   │   ├── ai/               # Artificial Intelligence Abstractions
│   │   │   ├── provider.ts   # Interface for LLM clients (Gemini, WebLLM)
│   │   │   └── prompts.ts    # Context stringification and prompting logic
│   │   └── utils/            # Helper functions
│   │       ├── confetti.ts   # Logic to trigger canvas-confetti
│   │       └── dates.ts      # Routine/Date manipulation utilities
│   │
│   ├── routes/               # File-based routing (SvelteKit)
│   │   ├── +layout.svelte    # Global layout wrapper (Sidebar + Global Context)
│   │   ├── +page.svelte      # Root Redirect based on Settings (e.g., points to Planner)
│   │   │
│   │   ├── planner/          # Smart Calendar Module
│   │   │   └── +page.svelte  # Includes Daily Planner View and Task Grid
│   │   │
│   │   ├── meal-planner/     # Meal Planner Module
│   │   │   ├── +layout.svelte# Local sub-navigation (Planner, Recipes, Grocery, Inventory)
│   │   │   ├── +page.svelte  # General meal layout view
│   │   │   ├── recipes/      # Recipes sub-page
│   │   │   ├── grocery-list/ # Grocery List sub-page
│   │   │   └── inventory/    # Inventory Tracking sub-page
│   │   │
│   │   ├── goals/            # Active Pursuits & Goals Module
│   │   │   └── +page.svelte  # Main view with Progress bars & Reflection area
│   │   │
│   │   └── settings/         # App Settings & Preferences
│   │       └── +page.svelte  # Toggles for features, Theme controls, BYOK input
│   │
│   └── service-worker.ts     # (Optional overlay) Custom SW logic for PWA
│
├── static/                   # Public assets
│   ├── icons/                # PWA capability icons (512x512, etc.)
│   └── manifest.json         # Web App Manifest
│
├── drizzle/                  # Drizzle ORM migration files
├── svelte.config.js          # SvelteKit Configuration (setup adapter-static)
├── vite.config.ts            # Vite Setup (plugins: Tailwind, vite-plugin-pwa)
├── tailwind.config.ts        # Tailwind config mapping colors to CSS vars
└── package.json              # Project dependencies
```

---

## 3. Database Design (Drizzle ORM Draft)

Using Drizzle, defining schema for our Local SQLite database focuses on the MVP modules. All IDs will use UUIDs (or NanoIDs) to facilitate syncing in future versions if required.

### `tasks` table

- `id` (text, primary key)
- `title` (text, required)
- `description` (text)
- `date_assigned` (date, required)
- `status` (enum: 'pending', 'completed')
- `created_at`, `updated_at` (timestamp)

### `meal_inventory` table

- `id` (text, primary key)
- `item_name` (text, required)
- `quantity` (integer)
- `unit` (text)
- `expiration_date` (date)

### `preferences` table (Key-Value Store)

- `key` (text, primary key) - e.g., 'gemini_api_key', 'theme_primary_color', 'module_meal_enabled'
- `value` (text)

---

## 4. Animation & Transition Technical Strategy

To ensure fluid motion while keeping the bundle size small:

1.  **Routing Transitions**: SvelteKit's built in page transitions via `key` blocks inside `+layout.svelte`:
    ```svelte
    {#key $page.url.pathname}
    	<div in:fade={{ duration: 200 }} out:fade={{ duration: 200 }}>
    		<slot />
    	</div>
    {/key}
    ```
2.  **Task Check-Off Sequence**: Applying `svelte/animate` (`flip`) to list components ensuring uncompleted tasks smoothly slide up when an item is visually removed.
3.  **Celebrations**: Evaluating `$derived` state on the "Tasks" rune. When `pendingTasksForToday === 0` and `totalTasksForToday > 0`, dispatch an event to the global Layout to trigger `myConfetti({ particleCount: 100, spread: 70 })`.

---

## 5. Deployment & Build Mechanics

- **Adapter config**: `adapter-static` with standard Single Page App configuration matching Next.js/Vite PWA setups (`fallback: 'index.html'`). This means routing is strictly client-side—ideal for purely local environments utilizing local SQLite OPFS which requires browser APIs.
- **PWA**: The `Vite PWA Plugin` will generate a robust Service Worker on build utilizing workbox for zero-config caching of all static assets (`*.js`, `*.css`, `*.html`, `*.wasm`).
