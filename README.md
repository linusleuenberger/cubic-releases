# Cubic

Cubic is a Minecraft: Java Edition client with its own launcher and a self-hosted cosmetics platform. It is a solo project from Switzerland, in development since October 2026.

**Status:** In active development. There are no public downloads yet.

## Preview

Screenshots of the Cubic Launcher (German interface, with sample data). In-game screenshots will follow later.

| Home | Home (dark) |
| --- | --- |
| ![Cubic Launcher home screen](screenshots/launcher-start.png) | ![Cubic Launcher home screen in dark mode](screenshots/launcher-start-dark.png) |

| Instances | Modrinth browser |
| --- | --- |
| ![Cubic Launcher instances](screenshots/launcher-instances.png) | ![Cubic Launcher Modrinth browser](screenshots/launcher-modrinth.png) |

## What Cubic is made of

**Cubic Launcher** (Windows; Tauri, React, TypeScript, Rust)

- Installs and starts Minecraft, including the Java runtime, libraries and assets
- Separate instances with their own mods, configs and worlds
- Fabric, Quilt, Forge and NeoForge
- Microsoft sign-in through the official login flow, multiple accounts
- Mod, resource pack, shader and modpack browser (Modrinth) with compatibility and dependency checks
- Launcher updates are delivered from Cubic's own update server

**Cubic Client** (Fabric mod for Minecraft 26.3)

- Modular HUD with a drag-and-drop editor and profiles (PvP, Performance, Vanilla, Survival, custom)
- Minimap with radar and selectable map styles
- Performance features aimed at low-end laptops
- German and English
- Deliberately no modules that give an unfair advantage in multiplayer

**Cubic Cosmetics**

- Multiplayer cosmetics (capes, elytra, hats and more) that other Cubic players can see
- 3D preview of cosmetics in the client
- Self-hosted platform at [cubic-cosmetics.duckdns.org](https://cubic-cosmetics.duckdns.org) with an admin CMS for managing the catalogue

## Source code

The source code is not open source yet, because the project is still in development. The plan is to open it after the first public release.

## This repository

Public releases of Cubic will be published here.

---

Cubic uses official Microsoft authentication and requires a valid Minecraft license. Cubic is an unofficial project and is not affiliated with Microsoft or Mojang Studios.
