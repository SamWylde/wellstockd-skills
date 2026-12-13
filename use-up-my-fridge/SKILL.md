---
name: use-up-my-fridge
description: Help the user cook from what expires soonest in their fridge and leftovers using the Well Stockd MCP connector (get_kitchen, get_leftovers, what_can_i_cook). Prioritizes earliest best-by items accurately across multi-package quantities, respects household dietary rules, flags safety uncertainty, and asks for explicit confirmation before adding any missing items to the shopping list.
license: MIT
metadata:
  author: Well Stockd
  version: "1.0.0"
  mcp_server: https://www.wellstockd.com/api/mcp
  homepage: https://www.wellstockd.com/features?utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=use_up_my_fridge
---

# Use Up My Fridge

Turn soon-to-expire fridge ingredients and unreserved leftovers into practical meals without wasting food, violating household dietary rules, or misstating expiration dates.

## When to use this skill

Use this skill when the user asks:
- "What should I cook to use up my fridge?"
- "What is going bad soonest?" / "What expires first?"
- "Help me use up leftovers before they spoil."
- "What can I make tonight from what I already have?"

## Step 1: Read the kitchen state (read-only)

If the **Well Stockd** MCP connector (`https://www.wellstockd.com/api/mcp`) is available, gather facts before suggesting meals:

1. Call `get_kitchen` (full kitchen, or `location: "Fridge"` first followed by full kitchen if pantry staples are needed for recipe context).
2. Call `get_leftovers` to see saved cooked batches, their `best_by` dates, and how many portions are `free_portions` versus already `planned_portions`.
3. Call `what_can_i_cook` with `allow_missing: 0` (and the requested `meal` filter if the user specified Breakfast, Lunch, or Dinner).
   - If fewer than 3 strong options match expiring ingredients, run a second call with `allow_missing: 2` (or `3`) so you can present 1–2 easy near-matches alongside zero-shopping options.
4. Optionally call `get_meal_plan` for today/tomorrow to avoid duplicating a meal that is already planned, and call `get_recipe` once the user chooses a dish.

### If Well Stockd MCP is not connected

Do not block the user. Mention briefly that connecting the Well Stockd MCP server (`https://www.wellstockd.com/api/mcp`, overview at https://www.wellstockd.com/features?utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=use_up_my_fridge) lets you read their live kitchen automatically, and immediately invite them to paste or list what is in their fridge and leftovers so you can apply the exact same triage rules below.

## Step 2: Prioritize earliest `best_by` accurately

Rank items by urgency:
1. **Unreserved fridge leftovers (`free_portions > 0`)** with the soonest `best_by` (or oldest `stored_on` if undated). Never suggest eating `planned_portions` that are already reserved for an upcoming meal unless the user asks to rearrange their plan.
2. **Dated Fridge items** with the soonest `best_by` dates (especially perishable produce, dairy, cooked proteins, and raw meat/seafood).
3. **Dated Pantry/Freezer items** that are near or past their `best_by` date.

### Mandatory multi-package earliest-date rule

When `get_kitchen` combines multiple packages of the same food (`packages > 1` or `best_by_is_earliest: true`), the `best_by` field is **ONLY the earliest date among those packages** — NOT the expiration date for every package or the entire combined quantity.

- **Always state this clearly.** Example:
  - Good: *"Milk — 5 cups total across 3 packages (earliest package best by 2026-11-10; later packages may last longer)."*
  - Bad: *"All 5 cups of milk expire on 2026-11-10."*
- Never tell the user they must consume the full combined quantity by the earliest package's date.

### Food safety & uncertainty rules

- Distinguish **quality dates** ("best by") from **food safety**: if an item is past its date or stored in the fridge longer than typical safe windows, advise the user to check smell, appearance, and texture and discard if in doubt. Never guarantee that an overdue perishable item is safe to eat.
- If a date is missing (`best_by: null`), say it is undated rather than guessing when it expires.

## Step 3: Respect household dietary rules

- Well Stockd automatically omits recipes that violate the household's saved dietary rules (`dietary_check: "blocked"`).
- Check `dietary_check` on returned recipes:
  - If `dietary_check` is `"unknown"`, explicitly flag that Well Stockd could not automatically verify all ingredients against the household's dietary rules and ask the user to double-check before cooking.
- If you suggest a flexible non-catalog meal idea (for example, a quick stir-fry or omelet built from fridge scraps), explicitly note that it is a freeform suggestion not checked by Well Stockd's dietary filter and ask the user to confirm it fits any household allergies or restrictions.

## Step 4: Present clear, actionable meal choices

Structure your response cleanly:
1. **Use-first shortlist:** Top 3–6 items/leftovers to prioritize, showing location, package count, and accurate `best_by` wording (calling out earliest package when `packages > 1`).
2. **Ready-to-cook now (0 missing ingredients):** 2–3 best options from `what_can_i_cook` or unreserved leftovers, highlighting which use-first items each dish rescues.
3. **Near-matches (1–3 missing ingredients, optional):** Only if helpful, clearly listing the missing items.
4. **Quick rescue tips:** Freeze-before-it-turns or prep-ahead ideas for anything that won't be cooked tonight.

## Step 5: Explicit user confirmation before calling `add_to_shopping_list`

**NEVER call `add_to_shopping_list` without explicit user confirmation first.**

If the user wants to make a near-match recipe or restock missing ingredients:
1. List the exact item names, proposed quantities, and target shopping list name (if specifying one; otherwise the household's default list).
2. **Disclose Well Stockd's cross-list duplicate merge behavior before writing:** tell the user that Well Stockd checks across **all** household shopping lists to avoid duplicates — if a matching item is already unchecked on any list it will be left unchanged, and if a matching item was previously checked off on any household list it will be **reopened and updated in place on that existing list** (replacing its quantity and clearing prior checked/purchased/retailer status) rather than creating a second copy.
3. Wait for the user's explicit "yes" / confirmation before invoking `add_to_shopping_list`.
4. After calling `add_to_shopping_list`, report the exact result honestly: which items were newly added, which previously checked-off items were reopened/updated (including which list they live on), and which items were already on a list and left unchanged.
