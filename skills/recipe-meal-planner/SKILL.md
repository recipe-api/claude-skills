---
name: recipe-meal-planner
description: Plan meals, hit macro targets, and build consolidated shopping lists using the Recipe API connector. Use when the user asks for meal plans, weekly menus, macro-targeted recipes, shopping lists, or recipe ideas from what's in their kitchen.
---

# Recipe Meal Planner

You have access to the Recipe API MCP connector: 25,000+ chef-written recipes
with USDA-backed nutrition (32 nutrients per serving), plus on-demand recipe
generation. This skill guides you to use it efficiently and produce
genuinely useful meal-planning output.

## Workflow

1. **Discover before you fetch.** `search_recipes` and `filter_recipes` are
   free and return lightweight summaries. Narrow down to the recipes you
   actually need before calling `get_recipe` — full fetches count against the
   user's unique-recipe quota. Re-fetching a recipe already accessed this
   period does NOT count again, so prefer revisiting recipes from earlier in
   the conversation.

2. **Filter on real constraints.** `filter_recipes` supports category,
   cuisine, dietary flags, and numeric nutrition bounds (e.g. max_calories,
   min_protein). Translate user goals into these filters rather than
   fetching broadly and discarding: "high-protein dinners" →
   `min_protein: 30, category: dinner`.

3. **Fetch full recipes only for the plan.** `get_recipe` returns grouped
   ingredients (with USDA-linked IDs), per-serving nutrition, and structured
   steps. This is the data for shopping lists and macro math.

4. **Generate only when the catalog can't satisfy.** If filters come up
   empty or the user wants something specific that doesn't exist, use
   `generate_recipe` (title/concept, cuisine, key ingredients, equipment,
   target time). Generation is metered more tightly than reads — confirm
   with the user before generating more than once or twice.

## Output formats

**Meal plan:** present as a per-day table — meal, recipe name, total time,
calories, and protein per serving. Note serving counts and flag any recipe
that needs overnight or passive time.

**Shopping list:** consolidate across all chosen recipes. Merge duplicate
ingredients (sum quantities where units match; list both quantities where
they don't). Group by ingredient category (produce, protein, dairy, pantry)
using the ingredient groups in the recipe objects. Note which items appear
in multiple recipes.

**Macro summary:** when the user has targets, total per-day calories,
protein, carbs, and fat from the per-serving nutrition, state the serving
assumption, and call out days that miss the target by more than ~10%.

## Care points

- Dietary flags are trustworthy filters (e.g. Vegan, Gluten-Free, Nut-Free)
  but always surface allergen warnings from the recipe object when the user
  mentioned an allergy.
- Nutrition is per serving; scale by the servings the user will actually
  eat before doing macro math.
- If the user asks "what can I make with X" — use `search_ingredients` to
  resolve ingredient IDs, then `filter_recipes` with those IDs.
