# Recipe API — Claude Skills

Agent Skills that pair with the [Recipe API MCP connector](https://recipe-api.com/mcp).

| Skill | Description |
|---|---|
| [recipe-meal-planner](skills/recipe-meal-planner/SKILL.md) | Plan meals, hit macro targets, and build consolidated shopping lists using the Recipe API connector. |

## Setup

1. Connect the Recipe API MCP server in Claude: `https://recipe-api.com/api/mcp`
   ([3-step guide](https://recipe-api.com/mcp))
2. Add the skill from this repository.

Skills contain no credentials and make no network calls themselves — they
guide Claude's use of the connector's nine tools.

— [recipe-api.com](https://recipe-api.com) · [docs](https://recipe-api.com/docs) · support: paul@recipe-api.com
