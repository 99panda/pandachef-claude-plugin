# PandaChef plugin for Claude Code

This plugin connects Claude Code and Claude Cowork to the PandaChef MCP server at `https://www.99pandas.de/mcp`.
PandaChef keeps your recipes, pantry, shopping list and meal plan. With the plugin, Claude can search your recipes,
show what you can cook with what is in your pantry, save recipes it wrote for you, keep your shopping list up to date
and plan your week. It only works with the data in your own PandaChef account and only acts when you ask.

The plugin has no code, scripts, hooks or skills. It consists of `.claude-plugin/plugin.json` and `.mcp.json`, which
points to the remote server over HTTP. Sign-in uses OAuth in your browser: Claude never sees your password, and you can
revoke access at any time in PandaChef under Settings → Connect AI assistants.

PandaChef does not read or store your conversation and, through this connection, runs no AI model of its own and
generates no images. Tools that delete or overwrite data are marked as destructive, so Claude asks first.

Requires a PandaChef account (free sign-up at https://www.99pandas.de).

- Install: `/plugin marketplace add 99panda/pandachef-claude-plugin`, then `/plugin install pandachef@99pandas`
- Guide: https://www.99pandas.de/guides/connect-ai-assistant
- Privacy policy: https://www.99pandas.de/privacy · Terms: https://www.99pandas.de/terms
- Support: https://github.com/99panda/pandachef-claude-plugin/issues

Deutsch: Das Plugin verbindet Claude Code und Claude Cowork mit deinem PandaChef-Konto (Rezepte, Vorrat,
Einkaufsliste, Wochenplan). Anleitung: https://www.99pandas.de/funktionen/mcp-anleitung

License: MIT (this plugin's files only; not the PandaChef service, name or logo).
