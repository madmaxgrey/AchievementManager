# Achievement Manager

A [Millennium](https://steambrew.app) plugin that adds an **Achievement Manager** button next to *View My Achievements* on a game's page in the Steam library. The button opens a window styled like Steam's own game Properties window, where you can unlock or lock the game's achievements on your Steam account.

- every achievement of the game as a card: icon, name, description, unlock date, **toggle**
- a filter for the list: **All achievements / Unlocked / Locked / Changed**, with counts (a navigation column in the Classic design, a dropdown in the others); search and sort on top
- under each achievement, the share of all players who have it (Steam's public numbers, fetched from Steam's Web API with just the game's app ID)
- a **Stats** view for the game's numeric stats (kills, distance and the like): change a value and press Apply; Steam's own limits for each stat apply
- *Unlock shown* / *Lock shown* for whatever the search and filter currently show
- five **window designs** to pick from in the plugin's settings (**Window design**): Classic, Showcase (a tile grid), Table (selection boxes for bulk changes), Journal (a header with a count for each rarity tier and a two-column list) and Ledger (a plain list with the description and rarity on every row). The Split design from 1.x was replaced; a saved Split choice moves to Journal. The choice applies the next time the window opens.
- **Silent mode** (off by default, switch it on in the plugin settings): unlocks, locks and stat edits are made without Steam showing you as playing the game to your friends. If it does not work for a game, turn it off to use the normal way
- changes are **staged** first; **Apply** asks for a confirmation, then writes them to your Steam account and waits for Steam to confirm the save
- after a successful Apply, the plugin refreshes Steam’s cached achievement data for that game page, so re-locked achievements update without restarting or reloading the Steam UI


## Install

Grab `achievement-manager.star` from the [Releases](https://github.com/madmaxgrey/AchievementManager/releases) page, or build it from this source (see *Building* below).

1. Copy `achievement-manager.star` into Millennium's plugins folder: `<Steam>\millennium\plugins\` on Windows, `~/.local/share/millennium/plugins/` on Linux.
2. Open **Millennium → Plugins**, enable **Achievement Manager**, restart if asked.
3. Open a game's page in your library and click **Achievement Manager**, the button next to *View My Achievements*.


## Notes

> [!IMPORTANT]
> **Windows and Linux.** The plugin detects the system and picks its helper. On Linux the helper is a Python script, so `python3` (3.6 or newer) must be installed on your system. Steam's newer 64-bit Linux client runs inside a container that has no Python of its own; the plugin then starts the helper on your system through Steam's launcher (`steam-runtime-launch-client --host`), so the system `python3` is still the one used.

- It sits next to *View My Achievements* on the game page. If that button is not there, the plugin adds its own button to the achievements section instead.
- Achievement names are shown in Steam's current language when the game's schema has it, English otherwise.
- If the button isn't showing, you can still open the manager for any game with a Steam link. Type this in a browser's address bar or, on Windows, press `Win + R`:

  ```
  steam://achievementmanager/open/<appid>
  ```

  On Linux you can also run it in a terminal:

  ```
  steam steam://achievementmanager/open/<appid>
  ```

  For example, `steam://achievementmanager/open/220` opens the manager for Half-Life 2.

## Building

The plugin is a [Starlight](https://www.npmjs.com/package/@steambrew/starlight) project (`millennium.toml`).

Requirements: [Millennium](https://github.com/SteamClientHomebrew/Millennium) >= v3.6.2 and [Bun](https://bun.com/) >= v1.4.3.

```
git clone https://github.com/madmaxgrey/AchievementManager
cd AchievementManager
bun install
bun run build     # packs achievement-manager.star and installs it into Millennium
```

`bun run dev` watches the source and reloads the plugin while you work.

## Files

```
millennium.toml                      manifest (plugin id, backend, frontend, resources)
backend/main.lua                     load / unload hooks
backend/rpc_functions.lua            am_status / am_apply, helper build + launch
resources/steam_achievement_helper.cs   the Windows Steam client helper for achievements and stats (bundled, compiled on first use)
resources/steam_achievement_helper.py   the Linux Steam client helper, achievements and stats (bundled, run with python3)
frontend/index.tsx                   button injection, the manager window and the Steam stats schema reader
```

## License

MIT — see `LICENSE`. Maintained by [madmaxgrey](https://github.com/madmaxgrey).

## Acknowledgements

The helper follows the approach of [gibbed/SteamAchievementManager](https://github.com/gibbed/SteamAchievementManager) (Steam's stats schema file).
