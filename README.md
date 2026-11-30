# Frozen Studio

Minecraft plugins for Frozen Studio servers. Downloads are organized by plugin as separate GitHub releases; each release includes the `.jar` to install.

## Plugin catalog

### FrozenHomes

A Paper plugin for saving, renaming, visiting, and deleting player homes through Minecraft dialogue screens or commands.

- Three home slots per player by default, with configurable limits.
- Set, rename, visit, and delete homes.
- Five-second teleport countdown by default; movement or damage cancels it.
- Configure messages, sounds, success feedback, and dialogue behavior.
- Paper 1.21.x and Paper 26.x. Paper 26.1+ requires Java 25.

**Download:** [FrozenHomes 1.5.0](https://github.com/Leim-svg/Frozen-Studio/releases/download/v1.5.0/FrozenHomes.jar)

**Commands:** `/home`, `/home <name>`, `/sethome [name]`, `/delhome <name>`, and `/home reload`. Aliases: `/homes`, `/deletehome`.

**Permissions:** `frozenhome.use`, `frozenhome.limit.<number>`, `frozenhome.admin`, and `frozenhome.reload`.

### FrozenRTP

A Paper random-teleport plugin with a three-row menu for the Overworld, Nether, and End.

- Configure each world's center, radius, minimum radius, and world name.
- Default maximum radii: 5,000 blocks in the Overworld, 1,000 in the Nether, and 100 in the End.
- Five-second teleport delay and ten-second cooldown by default.
- Countdown cancels on movement or damage by default.
- Paper API 1.21.4 and Java 21.

**Download:** [FrozenRTP 1.0.0](https://github.com/Leim-svg/Frozen-Studio/releases/download/FrozenRTP-v1.0.0/FrozenRTP.jar)

**Commands:** `/rtp` and `/rtp reload`. Aliases: `/randomteleport`, `/wild`.

**Permissions:** `frozenrtp.use`, `frozenrtp.reload`, `frozenrtp.bypass.cooldown`, and `frozenrtp.bypass.delay`.

### FrozenTS — Coming soon

FrozenTS is planned for this hub. Its project files and feature details are not available here yet.

## Install a plugin

1. Download the `.jar` from that plugin's release link above.
2. Place it in your Minecraft server's `plugins` folder.
3. Restart the server.

For a newer version, choose the release for the plugin you want; the repository's newest release may belong to a different plugin.
