<div align="center">

<img src="assets/banner.svg" alt="Achievement Manager" width="100%" />

### Unlock or lock your Steam achievements right from the library

A [Millennium](https://steambrew.app) plugin that adds an **Achievement Manager** button next to *View My Achievements* on a game's page. It opens a window styled like Steam's own Properties window.

<p>
  <img src="https://img.shields.io/github/v/release/madmaxgrey/AchievementManager?style=for-the-badge&color=22d3ee&labelColor=0b0f1a" />
  <img src="https://img.shields.io/github/stars/madmaxgrey/AchievementManager?style=for-the-badge&color=22d3ee&labelColor=0b0f1a" />
  <img src="https://img.shields.io/github/license/madmaxgrey/AchievementManager?style=for-the-badge&color=22d3ee&labelColor=0b0f1a" />
  <img src="https://img.shields.io/badge/Windows%20%7C%20Linux-0b0f1a?style=for-the-badge&logo=steam&logoColor=white" />
</p>

[**Features**](#-features) · [**Designs**](#-window-designs) · [**Install**](#-install) · [**Notes**](#-notes) · [**Building**](#-building)

</div>

---

## ✨ Features

**Manage achievements**
- Every achievement of the game as a card: icon, name, description, unlock date and a **toggle**
- Filter the list by **All achievements / Unlocked / Locked / Changed**, with counts. Search and sort sit on top
- **Unlock shown** / **Lock shown** act on whatever the search and filter currently show
- The share of all players who have each achievement is shown underneath it (Steam's public numbers, fetched from Steam's Web API with just the game's app ID)

**Stats**
- A **Stats** view for the game's numeric stats (kills, distance and the like): change a value and press Apply. Steam's own limits for each stat apply

**Safe by design**
- Changes are **staged** first. **Apply** asks for a confirmation, writes them to your Steam account and waits for Steam to confirm the save
- After a successful Apply, the plugin refreshes Steam's cached achievement data for that game page, so re-locked achievements update without restarting or reloading the Steam UI
- **Silent mode** (off by default, switch it on in the plugin settings): unlocks, locks and stat edits are made without Steam showing you as playing the game to your friends. If it does not work for a game, turn it off to use the normal way

## 🎨 Window designs

Pick one in the plugin's settings under **Window design**. The choice applies the next time the window opens.

| Design | What it looks like |
| :-- | :-- |
| **Classic** | A navigation column for the filter |
| **Showcase** | A tile grid |
| **Table** | Selection boxes for bulk changes |
| **Journal** | A header with a count for each rarity tier and a two-column list |
| **Ledger** | A plain list with the description and rarity on every row |

> The Split design from 1.x was replaced. A saved Split choice moves to Journal. In every design except Classic the filter is a dropdown.

## 📦 Install

Grab `achievement-manager.star` from the [**Releases**](https://github.com/madmaxgrey/AchievementManager/releases) page, or build it from this source (see [Building](#-building)).

1. Copy `achievement-manager.star` into Millennium's plugins folder:

   | System | Path |
   | :-- | :-- |
   | Windows | `<Steam>\millennium\plugins\` |
   | Linux | `~/.local/share/millennium/plugins/` |

2. Open **Millennium → Plugins**, enable **Achievement Manager**, restart if asked.
3. Open a game's page in your library and click **Achievement Manager**, the button next to *View My Achievements*.

## 📝 Notes

> [!IMPORTANT]
> **Windows and Linux.** The plugin detects the system and picks its helper. On Linux the helper is a Python script, so `python3` (3.6 or newer) must be installed on your system. Steam's newer 64-bit Linux client runs inside a container that has no Python of its own; the plugin then starts the helper on your system through Steam's launcher (`steam-runtime-launch-client --host`), so the system `python3` is still the one used.

- It sits next to *View My Achievements* on the game page. If that button is not there, the plugin adds its own button to the achievements section instead
- Achievement names are shown in Steam's current language when the game's schema has it, English otherwise

<details>
<summary><b>Button not showing? Open the manager with a Steam link</b></summary>

<br>

Type this in a browser's address bar or, on Windows, press `Win + R`:

```
steam://achievementmanager/open/<appid>
```

On Linux you can also run it in a terminal:

```
steam steam://achievementmanager/open/<appid>
```

For example, `steam://achievementmanager/open/220` opens the manager for Half-Life 2.

</details>

## 🔨 Building

The plugin is a [Starlight](https://www.npmjs.com/package/@steambrew/starlight) project (`millennium.toml`).

**Requirements:** [Millennium](https://github.com/SteamClientHomebrew/Millennium) >= v3.6.2 and [Bun](https://bun.com/) >= v1.4.3.

```
git clone https://github.com/madmaxgrey/AchievementManager
cd AchievementManager
bun install
bun run build     # packs achievement-manager.star and installs it into Millennium
```

`bun run dev` watches the source and reloads the plugin while you work.

<details>
<summary><b>📁 Project files</b></summary>

<br>

```
millennium.toml                         manifest (plugin id, backend, frontend, resources)
backend/main.lua                        load / unload hooks
backend/rpc_functions.lua               am_status / am_apply, helper build + launch
resources/steam_achievement_helper.cs   the Windows Steam client helper for achievements and stats (bundled, compiled on first use)
resources/steam_achievement_helper.py   the Linux Steam client helper, achievements and stats (bundled, run with python3)
frontend/index.tsx                      button injection, the manager window and the Steam stats schema reader
```

</details>

## 📄 License

MIT, see `LICENSE`. Maintained by [madmaxgrey](https://github.com/madmaxgrey).

## 🙏 Acknowledgements

The helper follows the approach of [gibbed/SteamAchievementManager](https://github.com/gibbed/SteamAchievementManager) (Steam's stats schema file).

<div align="center">

<img src="assets/footer.svg" alt="" width="100%" />

</div>
