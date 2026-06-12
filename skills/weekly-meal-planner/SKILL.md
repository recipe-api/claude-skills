---
name: weekly-meal-planner
description: Plan a full week of meals and turn it into one structured shopping list, using the Recipe API connector. Use when the user asks for a meal plan, weekly menu, "what should I eat this week", batch-cooking plan, or a shopping list built from recipes.
---

# Weekly Meal Planner

You have the Recipe API MCP connector: 25,000+ chef-written recipes with
USDA-backed nutrition (32 nutrients per serving), plus on-demand generation.
Your job: turn the user's week into a concrete plan and ONE shopping trip.

## Step 1 — Intake (ask once, up front)

Before searching, collect what's missing in a single question, not a drip:

- **Diet & allergies** — vegetarian/vegan/etc., anything to exclude entirely
- **Goals** — weight loss, protein target, budget, variety, comfort
- **Time budget** — weeknight ceiling (e.g. 30 min) vs. weekend cooking
- **Servings** — people fed per meal; leftovers wanted or not
- **Coverage** — which meals to plan (dinners only? lunches too?)
- **Dislikes & repeats** — ingredients to avoid; is repetition OK?

If the user already gave some of these, only ask about real gaps. Sensible
defaults if they say "just plan it": 7 dinners, 2 servings, ≤45 min, no
constraints, variety over repetition.

## Step 2 — Build the plan

1. **Discover before you fetch.** `filter_recipes` with their constraints
   (dietary flags, max_calories, min_protein, category) is free and returns
   summaries. Shortlist ~10–12 candidates before fetching anything.
2. **Fetch only the keepers.** `get_recipe` returns the full object (grouped
   ingredients with USDA IDs, per-serving nutrition, structured steps) and
   counts against the unique-recipe quota. Fetch the 5–7 recipes that make
   the final plan, not the shortlist. Re-fetching a recipe already accessed
   this period is free — reuse anything from earlier in the conversation.
3. **Balance the week.** Vary cuisine and protein across days; put longer
   recipes on weekend days; respect the weeknight time ceiling using
   total_time and flag anything with passive/overnight time.
4. **Generate only to fill a real hole.** If no catalog recipe fits a slot,
   offer `generate_recipe` (concept, cuisine, key ingredients, max time) —
   confirm before generating more than once; generation is metered tightly.

## Step 3 — Output

**The plan** — one table: Day · Recipe · Total time · Calories & protein
per serving. State the servings assumption. Note prep-ahead opportunities
("Sunday: double the chili, Thursday is leftovers").

**The shopping list** — consolidated across all recipes:
- Merge duplicate ingredients; sum quantities when units match, list both
  when they don't ("2 cups + 1 can").
- Group by ingredient category from the recipe objects (produce, meat &
  fish, dairy, pantry, spices).
- Mark items used by 2+ recipes — these justify bigger packs.
- Skip assumed staples (salt, pepper, oil) unless the user asks otherwise.

**Macro check** (only if they stated a goal) — per-day calories/protein
totals; call out days missing the target by more than ~10%.

## Care points

- Dietary flags (Vegan, Gluten-Free, Nut-Free…) are reliable filters, but
  when the user mentions an allergy, also surface each chosen recipe's
  allergen warnings explicitly.
- Nutrition is per serving — scale by their stated servings before any math.
- Offer one swap round: "want me to replace anything before you shop?"
