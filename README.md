# PandaChef for Claude

[Deutsch](#deutsch) · [English](#english)

PandaChef is a recipe app for your own kitchen: recipes, pantry, shopping list and meal plan. This repository is a
Claude Code plugin marketplace with a single plugin, `pandachef`. It connects Claude to the PandaChef MCP server at
`https://www.99pandas.de/mcp`.

## English

### What the plugin does

The plugin adds one remote MCP server to Claude Code and Claude Cowork. It contains no code, no scripts, no hooks
and no skills, only two configuration files:

- `pandachef/.claude-plugin/plugin.json` – name, description, links
- `pandachef/.mcp.json` – the server address `https://www.99pandas.de/mcp` (HTTP transport)

With it, Claude can work with the data in your own PandaChef account, and only when you ask:

- **Recipes:** search and filter your recipes, open a recipe, save a recipe Claude wrote for you, read a recipe from
  a web page, favourites and cookbooks.
- **Pantry:** list, add, change and remove items, and see which saved recipes you can cook with what you have.
- **Shopping list:** show the list, add items, add a recipe's missing ingredients, check items off, send the list
  to Bring!.
- **Meal plan:** show the week, add, move and remove meals, generate a plan from your saved recipes, wishlist.

Tools that delete or overwrite data are marked as destructive, so Claude asks before it calls them.

### Install

You need a PandaChef account (free sign-up at [www.99pandas.de](https://www.99pandas.de)).

```text
/plugin marketplace add 99panda/pandachef-claude-plugin
/plugin install pandachef@99pandas
```

Or from a terminal:

```bash
claude plugin marketplace add 99panda/pandachef-claude-plugin
claude plugin install pandachef@99pandas
```

The first time Claude uses PandaChef, your browser opens the PandaChef sign-in page. Sign in and approve access.
Claude never sees your password; it receives a token that only works for your PandaChef account. You can revoke it
at any time in PandaChef under **Settings → Connect AI assistants**.

On claude.ai (web, desktop, mobile) you do not need this plugin: add a custom connector with the URL
`https://www.99pandas.de/mcp` under **Settings → Connectors**.

### Data and privacy

- The plugin sends nothing by itself. Claude calls a PandaChef tool when your request needs it, and that call goes
  to `https://www.99pandas.de/mcp` together with the arguments Claude chose (for example a recipe title or a
  shopping list item).
- PandaChef does not read or store your conversation with Claude.
- Through this connection PandaChef does not run its own AI model and does not generate images. Claude writes recipes
  and suggestions itself; PandaChef checks and stores them.
- `parseRecipeFromSource` fetches the web page or video description you name in order to read a recipe from it.
  `createBringExport` and `createBringDeeplink` create a link for the Bring! shopping app.
- Privacy policy: <https://www.99pandas.de/privacy> · Terms: <https://www.99pandas.de/terms> ·
  Imprint: <https://www.99pandas.de/impressum>

### Help

- Setup guide: <https://www.99pandas.de/guides/connect-ai-assistant>
- Questions and problems: [open an issue](https://github.com/99panda/pandachef-claude-plugin/issues) or write to
  the support address in the [imprint](https://www.99pandas.de/impressum).

## Deutsch

### Was das Plugin macht

Das Plugin fügt Claude Code und Claude Cowork einen entfernten MCP-Server hinzu. Es enthält keinen Code, keine
Skripte, keine Hooks und keine Skills, nur zwei Konfigurationsdateien:

- `pandachef/.claude-plugin/plugin.json` – Name, Beschreibung, Links
- `pandachef/.mcp.json` – die Serveradresse `https://www.99pandas.de/mcp` (HTTP-Transport)

Damit arbeitet Claude mit den Daten in deinem eigenen PandaChef-Konto, und nur, wenn du darum bittest:

- **Rezepte:** Rezepte suchen und filtern, ein Rezept öffnen, ein von Claude geschriebenes Rezept speichern, ein
  Rezept von einer Webseite lesen, Favoriten und Kochbücher.
- **Vorrat:** Einträge anzeigen, hinzufügen, ändern und löschen, und sehen, welche gespeicherten Rezepte du mit dem
  Vorrat kochen kannst.
- **Einkaufsliste:** Liste anzeigen, Einträge hinzufügen, fehlende Zutaten eines Rezepts übernehmen, abhaken, an
  Bring! schicken.
- **Wochenplan:** Woche anzeigen, Gerichte eintragen, verschieben und entfernen, einen Plan aus deinen Rezepten
  erstellen, Merkliste.

Tools, die Daten löschen oder überschreiben, sind als destruktiv markiert. Claude fragt vor dem Aufruf nach.

### Installation

Du brauchst ein PandaChef-Konto (kostenlos auf [www.99pandas.de](https://www.99pandas.de)).

```text
/plugin marketplace add 99panda/pandachef-claude-plugin
/plugin install pandachef@99pandas
```

Oder im Terminal:

```bash
claude plugin marketplace add 99panda/pandachef-claude-plugin
claude plugin install pandachef@99pandas
```

Beim ersten Aufruf öffnet sich im Browser die Anmeldeseite von PandaChef. Melde dich an und gib den Zugriff frei.
Claude sieht dein Passwort nie, sondern bekommt ein Token, das nur für dein PandaChef-Konto gilt. Du kannst es
jederzeit in PandaChef unter **Einstellungen → KI-Assistenten verbinden** widerrufen.

In claude.ai (Web, Desktop, Handy) brauchst du dieses Plugin nicht: Füge dort unter **Einstellungen → Connectors**
einen eigenen Connector mit der Adresse `https://www.99pandas.de/mcp` hinzu.

### Daten und Datenschutz

- Das Plugin sendet von sich aus nichts. Claude ruft ein PandaChef-Tool auf, wenn deine Bitte es braucht. Dieser
  Aufruf geht mit den Argumenten, die Claude wählt (etwa ein Rezepttitel oder ein Eintrag der Einkaufsliste), an
  `https://www.99pandas.de/mcp`.
- PandaChef liest und speichert dein Gespräch mit Claude nicht.
- Über diese Verbindung ruft PandaChef kein eigenes KI-Modell auf und erzeugt keine Bilder. Rezepte und Vorschläge
  schreibt Claude selbst, PandaChef prüft und speichert sie.
- `parseRecipeFromSource` ruft die Webseite oder Videobeschreibung ab, die du nennst, um daraus ein Rezept zu lesen.
  `createBringExport` und `createBringDeeplink` erzeugen einen Link für die Einkaufs-App Bring!.
- Datenschutz: <https://www.99pandas.de/datenschutz> · AGB: <https://www.99pandas.de/agb> ·
  Impressum: <https://www.99pandas.de/impressum>

### Hilfe

- Anleitung: <https://www.99pandas.de/funktionen/mcp-anleitung>
- Fragen und Probleme: [Issue anlegen](https://github.com/99panda/pandachef-claude-plugin/issues) oder an die
  Support-Adresse aus dem [Impressum](https://www.99pandas.de/impressum) schreiben.

## License

The files in this repository are licensed under the [MIT License](LICENSE). PandaChef itself, the server and the
PandaChef name and logo are not covered by this license.
