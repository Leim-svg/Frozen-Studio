# Frozen Studio

Minecraft plugins for Frozen Studio servers.

## FrozenHomes

FrozenHomes is a Paper plugin for saving, renaming, visiting, and deleting player homes through Minecraft dialogue screens or commands.

### Features

- Three home slots for each player by default; administrators can use the configured maximum.
- Set a home from the dialogue, then rename, teleport to, or delete it.
- Use home names with letters, numbers, spaces, underscores, or hyphens (up to 16 characters).
- Teleports have a five-second countdown by default. Movement or damage cancels the countdown.
- Configure countdown messages, sounds, success feedback, and what happens after setting a home.
- Saved homes keep their slots when the plugin is updated.

### Download and install

1. Download [FrozenHomes 1.5.0](https://github.com/Leim-svg/Frozen-Studio/releases/download/v1.5.0/FrozenHomes.jar) or get the [latest release](https://github.com/Leim-svg/Frozen-Studio/releases/latest).
2. Put `FrozenHomes.jar` in your Minecraft server's `plugins` folder.
3. Restart the server.

### Compatibility

- Paper 1.21.x and Paper 26.x.
- Paper 1.21.7 and newer use native dialogue screens. Earlier Paper 1.21 builds use clickable chat controls.
- Compiled for Java 21 bytecode. Paper 26.1 and newer require Java 25.

### Commands

- `/home` — open the home dialogue (`/homes` is an alias).
- `/home <name>` — teleport directly to a saved home.
- `/sethome [name]` — save your current location.
- `/delhome <name>` — delete a saved home (`/deletehome` is an alias).
- `/home reload` — reload the plugin configuration and home data.

### Permissions

- `frozenhome.use` — use the home commands (enabled for everyone by default).
- `frozenhome.limit.<number>` — set a player's home limit, such as `frozenhome.limit.10`.
- `frozenhome.admin` — administrator access and the configured maximum home limit (operators by default).
- `frozenhome.reload` — reload configuration and home data (operators by default).

Edit `plugins/FrozenHome/config.yml` to change home limits, countdowns, dialogue behavior, sounds, and messages. Run `/home reload` to apply configuration changes without restarting.
