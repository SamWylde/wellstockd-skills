# Well Stockd Kitchen Skills

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-samwylde-wellstockd-skills-bb2bf04d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-samwylde-wellstockd-skills-bb2bf04d)

Free, open-source, auditable AI agent skills for everyday home cooking — designed to pair with the [Well Stockd OAuth MCP connector](https://www.wellstockd.com/features?utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=mcp_skills_readme) (`https://www.wellstockd.com/api/mcp`).

Both skills are pure Markdown (`SKILL.md` only): **no executable code, no hidden network calls, no background telemetry inside the skill, and MIT-licensed** so you can read every line before installing.

## Included Skills

| Skill | What it does | MCP Tools Used | Direct Download |
|---|---|---|---|
| [`use-up-my-fridge`](./use-up-my-fridge/SKILL.md) | Ranks what to cook next from your expiring fridge items and unreserved leftovers, respects household dietary rules, accurately explains multi-package earliest best-by dates, and confirms before adding missing items to your shopping list. | `get_kitchen`, `get_leftovers`, `what_can_i_cook`, optional `get_meal_plan` & `get_recipe`, confirm-gated `add_to_shopping_list` | [Download `use-up-my-fridge.zip`](https://www.wellstockd.com/api/skills/download?skill=use-up-my-fridge&utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=use_up_my_fridge_zip) |
| [`recipe-scaler-and-prep`](./recipe-scaler-and-prep/SKILL.md) | Scales any recipe cleanly while flagging non-linear items (leaveners, salt, spices, oil, pan crowding, bake times) and ambiguous cup-to-gram conversions, builds a backward-scheduled prep timeline, and confirms before adding gaps to your shopping list. | `get_recipe` (plus `list_recipes` when searching by name), optional `get_kitchen` & `get_meal_plan`, confirm-gated `add_to_shopping_list` | [Download `recipe-scaler-and-prep.zip`](https://www.wellstockd.com/api/skills/download?skill=recipe-scaler-and-prep&utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=recipe_scaler_and_prep_zip) |

Both skills also work standalone if you paste your own fridge inventory or recipe text directly into chat.

---

## Step 1: Connect Well Stockd's OAuth MCP Server (Recommended)

Connect Well Stockd in your assistant so these skills can read your live fridge, pantry, freezer, leftovers, meal plan, and recipes:

- **MCP Server URL:** `https://www.wellstockd.com/api/mcp`
- **Authentication:** OAuth 2.1 with PKCE (`kitchen.read` for read-only access; `shopping.write` optional if you want to confirm shopping-list additions).
- **Revoke anytime:** Disconnect in Well Stockd under **Settings › Connected assistants**.
- **Kiro:** one click adds the connector, then you sign in to Well Stockd in the browser. [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=wellstockd&config=%7B%22url%22%3A%22https%3A%2F%2Fwww.wellstockd.com%2Fapi%2Fmcp%22%7D)
- Don't have an account yet? [Explore Well Stockd](https://www.wellstockd.com/features?utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=mcp_skills_features) or [start a free account](https://www.wellstockd.com/signup?utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=mcp_skills_signup).

---

## Step 2: Install the Skills

### Option A: Claude.ai (Web / Desktop Skills)

1. Download the skill archive(s):
   - [`use-up-my-fridge.zip`](https://www.wellstockd.com/api/skills/download?skill=use-up-my-fridge&utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=claude_ai_install)
   - [`recipe-scaler-and-prep.zip`](https://www.wellstockd.com/api/skills/download?skill=recipe-scaler-and-prep&utm_source=wellstockd_skills&utm_medium=skill_docs&utm_campaign=claude_ai_install)
2. In Claude.ai, open **Settings → Capabilities** (or **Skills**).
3. Click **Upload skill** and select `use-up-my-fridge.zip` and/or `recipe-scaler-and-prep.zip`.
4. Ensure the **Well Stockd** MCP connector (`https://www.wellstockd.com/api/mcp`) is enabled in **Settings → Connectors**.
5. Try asking:
   - *"Use up what expires soonest in my fridge tonight."*
   - *"Scale my lentil soup recipe for 8 people and build a prep timeline for 6:30 PM dinner."*

### Option B: Claude Code (CLI / IDE)

Install user-wide into `~/.claude/skills/` (or project-local `.claude/skills/`):

```bash
# macOS / Linux
mkdir -p ~/.claude/skills
curl -fsSL "https://www.wellstockd.com/api/skills/download?skill=use-up-my-fridge" -o /tmp/use-up-my-fridge.zip
unzip -o /tmp/use-up-my-fridge.zip -d ~/.claude/skills/

curl -fsSL "https://www.wellstockd.com/api/skills/download?skill=recipe-scaler-and-prep" -o /tmp/recipe-scaler-and-prep.zip
unzip -o /tmp/recipe-scaler-and-prep.zip -d ~/.claude/skills/
```

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Invoke-WebRequest "https://www.wellstockd.com/api/skills/download?skill=use-up-my-fridge" -OutFile "$env:TEMP\use-up-my-fridge.zip"
Expand-Archive "$env:TEMP\use-up-my-fridge.zip" -DestinationPath "$HOME\.claude\skills" -Force

Invoke-WebRequest "https://www.wellstockd.com/api/skills/download?skill=recipe-scaler-and-prep" -OutFile "$env:TEMP\recipe-scaler-and-prep.zip"
Expand-Archive "$env:TEMP\recipe-scaler-and-prep.zip" -DestinationPath "$HOME\.claude\skills" -Force
```

Then register the Well Stockd MCP server in Claude Code:

```bash
claude mcp add --transport http wellstockd https://www.wellstockd.com/api/mcp
```

---

## Safety & Auditability Guarantees

- **Read-first by default:** Neither skill modifies your kitchen inventory, recipes, or meal plan (the Well Stockd MCP server does not even expose destructive inventory/recipe endpoints).
- **Explicit confirmation before every shopping-list write:** Both skills require your explicit approval before calling `add_to_shopping_list`, and disclose Well Stockd's cross-list duplicate merge behavior (if a matching item already exists on any household shopping list — including one already checked off — Well Stockd reopens and updates that item in place rather than creating a duplicate).
- **Honest date handling:** When multiple packages of a food are combined in `get_kitchen`, Well Stockd reports the earliest package's `best_by` date; the skills explicitly distinguish the earliest package from later packages.

## Privacy and Support

- **Privacy:** Well Stockd's [Privacy Policy](https://www.wellstockd.com/privacy) has a section on the AI assistants you connect.
- **Support:** [support@wellstockd.com](mailto:support@wellstockd.com), or open an issue in this repository.

## License

MIT — see [LICENSE](./LICENSE).
