# Addon Control Panel (ACP) for Hour of Twilight

Manage your addons in game, without logging out. ACP adds an **AddOns** button to the game menu (press Esc) that opens a list of your addons where you can turn them on and off, load some immediately, and save groups of addons as sets.

![The ACP panel on Hour of Twilight, grouped by name](docs/panel.jpg)

This branch (`hour-of-twilight`) is ACP 3.3.7, the last release for the 3.3.5 client, with these additions:

- A search box and stricter grouping of multi-part addons, from Angelouss's 3.3.5 mod.
- Hour of Twilight support: the AddOns button sits under Settings in HoT's game menu, the per-class addon set follows your archetype, and Blizzard's built-in modules are left out of the list.

## Installing

### With the Hour of Twilight launcher (recommended)

1. Copy this repository's address: `https://github.com/ReynoldsCahoon/addon-control-panel`
2. In the launcher, open **Addons** and go to the **Third Party** tab.
3. Paste the address into the box and click **Add source**.
4. Under **ReynoldsCahoon/addon-control-panel**, click **Install** next to Addon Control Panel.
5. Start the game and make sure ACP is ticked in the AddOns list on the character screen.

The launcher picks the `hour-of-twilight` branch on its own.

![Adding ACP as a third-party source in the Hour of Twilight launcher](docs/launcher.png)

### Manual install

1. On this page, click **Code**, then **Download ZIP**.
2. Extract it and rename the folder to `ACP`.
3. Move the `ACP` folder into `Interface/AddOns` inside your Hour of Twilight game folder.
4. Restart the game and make sure ACP is ticked in the AddOns list on the character screen.

## Using the panel

Open it with **Esc, then AddOns**, or type `/acp`.

- **Checkbox**: turns an addon on or off. Changes take effect after a reload (the **ReloadUI** button).
- **Load**: loads a load-on-demand addon right away, without a reload.
- **Star**: protects an addon. Protected addons are skipped by **Disable All**, and are turned back on (with a reload prompt) if they were found off at login.
- **Search**: filters the list by folder name or title as you type. Esc clears it.
- **Sort menu** (top of the panel): Default, Titles, Author, Ace2 (by category), Separate LOD List, or Group By Name.
- **Collapse buttons**: fold multi-part addons (for example all `Details_` or `ElvUI_` parts) under one heading.
- **Hover** an addon to see its author, version, memory use, dependencies and status.

### Dependencies

With **Recurse** ticked, turning an addon on also turns on the addons it needs.

- **Shift-click** a checkbox to do the opposite of the Recurse setting for that click.
- **Ctrl-click** a checkbox to also turn on (or skip) the addon's load-on-demand parts for that click.

### Sets

The **Sets** button saves and restores groups of enabled addons:

- **Set 1 to 10**: your own sets. Save, Load, Add to current selection, Remove from current selection, or Rename.
- **Archetype set**: one set per archetype, named after your current archetype (Timewalker before your first talent point).
- **Default**: the addons that were on when the interface last loaded.

## Commands

| Command | What it does |
|---|---|
| `/acp` | Open the panel. |
| `/acp group <addon> <group>` | Show an addon under a group heading of your choice. `<addon>` is its folder name. |
| `/acp ungroup <addon>` | Remove a grouping you set with `/acp group`. |
| `/acp groups` | List the groupings you have set. |
| `/acp norecurse` | Switch whether turning an addon on also turns on the addons it needs (same as the Recurse box). |
| `/acp nochildren` | Switch whether turning an addon on also turns on its load-on-demand parts. Off by default. |

## For addon authors

ACP groups addons by these `.toc` fields:

- `## X-Part-Of: <Family>` puts the addon under the `<Family>` heading.
- `## X-Min-Interface` and `## X-Max-Interface` mark which client versions the addon supports; ACP shows this in the tooltip.

## Credits

ACP is by Sylvanaar, based on rMCP by Rophy and MCP by Saien. Search and grouping by Angelouss. Hour of Twilight changes by [ReynoldsCahoon](https://github.com/ReynoldsCahoon). Upstream: [sylvanaar/addon-control-panel](https://github.com/sylvanaar/addon-control-panel) (MIT licence).
