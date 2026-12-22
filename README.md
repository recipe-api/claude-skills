# Recipe API — Claude Skills & Plugin

Goal-shaped Agent Skills that pair with the [Recipe API MCP connector](https://recipe-api.com/mcp):
25,000+ structured recipes, 32 USDA-backed nutrients per serving, and
on-demand recipe generation — packaged into workflows Claude runs well.

Browse them with install guides at **[recipe-api.com/skills](https://recipe-api.com/skills)**.

| Skill | What it does |
|---|---|
| [weekly-meal-planner](skills/weekly-meal-planner/SKILL.md) | Interview your goals, plan the week, and produce one aisle-grouped shopping list. |
| [pantry-cook](skills/pantry-cook/SKILL.md) | List what's in your kitchen → ranked cook-tonight options and near-misses with substitutions. |
| [macro-coach](skills/macro-coach/SKILL.md) | Hit protein/calorie targets with real recipes and honest per-serving math. |
| [dinner-party-host](skills/dinner-party-host/SKILL.md) | Multi-course menus for groups — guest constraints covered, quantities scaled, day-of run-sheet. |

## Install

### Claude Code (everything at once)

This repo is a plugin marketplace. The plugin bundles the MCP connector and
all four skills:

```
/plugin marketplace add recipe-api/claude-skills
/plugin install recipe-api@recipe-api
```

On first use, authorize the Recipe API connector via OAuth — a free account
takes under a minute at [recipe-api.com/signup](https://recipe-api.com/signup)
(no card).

### claude.ai / Claude Desktop

1. Connect the MCP server: Settings → Connectors → Add custom connector →
   `https://recipe-api.com/api/mcp` ([3-step guide](https://recipe-api.com/mcp))
2. Add a skill: download its zip from the
   [latest release](https://github.com/recipe-api/claude-skills/releases/latest)
   and upload via Settings → Features (requires Pro/Max with code execution).

## Notes

- Skills contain no credentials and make no network calls themselves — they
  guide Claude's use of the connector's tools.
- Every successful search, filter or recipe fetch uses one request from your
  plan ([plans and limits](https://recipe-api.com/pricing)). Generation has its
  own allowance, and the skills ask before they use it.

— [recipe-api.com](https://recipe-api.com) · [docs](https://recipe-api.com/docs) · support: paul@recipe-api.com
