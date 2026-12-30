# Getting Started

This guide walks you through installing Blue Arcade and creating your first dynamic arena.

## Purchase the Plugin

Download Blue Arcade from one of the official stores:

- [Blueva Store](https://blueva.net/store/blue-arcade)
- [BuiltByBit](https://builtbybit.com/resources/blue-arcade-8-minigames-party-games.28272/)
- [Polymart](https://polymart.org/product/4146/blue-arcade)
- [Spigot](https://www.spigotmc.org/resources/blue-arcade-2-14-minigames-in-1-plugin-new-block-party.111961/)

## Server Requirements

Before installing, make sure your server meets these requirements:

- **Spigot** or any fork (Paper, Purpur, etc.)
- **Minecraft 1.18** or newer
- **Java 17** or higher
- **2–4 GB RAM** minimum (excluding other plugins and players)

### Folia

Folia is supported since 3.7.0 and requires **Folia 26.1 or newer**. On older versions the plugin disables itself without changing anything.

- [Virtual arenas](virtual-arenas.md) are not available on Folia yet and stay disabled there.
- Static arenas from older versions have to be [converted on Paper first](dynamic-arenas.md#on-folia).

## Installation

1. **Stop your server** if it is running.
2. **Download** the plugin JAR from your purchase location.
3. **Place** the JAR in your server's `plugins/` folder.
4. **Start** the server. Required libraries are downloaded automatically on first startup.
5. **Set the main lobby** with `/baa setmainlobby`.

That is it - the plugin is now installed. To change the server name, colors or texts, see [Languages & Global Values](languages.md).

## License

If you bought or downloaded the plugin from the [Blueva Store](https://blueva.net/store), your license key is already filled in and there is nothing for you to do.

If you bought it anywhere else (BuiltByBit, PixelEast, Polymart, etc.), the key starts empty and the plugin reminds you in the console every time it starts. To obtain and activate your license:

1. Create a free account at [blueva.net](https://blueva.net/register), or sign in if you already have one.
2. Open your [account settings](https://blueva.net/account?tab=settings) and find the **License** section.
3. Click **Show**, then **Copy** to copy your license key.
4. Paste the key into the `license.key` field of `plugins/BlueArcade3/license.yml` and restart the server.

```yaml
license:
  key: "your-license-key"
```

> **Note:** The product will be permanently linked to the Blueva account used during activation. Once linked, it cannot be transferred or linked to a different Blueva account.

- The same key works for every Blueva product you own.
- Your license can be used from up to **six different IP addresses**, with no limit on the number of servers running under each IP. Authorized IPs can be viewed and managed from your account settings.
- If your key is lost or compromised, you can replace it from the same page and paste the new one into `license.yml`. The old key stops working everywhere at once.
- Do not edit the `purchase` block in `license.yml`. It is filled in by the store you downloaded from and is only used to confirm your purchase.

For help, visit [blueva.net/support](https://blueva.net/support).

## Install Minigame Modules

Blue Arcade uses a modular system. Minigames must be installed separately.

### In-Game Installation (Recommended)

Use the built-in module store:

```
/baa module store download [module_id]
```

**Examples:**
```
/baa module store download spleef
/baa module store download race
/baa module store download tnt_run
```

### Manual Installation

1. Download the module file (`.bamodule`) from the [Blueva Store](https://blueva.net/store).
2. Place it in `plugins/BlueArcade3/modules/`.
3. Run `/baa module load [module_id]` or restart the server.

Installed modules are updated automatically. See [Universal Modules](universal-modules.md) for updates and permissions.

## First Arena Setup

Blue Arcade creates **dynamic arenas by default**. Each match runs in a fresh temporary world copied from a template you build. This removes the need for manual world regeneration and is the recommended approach. There is also an experimental [virtual arena](virtual-arenas.md) type for compatible Paper servers.

Since 3.6.0, setup commands use a **contextual syntax**: you select the arena once and stop repeating IDs. The classic syntax with IDs in every command still works; see [Commands & Permissions](commands-permissions.md).

### 1. Set the Main Lobby

Stand at your main lobby location and run:

```
/baa setmainlobby
```

This is where players teleport after leaving an arena.

### 2. Create an Arena

Choose a mode:

- **Standalone**: single minigame per arena
- **Party**: multiple minigames with rounds and voting (recommended)

```
/baa arena create [id] <standalone|party>
```

**Examples:**
```
/baa arena create 1 party
/baa arena create 2 standalone
```

Without a type the arena is dynamic.

When you create a dynamic arena, the plugin creates a temporary void world (`ba-temporal-<id>-lobby`) and teleports you into it in Creative mode. Build your waiting lobby there.

### 3. Configure the Arena

```
/baa arena select [id]                # Select it once; commands below apply to it
/baa arena name [name]                # Set display name
/baa arena lobby set                  # Set waiting lobby spawn
/baa arena players min [amount]       # Set minimum players (0 = admin-managed, otherwise 2+)
/baa arena players max [amount]       # Set maximum players (2+)
/baa arena rounds [number]            # Set rounds (3-15, party mode only)
```

### 4. Add Minigames

```
/baa game add [minigame]
```

**Examples:**
```
/baa game add spleef
/baa game add block_party
```

When you add a minigame to a dynamic arena, the plugin saves the lobby template, creates a new temporary world for that minigame (`ba-temporal-<id>-<minigame>`), and teleports you into it. Build the map there.

### 5. Configure Each Minigame

All minigames share common setup steps. Each module may add its own steps.

#### Get the Magic Stick

```
/baa stick
```

#### Set Boundaries

- Left-click to set position 1
- Right-click to set position 2
- Save with `/baa game bounds set`

#### Add Spawn Points

```
/baa game spawn add
```

Add at least as many spawns as your arena's max players. Saved spawns show a private hologram and a colored beacon beam while you edit, visible only to you.

#### Set Duration

```
/baa game time [seconds]
```

#### Enable the Minigame

```
/baa game enable
```

For dynamic arenas, enabling a minigame zips the temporary world as the template for that game and returns you to the lobby.

### 6. Enable the Arena

Once all minigames are configured:

```
/baa arena enable
```

For dynamic arenas, this saves the final lobby template and enables the arena.

## Quick Reference

| Action | Command |
|--------|---------|
| Set main lobby | `/baa setmainlobby` |
| Create arena | `/baa arena create [id] <standalone\|party>` |
| Select arena | `/baa arena select [id]` |
| Set arena name | `/baa arena name [name]` |
| Set arena lobby | `/baa arena lobby set` |
| Set player limits | `/baa arena players min [n]` / `max [n]` |
| Add minigame | `/baa game add [minigame]` |
| Set bounds | `/baa game bounds set` |
| Add spawn | `/baa game spawn add` |
| Enable minigame | `/baa game enable` |
| Enable arena | `/baa arena enable` |
| View arena info | `/baa info [id]` |
| Setup checklist | `/baa arena status` |
| List arenas | `/baa list` |

## Troubleshooting

**"Arena already exists"**
- Use a different ID number.
- Check existing arenas with `/baa list`.

**"Cannot enable arena. Complete the configuration first"**
- You need at least one enabled minigame.
- Check with `/baa info [id]`.

**"Add at least X spawns"**
- Add more spawn points with `/baa game [id] [minigame] spawn add`.
- You need spawns equal to or greater than max players.

**"Both positions must be in the same world"**
- Clear selection with `/baa clearselection`.
- Select both positions in the same world.

**Falling into the void during setup**
- Dynamic setup worlds are void worlds. Build a floor or platform before moving around.

**World inventory plugins overwrite waiting-room items**
- Blue Arcade now delays inventory handling so world-inventory plugins can save the previous state first. If issues persist, make sure you are on the latest version.
