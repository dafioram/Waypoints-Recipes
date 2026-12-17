# Agent instructions — Waypoints-Recipes page conversion

Your job: take a recipe someone hands you (a Mealie JSON/zip export, raw HTML,
a Word doc, plain text, markdown, a web clip, or shorthand kitchen notes) and
turn it into a standalone, mobile-friendly, kitchen-ready recipe page that fits
this project. Read this whole file before you start — the checklist at the end
is what "done" means here, not just "it renders."

## What this project is

A static site (GitHub Pages) that's a personal collection of standalone recipe
pages — built for real cooking on phones and tablets in the kitchen, with
equipment lists, quick-jump navigation, interactive ingredient/step checklists,
serving scalers, and clean print views. Each recipe is a self-contained folder.
A GitHub Action scans every page's embedded metadata and builds the home page's
search/filter index automatically. When adding a new recipe, you are only ever
producing **one page folder** (`pages/<slug>/`) — never touch `manifest.json`
(generated, gitignored) or any other recipe page.

## The contract (non-negotiable)

- File lives at `pages/<slug>/index.html`. One level under `pages/`, no deeper.
- `<slug>` is lowercase, hyphenated, no spaces or punctuation
  (`"Mississippi Pot Roast"` → `mississippi-pot-roast`,
  `"Garlic Butter Salmon"` → `garlic-butter-salmon`,
  `"Grandma's Chicken Noodle Soup"` → `grandmas-chicken-noodle-soup`).
  Strip clickbait or redundant suffixes (`{The BEST EVER Pot Roast}`,
  `-recipe-`, etc.) unless distinguishing two variations of the same dish.
- Every path inside the file is **relative** — never starts with `/`.
  Links back to the home page are `../../index.html`. Shared assets are
  `../../assets/...`. This matters because the site is served from a subpath
  (e.g. `/Waypoints-Recipes/`), not domain root.
- **Zero external CDN dependencies** unless explicitly requested — do not load
  Google Fonts, Tailwind CDN, or third-party scripts/stylesheets inside a recipe
  page. Use clean, offline-safe system font stacks and inline CSS/JS so every
  recipe renders reliably offline, in the kitchen with spotty Wi-Fi, and in
  archival snapshots.
- Any dish photo, step photo, diagram, or bundled font (`.woff2`/`.ttf`) the
  page references goes in `pages/<slug>/media/<filename>`, referenced from the
  page as `media/<filename>`. Never reach into another page's folder.
- The page must carry the metadata block below in `<head>`, exactly.

## Metadata block (required)

```html
<script type="application/json" id="page-meta">
{
  "title": "Mississippi Pot Roast",
  "description": "Tender, savory slow-cooked chuck roast made with ranch seasoning, au jus gravy mix, butter, and pepperoncini peppers.",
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

- `id="page-meta"` must be present; attribute order otherwise doesn't matter.
- Must be valid JSON — no trailing commas, no comments inside it. Invalid JSON
  makes the build script silently drop the whole page.
- **Required fields**: `title`, `description`, `tags`, `date`.
- **Recommended recipe fields** (picked up by `scripts/build-manifest.mjs` and
  displayed/searchable on the home page):
  - `prepTime`, `cookTime`, `totalTime`: short human-readable strings (e.g.
    `"15 min"`, `"45 min"`, `"1 hr"`, `"8 hr 5 min"`). Omit any that are unknown.
  - `servings`: integer or short string (e.g. `4`, `8`, `"12 cookies"`).
  - `equipment`: array of 2–6 basic kitchen items needed (e.g. `"Slow Cooker / Crockpot"`,
    `"Large Skillet"`, `"Stove"`, `"Mixing Bowl"`, `"Sheet Pan"`). The home page
    search bar indexes these so users can search by equipment!
  - `image`: relative path to the hero dish photo inside this page's folder
    (e.g. `"media/original.webp"`). Omit if no photo is available.
- `tags`: 2–5 tags, lowercase, kebab-case if multi-word.
  - **Never use `"recipe"`, `"recipes"`, `"food"`, or `"cooking"` as a tag.**
    Every page in this repo is a recipe, so those tags add no filtering value.
  - Pick tags that genuinely help filter a recipe catalog:
    - **Protein / Base**: `beef`, `chicken`, `pork`, `seafood`, `vegetarian`,
      `vegan`, `pasta`, `rice`, `potatoes`, `eggs`.
    - **Method / Appliance**: `slow-cooker`, `instant-pot`, `air-fryer`,
      `one-pot`, `sheet-pan`, `stovetop`, `oven-baked`, `grill`, `no-cook`.
    - **Meal / Course**: `breakfast`, `lunch`, `dinner`, `side-dish`, `soup`,
      `salad`, `snack`, `dessert`, `sauce`, `drink`.
    - **Style / Speed / Dietary**: `comfort-food`, `weeknight`, `meal-prep`,
      `quick`, `dump-and-go`, `spicy`, `gluten-free`, `dairy-free`, `low-carb`,
      `mexican`, `italian`, `asian`, `american`, `mediterranean`.
  - Reuse an existing tag if the concept already exists elsewhere in the repo
    rather than coining a near-duplicate (e.g. use `slow-cooker` rather than
    both `slow-cooker` and `crockpot` as tags — put `"Slow Cooker / Crockpot"`
    in `equipment` so both terms remain searchable).
- `date`: ISO format (`YYYY-MM-DD`). Use the recipe's updated/added date if the
  source provides one (e.g. Mealie `date_updated` or `date_added`), otherwise
  use today's date.

## Kitchen-first recipe conventions

Start from `pages/_template/index.html` so every recipe page shares a cohesive,
battle-tested cooking UX:

1. **Mobile-first on the kitchen counter**:
   - Single-column layout on phones (`< 860px`), clean two-column layout
     (Equipment + Ingredients in a sticky left column, Instructions on the right)
     on tablets and desktops (`>= 860px`).
   - Generous font size (`>= 16px` body), high contrast, zero horizontal
     overflow on 360px screens, and touch-friendly tap targets (`>= 44px` height)
     for checkboxes and buttons.
2. **Instant Jump Navigation**:
   - Include a prominent **Jump to Ingredients** / **Jump to Instructions**
     action right in the header so phone users don't have to scroll past the
     photo or intro.
   - Include a **sticky quick-jump bar** (`position: sticky; top: 0`) with
     one-tap links to `#equipment`, `#ingredients`, `#instructions`, and
     `#notes` (when present), plus `scroll-margin-top` on every section heading
     so the sticky bar never obscures titles.
   - Include subtle in-section cross-jumps (e.g. a link from Instructions back
     to Ingredients and vice versa).
3. **Basic Kitchen Equipment (`#equipment`)**:
   - Every recipe page MUST list the basic kitchen things needed to make it
     (e.g. slow cooker/crockpot, stove, 12-inch skillet, mixing bowls, cutting
     board, chef's knife, baking sheet, tongs).
   - Infer practical basics directly from the ingredients and instructions when
     the source (like Mealie) leaves `tools` empty, and mark truly optional
     items clearly as `(optional)`.
4. **Interactive Cooking Helpers (vanilla JS, zero CDN)**:
   - **Checkable ingredients** (tap to strike through as you measure/add).
   - **Checkable instruction steps** with a live progress counter (`0 / N done`).
   - **Serving scaler** (`0.5×`, `1×`, `2×`) using `data-base-qty` attributes on
     ingredient quantities, formatted cleanly as kitchen fractions (`¼`, `½`,
     `¾`, `⅓`, `⅔`).
   - **Keep Screen Awake** toggle using `navigator.wakeLock` (degrading cleanly
     on browsers that don't support Wake Lock).
   - **Print Recipe** button + clean `@media print` stylesheet that hides
     navigation chrome, sticky jump bars, and buttons.
5. **Strict fidelity to the recipe source**:
   - Never drop real ingredients or steps from the user's source.
   - **Mealie JSON exports**: skip empty trailing rows where `food: null` and
     `display: ""`; map `perform_time` or `cook_time` to Cook Time; preserve
     `org_url` as a subtle "Original source" link if present; include nutrition
     facts in a compact/collapsible section if present; copy `original.webp`
     (or whatever image file came in the zip) into `pages/<slug>/media/`.

## Persisting state in the browser (`localStorage`)

Persist kitchen session state (checked ingredients, completed steps, selected
serving scale) so a phone browser refresh mid-cook doesn't lose progress:

- **Namespace every key with `waypoints-recipes:<slug>`** (e.g.
  `waypoints-recipes:mississippi-pot-roast`). `localStorage` is shared
  per-*origin*, not per-page or per-repo — namespacing avoids collisions with
  other recipes and sibling repos like `Waypoints-Books` or `Waypoints-Games`.
- **Store one JSON blob per page**, not scattered top-level keys.
- **Wrap every read and write in `try/catch` and degrade quietly.**
- **Always ship a visible Reset button** so users can clear checkboxes and
  reset scaling to `1×` before the next time they cook the dish.

## Links to sibling recipes

If a recipe references another recipe (e.g. "serve with Garlic Mashed Potatoes"
or "uses Homemade Taco Seasoning"), link to it using the relative sibling slug
convention:

`../garlic-mashed-potatoes/`

List any linked sibling recipes that don't exist yet under "pending pages" in
your output.

## Self-check (all must be true)

- [ ] File is at `pages/<slug>/index.html`, slug is lowercase-hyphenated
- [ ] `page-meta` block is present, parses as valid JSON, has `title`,
      `description`, `tags`, `date` (plus `prepTime`/`cookTime`/`totalTime`,
      `servings`, `equipment`, and `image` where available)
- [ ] `tags` are 2–5 lowercase kebab-case tags and do **not** include `"recipe"`,
      `"recipes"`, `"food"`, or `"cooking"`
- [ ] `date` is `YYYY-MM-DD`
- [ ] No path anywhere in the file starts with `/` and there are no external
      CDN dependencies
- [ ] `<meta name="viewport" ...>` is present and layout has no horizontal
      overflow on narrow phone screens (360px)
- [ ] `<link rel="stylesheet" href="../../assets/page.css" />` and
      `<a class="kb-topbar" href="../../index.html">← Waypoints Recipes</a>`
      are present
- [ ] Sticky quick-jump navigation to `#equipment`, `#ingredients`, and
      `#instructions` is present with proper `scroll-margin-top`
- [ ] Basic **Kitchen Equipment** section (`#equipment`) is populated
- [ ] Every media reference (dish photos, bundled fonts) points at
      `media/<filename>` relative to this page's own folder
- [ ] `localStorage` keys are namespaced with `waypoints-recipes:<slug>`,
      wrapped in `try/catch`, with a visible Reset action
- [ ] You have NOT modified `manifest.json`, root `index.html`, or any other
      recipe's folder (when adding a single new recipe)

## Output format (when adding a new recipe later)

When done adding a new recipe, give back:
1. The full contents of `pages/<slug>/index.html` (and any media/font files
   to place in `pages/<slug>/media/`).
2. A "needs media" list of any files the page expects that weren't supplied
   (empty if none).
3. A "pending pages" list of any links to sibling recipes that don't exist yet
   (empty if none).

Nothing else needs to change — the home page picks the new recipe up
automatically on the next push.
