# Recipe Studio

A small static web app for browsing recipes, planning meals on chosen dates and generating a shopping list. Plain HTML, CSS and JavaScript, no build step and no backend.

## Features
- 57 structured recipes with ingredients grouped by component
- Portion selector (2 to 10 people) with cooking-friendly rounding and gentler scaling for seasonings
- Step-by-step cook mode with timers
- Browse by 10 categories, plus dietary, tag, calorie, name and ingredient filters
- Meal calendar with meal slots (Breakfast, Lunch, Dinner, Snack, Dessert), Clear Day and Clear Week
- Shopping list built from the meal plan, grouped by supermarket category
- Chef's tips, recipe relationships ("Made with" / "Used in") and an ingredient catalogue for future pantry and store features

## Files
- `index.html`: page shell
- `styles.css`: all styles
- `app.js`: all behaviour
- `recipes.json`: all recipe data
- `ingredients.json`: ingredient catalogue (optional at run time)
- `PROJECT_SUMMARY.md`: full project notes, conventions and handoff

## Run it
Recipes are loaded with `fetch`, so the app must be served over HTTP. Opening `index.html` by double-clicking will not work.

Locally: run `python3 -m http.server` in the project folder, then open http://localhost:8000.

On GitHub: enable GitHub Pages (Settings, Pages, deploy from the main branch).
