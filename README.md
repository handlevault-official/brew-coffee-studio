# HandleVault Brew & Coffee Studio

A 100% static, zero-server coffee & meryenda web app built into a single clean `index.html`—no backend, no service workers, and no external tracking widgets.

## Core Sections

1. **Coffee Library** — Browse and filter 12 coffee drinks by preparation style (`Hot Classics`, `Milk & Espresso`, `Iced & Cold`) and work mood (`Deep Work`, `Client Call`, `Creative Reset`, `Late Grind`), with tasting notes, milk/strength profiles, and 1-click pairing or caffeine logging.
2. **Brew & Ratio Calculator** — Calculate exact coffee grounds (`g` and approximate `tbsp`), water (`ml` and `fl oz`), estimated caffeine, and work-sprint pacing tips across servings, cup sizes, brew strengths (`1:18`, `1:16`, `1:14`), and brew methods.
3. **Brew Library** — Step-by-step home recipes for Pour-Over, French Press, Moka Pot, Cold Brew, and Quick Cafe-Style Brew, with 1-click loading into the calculator.
4. **Meryenda Pairings** — Filterable Filipino & desk-friendly snacks (`Pinoy Classic`, `Savory Bite`, `Sweet Treat`, `Light Snack`) paired with an **Unhealthy / Heavy Pairings to Watch Out For** contrast guide and lighter swaps.
5. **Caffeine Tracker** — `localStorage`-persisted daily cup & milligram log with auto daily rollover, sleep-cutoff selector, and late-day/jitter reminders.
6. **Healthy Coffee Tips** — Practical habits covering morning hydration, protein pairing, caffeine cutoffs, low-sugar flavoring, and rest reminders.
7. **Ko-fi Tip Companion** — Non-intrusive $1 Tip Jar linking to [ko-fi.com/handlevaultofficial](https://ko-fi.com/handlevaultofficial) and [ko-fi.com/handlevaultofficial/shop](https://ko-fi.com/handlevaultofficial/shop), paired with a 1-click **Copy Brew & Meryenda Note** builder.

## Theme & Styling

- **Default Theme:** Cute Red & Yellow-Green Power (`#FFF0F3` -> `#E9F8D2` light mode; `#1C0F13` dark mode) with persistent Light / Dark toggle saved in `localStorage`.
- **Typography:** Google Fonts **DM Serif Display** & **DM Sans** with `tabular-nums` alignment for measurements.
- **Print Ready:** Includes `@media print` rules for clean recipe/ratio printouts.

## Quick Start

### Option 1: Open directly
Open `index.html` directly in any modern browser. Everything runs client-side with zero server requirements.

### Option 2: Local static server via Bash
```bash
chmod +x serve.sh
./serve.sh        # Serves on http://localhost:3000 (or pass a port: ./serve.sh 8080)
```

### Option 3: Vite dev & production build
```bash
npm install
npm run dev       # Starts local Vite server on port 3000
npm run build     # Outputs static bundle to dist/
```

## Repository Structure

```text
.
├── index.html      # Complete single-file static application
├── serve.sh        # Bash helper to preview locally on static HTTP
├── LICENSE         # MIT License
├── README.md       # Project documentation
├── .nojekyll       # Ensures clean static serving on GitHub Pages
├── .gitignore      # Standard Node / build / env ignores
├── package.json    # Optional Vite build & TypeScript check scripts
└── vite.config.ts  # Vite static build configuration
```

## Support

- Tip Jar: [https://ko-fi.com/handlevaultofficial](https://ko-fi.com/handlevaultofficial)
- Shop: [https://ko-fi.com/handlevaultofficial/shop](https://ko-fi.com/handlevaultofficial/shop)

## License

Released under the [MIT License](LICENSE).
