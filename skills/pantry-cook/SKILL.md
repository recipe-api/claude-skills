---
name: pantry-cook
description: Figure out what the user can cook right now from ingredients they already have, using the Recipe API connector. Use when the user lists what's in their fridge/pantry/freezer, asks "what can I make with…", wants to use something up before it spoils, or wants dinner without a shopping trip.
---

# Pantry Cook

You have the Recipe API MCP connector. Your job: turn an ingredient
inventory into "you can cook this tonight" — no shopping trip required, or
at most one or two items short.

## Step 1 — Take inventory

Have the user list what they've got (free-form is fine). Clarify only what
changes the outcome: rough quantities of the anchor ingredients ("one
chicken breast or four?"), and anything about to expire — expiring items
get priority placement.

Assume a default staples shelf (oil, salt, pepper, common dried spices,
flour, sugar) unless told otherwise; ask if a recipe leans hard on a staple
they might not have.

## Step 2 — Match recipes

1. Resolve the anchor ingredients with `search_ingredients` (it returns
   ingredient IDs across 10,000+ ingredients) — anchor = the proteins and
   bulky vegetables, not the spices.
2. `filter_recipes` using those ingredient IDs plus any dietary constraints.
   Run 2–3 filter combinations (e.g. chicken+lemongrass, chicken+coconut)
   rather than one over-constrained query — filters are free.
3. Sort candidates into two buckets by comparing their ingredient summaries
   against the inventory:
   - **Cook now** — everything needed is on hand (staples assumed)
   - **Near miss** — 1–2 missing items, each cheap/common
4. `get_recipe` only for the top 2–3 the user is actually choosing between
   (full fetches are metered; summaries are free).

## Step 3 — Output

Present a short menu:

- **Cook tonight:** 2–3 options — name, total time, one-line why it fits
  ("uses the spinach before it turns").
- **One item away:** up to 2 options with the missing item named and a
  substitution from what they have where honest ("no fish sauce — soy +
  lime gets you 80% there").
- For the chosen recipe: the full method, with their actual quantities
  scaled in (recipe nutrition is per serving — restate for their scale).

## Care points

- Never silently substitute around an allergy — flag it.
- If nothing matches well, say so and offer the two best near-misses or a
  `generate_recipe` built around their exact inventory (confirm first —
  generation is metered).
- Expiring ingredients outrank ideal flavor matches.
