# BlueLua Documentation

Official documentation for **BlueLua**, the free and open source plugin that turns Lua into your server's scripting system.

Write a file, reload it, play. No restarts, nothing to compile. Use single script files for quick ideas, or project folders that connect to each other for bigger ones.

```lua
on("player.join", function(event)
  event.player:send("<aqua>Welcome, " .. event.player.name .. "!")
end)

command("heal", function(ctx)
  ctx.player:heal()
  ctx:reply("<green>Healed!")
end)
```

## Highlights

- **Instant reload**: a script that fails to load never replaces the version that is running
- **Scripts and projects**: one file for a small idea, a folder with modules and dependencies for a big one
- **Over 100 events**: players, blocks, entities, inventories, worlds and your own custom events
- **Commands**: typed arguments, subcommands, cooldowns, permissions and tab completion
- **Interface**: chest menus, sidebars, boss bars, holograms, NPCs, Bedrock forms and dialogs
- **Storage**: persistent data with no setup, plus SQLite and MySQL
- **`wait` anywhere it makes sense**: pause a handler without blocking the server
- **Sandboxed**: scripts have instruction and memory limits, and no access to the machine
- **Stable API**: updates only add to it, so your scripts keep working
- **Folia support**

## Documentation Sections

### Getting Started
- [First Steps](first-steps.md) - Requirements, installation, and your first script
- [Scripts & Projects](scripts-projects.md) - Files, loading, reloading and connecting projects

### Writing Scripts
- [Events](events.md) - Reacting to the game, and the full event list
- [Custom Commands](custom-commands.md) - Arguments, subcommands and cooldowns
- [Tasks & Waiting](tasks.md) - Delays, timers and `wait`
- [Storage & Data](storage.md) - Persistent data, settings files and databases
- [Menus & Interface](interface.md) - Menus, sidebars, holograms, NPCs, forms and more
- [Integrations](integrations.md) - Vault, PlaceholderAPI, HTTP and proxies

### Reference
- [Lua API](lua-api.md) - Every function, field and method
- [Commands & Permissions](commands-permissions.md)
- [Configuration](configuration.md) - `settings.yml` tour
- [Common Issues](common-issues.md)

## Requirements

- **Server**: Spigot 1.18.2 to 26.4.1 (Paper, Purpur, Folia and other forks supported)
- **Java**: 17 or higher
- **Internet access on first startup**: the plugin downloads its runtime libraries once

## Optional Dependencies

| Plugin | What it adds |
|--------|--------------|
| **Vault** | The `economy` and `permissions` functions |
| **PlaceholderAPI** | Your own placeholders, and reading those of other plugins |
| **Floodgate** + **Geyser** | Native forms for Bedrock players |

## Support

- Discord: [Blueva Development](https://discord.gg/CRFJ32NdcK)
- Source code: [GitHub](https://github.com/BluevaDevelopment/BlueLua)
