<p align="center"><img src=".github/description/banner-v2.png" alt="FlowGate Bridge: Lets NPCs, menus and other plugins on your game server send players to another server through your proxy."></p>

<p align="center">
  <a href="https://modrinth.com/plugin/flowgate-bridge"><img src="https://img.shields.io/modrinth/dt/flowgate-bridge?logo=modrinth&label=Modrinth&color=00AF5C" alt=""></a>
  <a href="https://www.spigotmc.org/resources/133640/"><img src="https://img.shields.io/spiget/downloads/133640?logo=spigotmc&label=SpigotMC&color=ED8106" alt=""></a>
  <a href="https://github.com/darkzmaj/FlowGate-Bridge/releases/latest"><img src="https://img.shields.io/github/v/release/darkzmaj/FlowGate-Bridge?logo=github&label=Release&color=24292f" alt=""></a>
  <a href="https://darkzmaj.com/discord"><img src="https://img.shields.io/badge/Discord-darkzmaj.com%2Fdiscord-5865F2?logo=discord&logoColor=white" alt=""></a>
  <a href="https://github.com/darkzmaj/FlowGate-Bridge/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt=""></a>
</p>

<h3 align="center">Lets NPCs, menus and other plugins on your game server send players to another server through your proxy.</h3>

Commands that only exist on the proxy fail with "Unknown command" when an NPC or a menu runs them on the game server. FlowGate Bridge registers those commands on the game server and asks the proxy to move the player. It runs on the game server and works with FlowGate Lite or any BungeeCord or Velocity proxy that handles `Connect` requests.

![Features](.github/description/h-features-v2.png)

- ⌨️ **Server commands on the game server.** Commands such as `/survival` from a simple list in `config.yml`.
- 🧑‍🤝‍🧑 **Works with NPCs and menus.** Citizens NPCs, menus, signs and other plugins that make a player run a command.
- 🎯 **Fixed targets.** Each command always goes to the one server set in the config. Players cannot pick another target.
- 🧯 **Spam limit.** One request per player every 500 ms.
- 🔄 **Reload.** `/flowgate-bridge reload` applies config changes without a restart.
- 🪶 **Small.** No database, no background tasks and no listeners for incoming messages.

![How it works](.github/description/how.gif)

![Supported platforms](.github/description/h-platforms-v2.png)

| Platform | Versions |
| --- | --- |
| **Paper** | 1.21 and newer, including 26.4 (tested on Paper 26.3 and Paper 26.4 build 70 behind BungeeCord and Velocity) |
| **Spigot, Purpur and Folia** | 1.21 and newer. Folia from 1.0.2. Plain Spigot was not tested |
| **Proxy** | BungeeCord, Waterfall, or Velocity with its BungeeCord plugin message channel on. FlowGate Lite is optional |
| **Java** | 21 or newer. Paper 26.3 and 26.4 need Java 25 |

**Not supported:** servers older than 1.21.

![Installation](.github/description/h-install-v2.png)

1. Download `FlowGate-Bridge-1.0.3.jar` from one of the links below.
2. Put it in the `plugins` folder of each game server and restart.
3. List your commands and target servers under `slash-servers` in `config.yml`. With FlowGate Lite, also allow those targets in its `plugin-messages.allowed-connect-servers`.

➡️ Full setup: **[Install guide](https://darkzmaj.com/docs/flowgate-bridge/install/)**

![Commands](.github/description/h-commands-v2.png)

| Command | What it does |
| --- | --- |
| `/<command>` | A route from `slash-servers`: asks the proxy to move you to its target server. |
| `/flowgate-bridge reload` | Reloads `config.yml` and re-registers the route commands. |

🔒 `flowgatebridge.use` (everyone) for route commands, `flowgatebridge.admin` (op) for reload. All commands and permissions: [Commands](https://darkzmaj.com/docs/flowgate-bridge/commands/).

![Privacy](.github/description/h-privacy-v2.png)

FlowGate Bridge opens no network connections of its own. It does not check for updates and sends no statistics. It only sends the target server name to your proxy through the player's own connection.

![Links](.github/description/h-links-v2.png)

| | |
| --- | --- |
| 📖 **Documentation** | [darkzmaj.com/docs/flowgate-bridge/](https://darkzmaj.com/docs/flowgate-bridge/) |
| ⬇️ **Download** | [GitHub](https://github.com/darkzmaj/FlowGate-Bridge/releases/latest) · [Modrinth](https://modrinth.com/plugin/flowgate-bridge) · [SpigotMC](https://www.spigotmc.org/resources/133640/) |
| 💬 **Discord** | [darkzmaj.com/discord](https://darkzmaj.com/discord) |
| 🐛 **Issues** | [github.com/darkzmaj/FlowGate-Bridge/issues](https://github.com/darkzmaj/FlowGate-Bridge/issues) |
| 💻 **Source code** | [github.com/darkzmaj/FlowGate-Bridge](https://github.com/darkzmaj/FlowGate-Bridge) |

[![Need help, found a bug or have an idea? Join our Discord: darkzmaj.com/discord](.github/description/discord-v2.png)](https://darkzmaj.com/discord)

<p align="center">Free and open source under the MIT licence. Made by DarkZmaj.</p>
