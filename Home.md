# Duna Mod Manager

**Native Linux mod manager built to keep complex modlists working.**

Duna Mod Manager (DMM) is built for Linux desktop PCs and handhelds, with touch-friendly controls
for Steam Deck. It supports 99 games out of the box—plus easy-to-write game configs with no coding
required—along with automatic archive layout fixes, saved Mod Recipes, built-in version switching,
separate mod profiles, dependency checks, and guided crash bisection.

![Duna Mod Manager main window showing a populated mod library, active game sidebar, and mod details pane](https://raw.githubusercontent.com/dunarand/dunamodmanager/main/docs/wiki/images/dmm-modlist-mod-details.png)

## Start here

1. [Install DMM](https://github.com/dunarand/dunamodmanager/wiki/Installation-Guide) on your Linux desktop (AppImage recommended), see
   [AppImage Desktop Integration](https://github.com/dunarand/dunamodmanager/wiki/AppImage-Desktop-Integration) if you don't use an AppImage
   manager, or follow the [Steam Deck setup](https://github.com/dunarand/dunamodmanager/wiki/Steam-Deck-Setup).
2. Follow the [first mod quickstart](https://github.com/dunarand/dunamodmanager/wiki/Quickstart-Tutorial) to add a game, import or download a
   mod, enable it, and launch the game.
3. Connect your Nexus account if you want downloads and metadata from Nexus Mods.
   [Nexus Mods setup](https://github.com/dunarand/dunamodmanager/wiki/Nexus-Mods-Integration)

Find your game in [Supported Games](https://github.com/dunarand/dunamodmanager/wiki/Supported-Games) for deployment, loader, and Proton notes.

## Use DMM

- [Managed Games](https://github.com/dunarand/dunamodmanager/wiki/Managed-Games) covers adding installations, switching games, and launching.
- [Mod Library](https://github.com/dunarand/dunamodmanager/wiki/Managing-Mods) explains mod states, filters, and file inspection.
- [Downloads](https://github.com/dunarand/dunamodmanager/wiki/Downloads) explains the queue and what to do when an archive is ready.
- [Mod Profiles](https://github.com/dunarand/dunamodmanager/wiki/Mod-Profiles) covers saving, editing, switching, and exporting loadouts.
- [Modding Tools](https://github.com/dunarand/dunamodmanager/wiki/Modding-Tools-Guide) explains how to run native and Proton tools.
- [Appearance and Accessibility](https://github.com/dunarand/dunamodmanager/wiki/Appearance) covers themes and mod-list columns.
- [Application Updates](https://github.com/dunarand/dunamodmanager/wiki/Application-Updates) explains release checks and upgrades.
- [Activity Feed](https://github.com/dunarand/dunamodmanager/wiki/Activity-Feed) shows where to review events and update notifications.
- [Mod Analytics](https://github.com/dunarand/dunamodmanager/wiki/Mod-Analytics) covers library charts and shareable loadout cards.

## Fix a problem

| What you see | Where to start |
| --- | --- |
| Two enabled mods supply the same file, or deployed files need repair | [Deployment Health](https://github.com/dunarand/dunamodmanager/wiki/Deployment-Health) |
| A patch or plugin needs a different load position | [Deploy Order](https://github.com/dunarand/dunamodmanager/wiki/Deploy-Order) |
| A prerequisite is missing or disabled | [Dependency Analyzer](https://github.com/dunarand/dunamodmanager/wiki/Dependency-Analyzer) |
| You need to trace relationships between mods | [Dependency Graph](https://github.com/dunarand/dunamodmanager/wiki/Dependency-Graph) |
| A loader or game reported an error | [Game Log Parser](https://github.com/dunarand/dunamodmanager/wiki/Game-Log-Parser) |
| A modded game crashes, and you need a guided investigation | [Game Troubleshooting](https://github.com/dunarand/dunamodmanager/wiki/Game-Troubleshooting-Guide) |
| DMM reports an error while downloading, staging, or deploying | [Application Logs](https://github.com/dunarand/dunamodmanager/wiki/Application-Logs) |
| DMM itself has rendering or icon issues | [DMM Troubleshooting](https://github.com/dunarand/dunamodmanager/wiki/DMM-Troubleshooting-Guide) |

For installation and storage questions, see the [FAQ](https://github.com/dunarand/dunamodmanager/wiki/FAQ) and
[Multi-Drive Staging](https://github.com/dunarand/dunamodmanager/wiki/Multi-Drive-Staging). To report a DMM problem, use the
[GitHub issue tracker](https://github.com/dunarand/dunamodmanager/issues).

## Reference and contributing

- [CLI Reference](https://github.com/dunarand/dunamodmanager/wiki/CLI-Reference) covers launch commands, read-only inspection, logs, and updates.
- [Game Config Schema](https://github.com/dunarand/dunamodmanager/wiki/Game-Config-Schema) and [Plugin Archetypes](https://github.com/dunarand/dunamodmanager/wiki/Plugin-Archetypes-Guide)
  explain how to add game support.
- [Troubleshooter Schema](https://github.com/dunarand/dunamodmanager/wiki/Troubleshooter-Schema) explains how to write game diagnostics.
- [Contributing](https://github.com/dunarand/dunamodmanager/wiki/Contributing), [Architecture](https://github.com/dunarand/dunamodmanager/wiki/Architecture),
  [Development Harness](https://github.com/dunarand/dunamodmanager/wiki/Development-Harness), and [Docker Development](https://github.com/dunarand/dunamodmanager/wiki/Docker-Dev-Environment)
  cover working on DMM itself.
