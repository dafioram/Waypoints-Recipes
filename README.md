# Waypoints Recipes

A GitHub Pages site that's a personal, growing collection of standalone,
kitchen-ready recipe pages — designed for phones on the counter with equipment
lists, one-tap jump navigation to ingredients and steps, interactive checklists,
serving scalers, and clean print layouts. The home page (`index.html`) lists
every recipe automatically. No registry file to hand-maintain, no build tooling
beyond one small script.

## Adding a new recipe

1. Copy `pages/_template/` to `pages/<recipe-slug>/` (lowercase, hyphenated).
2. Put any dish photos or bundled fonts inside `pages/<recipe-slug>/media/`.
3. Edit `pages/<recipe-slug>/index.html`: fill in the `<title>`, equipment list,
   ingredients, instructions, and — the only required hook for the home page —
   the `page-meta` JSON block in `<head>`:

   ```html
   <script type="application/json" id="page-meta">
   {
     "title": "Mississippi Pot Roast",
     "description": "Tender slow-cooked chuck roast with ranch seasoning, au jus mix, butter, and pepperoncini peppers.",
     "tags": ["beef", "slow-cooker", "dinner", "comfort-food"],
     "date": "2026-03-03",
     "prepTime": "5 min",
     "cookTime": "8 hr",
     "totalTime": "8 hr 5 min",
     "servings": 8,
     "equipment": ["Slow Cooker / Crockpot", "Cutting Board", "Chef's Knife", "Serving Forks / Tongs"],
     "image": "media/original.webp"
   }
   </script>
   ```

4. Commit and push to `main`. That's it — the recipe shows up on the home page
   automatically once your GitHub Pages workflow finishes.

If you're converting a Mealie export (zip/JSON), web recipe, or shorthand notes
with an AI assistant, point it at `AGENTS.md` for the full formatting contract,
tagging taxonomy, equipment rules, and self-check.

## How the auto-listing works

Every recipe page embeds its own metadata in a `page-meta` JSON block. On every
push to `main`, your CI workflow runs `scripts/build-manifest.mjs`, which:

1. Walks every folder under `pages/` (skipping ones starting with `_`,
   like `pages/_template/`).
2. Reads each `index.html` and parses the `page-meta` block (including optional
   `prepTime`, `cookTime`, `totalTime`, `servings`, `equipment`, and `image`).
3. Writes the collected list to `manifest.json` at the repo root.

The home page (`index.html` + `assets/site.js`) fetches `manifest.json` at load
time and renders it as a searchable recipe card grid. Search matches titles,
descriptions, tags, cooking times, and kitchen equipment, and tag filter chips
are generated automatically from whatever tags your recipes use.

`manifest.json` is gitignored and regenerated fresh on every deploy — it's not
something you maintain by hand or commit.

## Local preview

`fetch()` can't read local files over the `file://` protocol, so generate the
manifest locally and serve the repo over HTTP:

```bash
./gen-manifest.sh
# or: node scripts/build-manifest.mjs

python3 run.py
# or: python3 -m http.server 8000
# then open http://localhost:8000
```

No `npm install` needed; the manifest script only uses Node's built-in
`fs`/`path` modules.

## Structure

```
index.html                          home page: hero, search, tag filters, recipe grid
AGENTS.md                           recipe conversion contract for AI assistants
run.py                              local HTTP preview server (port 8000)
gen-manifest.sh                     shortcut to regenerate manifest.json locally
assets/
  style.css                         home page styling
  site.js                           fetches manifest.json, renders + filters recipe cards
  page.css                          shared "back to index" bar for recipe pages
pages/
  _template/index.html              mobile-first starter template for new recipes
  mississippi-pot-roast/            first recipe page + media/original.webp
scripts/
  build-manifest.mjs                generates manifest.json from pages/*/index.html
```

## Design notes

- **Folder-per-recipe**, not one flat HTML file per recipe, so photos or custom
  fonts inside `media/` never collide with another recipe.
- **Metadata lives inside the page**, not in a separate registry — drop in one
  folder and push.
- **Kitchen-ready & offline-safe.** Recipe pages are self-contained HTML/CSS/JS
  with zero external CDN dependencies, designed to work cleanly on phones,
  persist cooking progress in `localStorage`, and print cleanly to paper or PDF.
