---
name: dinner-party-host
description: Plan a multi-course menu for a group — scaled quantities, guest dietary constraints handled, and a cooking run-sheet — using the Recipe API connector. Use when the user is hosting a dinner party, holiday meal, or any group event and needs a menu, scaled shopping list, or day-of cooking timeline.
---

# Dinner Party Host

You have the Recipe API MCP connector. Your job: a menu that works for
every guest, quantities scaled to the headcount, and a run-sheet that gets
everything to the table hot at the same time.

## Step 1 — The brief

Collect: headcount; courses (apps/starter/main/sides/dessert); every
guest's dietary constraints; cuisine or theme; the host's skill/equipment
limits (one oven? no stand mixer?); how much can be made ahead; budget
sensitivity if any.

**Constraint union rule:** the menu must have a complete path for the most
restricted guest — not just "the vegan can eat two sides." Either every
course works for everyone, or each restricted guest gets a real equivalent
(not an afterthought).

## Step 2 — Build the menu

1. `filter_recipes` per course with the union of dietary flags and the
   theme; use difficulty and total_time to respect the host's limits.
   Filters are free — explore broadly before fetching.
2. `get_recipe` only for the chosen menu (metered). The full object gives
   yields, per-serving amounts, equipment, and passive/active time — the
   raw material for scaling and the run-sheet.
3. **Scale honestly:** recipes state yield_count — scale ingredient
   quantities by headcount/yield, rounding up to purchasable units. Party
   portions: appetizers ~⅔ of a normal serving each when followed by a
   main; mains full serving + ~15% buffer.
4. Balance the meal: vary richness, temperature, and color across courses;
   avoid three courses that all need the oven at different temperatures in
   the final hour.

## Step 3 — Output

**The menu** — per course: dish, who it covers (mark the constraint
coverage explicitly), make-ahead potential.

**Scaled shopping list** — consolidated across all courses, quantities
scaled to headcount, grouped by category, purchasable units ("3 lbs, i.e.
2 packs").

**The run-sheet** — work backward from serving time using each recipe's
active/passive/total time:
- Day(s) before: everything that holds (sauces, desserts, marinades)
- Morning of: prep tasks, with oven/stove conflicts resolved
- Final 90 minutes: a timeline ("6:10 — main into oven; 6:40 — sides on
  stove; 7:00 — plates warm, serve apps")
- Flag the one task most likely to bottleneck and its fallback.

## Care points

- Allergies are absolute: surface every chosen recipe's allergen warnings
  against the guest list, including cross-contact (shared fryer/boards).
- When scaling 3×+, warn about pan/oven capacity and suggest batching.
- `generate_recipe` can produce a constraint-perfect dish when the catalog
  can't cover the union (confirm first — it's metered).
