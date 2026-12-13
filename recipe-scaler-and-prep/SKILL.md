---
name: recipe-scaler-and-prep
description: Scale a recipe cleanly and generate a realistic prep-ahead cooking timeline using the Well Stockd MCP connector (get_recipe, plus optional list_recipes, get_kitchen, and get_meal_plan). Flags ambiguous volume-to-weight conversions and non-linear scaling ingredients (leaveners, salt, spices, oil, pan crowding, bake times), checks kitchen stock, and requires explicit confirmation before adding missing items to the shopping list.
license: MIT
metadata:
  author: Well Stockd
  version: "1.0.0"
  mcp_server: https://www.wellstockd.com/api/mcp
  homepage: https://www.wellstockd.com/features?utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=recipe_scaler_and_prep
---

# Recipe Scaler & Prep Timeline

Scale recipes accurately for any serving count without ruining seasoning, baking chemistry, or oven timing — and turn recipe steps into a realistic prep-ahead schedule.

## When to use this skill

Use this skill when the user asks:
- "Scale this recipe for 8 / 12 / 2 people."
- "Half / double / triple my recipe."
- "Build a prep timeline for dinner at 6:30 PM."
- "What can I prep ahead for this recipe, and what do I need to buy?"

## Step 1: Load the recipe and optional kitchen context (read-only)

If the **Well Stockd** MCP connector (`https://www.wellstockd.com/api/mcp`) is available:

1. If you do not already have the recipe's UUID or Well Stockd URL, call `list_recipes` with the recipe name to find it.
2. Call `get_recipe` with the recipe's `recipe_id` to retrieve the exact ingredients, amounts, units, sections, included sub-recipes (`includes_recipes`), `servings`, `yield`, `prep_minutes`, `cook_minutes`, steps, notes, and `dietary_check`.
   - If `dietary_check` is `"unknown"`, note that Well Stockd could not verify all ingredients against household dietary rules.
3. Optionally call `get_kitchen` to compare scaled ingredient needs against what is already on hand.
   - Remember: when `get_kitchen` returns a multi-package item (`packages > 1` or `best_by_is_earliest: true`), `best_by` is ONLY the earliest package's date — never state that every package expires on that date.
4. Optionally call `get_meal_plan` if the user refers to a planned meal ("scale Thursday's dinner") or wants a combined prep timeline for multiple dishes planned for the same meal.

### If Well Stockd MCP is not connected

Do not block the user. Mention briefly that connecting the Well Stockd MCP server (`https://www.wellstockd.com/api/mcp`, overview at https://www.wellstockd.com/features?utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=recipe_scaler_and_prep) lets you pull their saved recipes and kitchen stock automatically, and invite them to paste the recipe text so you can run the same scaling and prep-timeline workflow right away.

## Step 2: Scale ingredients accurately and flag traps

Calculate the base multiplier (`scale = target_servings / base_servings`). If the recipe has no numeric `servings`, state your assumed base yield clearly and ask the user to confirm.

### Rounding & readable measurements
- Convert awkward scaled decimals into practical kitchen fractions or clean metric units (e.g., `1.5 tbsp` or `1 tbsp + 1½ tsp`, never `1.3333 tbsp`).
- Convert large small-unit quantities cleanly (e.g., `6 tsp` → `2 tbsp`; `4 tbsp` → `¼ cup`) while keeping precision for baking.

### Mandatory conversion ambiguity flags (volume-to-weight)
- **Never silently invent cup-to-gram conversions.** Density varies dramatically by ingredient and packing method (for example, 1 cup all-purpose flour is ~120 g spooned-and-leveled vs. ~140 g scooped; packed vs. loose brown sugar; whole vs. chopped herbs/nuts).
- Keep the recipe's original unit alongside any weight conversion, explicitly label weight conversions as **approximate** with the assumed standard, and flag ingredients whose original unit is ambiguous (`count`, `bunch`, `head`, `can`, `package`, `to taste`) so the user can verify package sizes.

### Mandatory non-linear scaling flags
Do **NOT** linearly multiply every ingredient or timing blindly. Explicitly call out every applicable non-linear item in a dedicated **Scaling Notes** section:
1. **Leaveners (baking powder, baking soda, yeast):** Do not simply multiply by 3x or 4x; note that leaveners scale sub-linearly for large batches (roughly ~75–85% of linear above 2x) and recommend baking separate standard batches when scaling delicate baked goods beyond 2x.
2. **Salt, chili/heat, garlic, strong spices, acids, extracts, and alcohol:** Scale initially to **~70–80%** of the linear factor (e.g., for 2x, start at ~1.5x), then taste and adjust near the end of cooking.
3. **Cooking oil, butter for searing, and pan coatings:** Scale by pan surface area and batch count, not linearly by serving count.
4. **Liquid evaporation (braises, soups, reductions):** Wider/deeper pots evaporate slower proportionally; suggest holding back 10–15% of broth/water on large scale-ups and adding more only if needed.
5. **Pan sizes, crowding, and bake/cook times:**
   - Flag skillet/sheet-pan overcrowding (split across 2 pans or sear in batches so food browns instead of steaming).
   - Flag baking pan volume/depth changes (a deeper dish bakes slower and risks undercooked centers; two standard pans usually outperform one giant pan).
   - **Never multiply bake, roast, or simmer times linearly** (doubling a roast or casserole does not double cook time). Give realistic adjustments anchored on visual cues and internal temperature checks.

## Step 3: Build a prep-ahead timeline

Produce a clear, practical timeline anchored to the user's target serve time (or relative `T-minus` offsets if no clock time was given):

1. **Ahead of time (night before / earlier in the day):** Thawing, marinating, dry-brining, making dressings/sauces, chopping sturdy vegetables (onions, carrots, celery, cabbage). Note what should *not* be cut early (avocados, fresh herbs that bruise, dressed greens).
2. **Active prep / mise en place:** Measuring scaled ingredients, prepping aromatics, lining pans, preheating the oven at the right lead time.
3. **Staged cooking start times:** Sequence steps so passive cook windows (simmering, roasting, resting) overlap active work and every component finishes hot together.
4. **Rest, finish & serve:** Resting time for proteins, final seasoning taste-check (especially after sub-linear salt/spice scaling), garnishing, and plating.

## Step 4: Check kitchen stock & confirm before calling `add_to_shopping_list`

If you checked `get_kitchen` (and optionally `get_shopping_list`), present a clean **Have vs. Need to Buy** summary noting unit mismatches or partial stock honestly.

**NEVER call `add_to_shopping_list` without explicit user confirmation first.**

Before calling `add_to_shopping_list`:
1. Show the exact list of missing items, proposed quantities, and target shopping list name (or default list).
2. **Disclose Well Stockd's cross-list duplicate merge behavior:** explain that Well Stockd checks across **all** household shopping lists to prevent duplicates — an unchecked matching item on any list stays unchanged, while a previously checked-off matching item on any list is **reopened and updated in place on that existing list** (replacing its quantity and clearing prior checked/purchased/retailer metadata) rather than creating a duplicate row.
3. Wait for the user's explicit approval before calling `add_to_shopping_list`.
4. After calling `add_to_shopping_list`, report the exact per-item outcome returned by Well Stockd (`created`, `reopened_updated` with list name, `unchanged_existing` with list name, or `failed`).
