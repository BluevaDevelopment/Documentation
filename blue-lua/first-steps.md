# Getting Started

## Download the Plugin

BlueLua is free. Download it from [blueva.net](https://blueva.net). There is no license key to activate.

## Server Requirements

- **Spigot** or any fork (Paper, Purpur, Folia, etc.). Paper is recommended: a few events only exist there
- **Minecraft 1.18.2 to 26.4.1**: one JAR works on every supported version
- **Java 17** or higher
- **Internet access on first startup**: the plugin downloads its runtime libraries once

## Installation

1. Stop the server
2. Drop the JAR into `plugins/`
3. Start the server
4. Run `/bl status` to check that everything loaded

## Your First Script

Create `plugins/BlueLua/scripts/greeter.lua`:

```lua
on("player.join", function(event)
  event.player:send("<green>Welcome, " .. event.player.name .. "!")
end)

command("spawn", { description = "Back to spawn", players_only = true }, function(ctx)
  ctx.player:teleport(ctx.player.world.spawn_location)
  ctx:reply("<gray>Off you go.")
end)
```

Load it:

```
/bl reload greeter
```

That is the whole cycle: edit the file, run `/bl reload greeter`, see the change. If you made a mistake, the error tells you the file and line, and the previous version keeps running.

`/bl new <name>` creates a script from a template and loads it for you.

### Reload as you save

```
/bl watch on
```

Scripts now reload by themselves a moment after you save them. It lasts until the server restarts; set `watch: true` in `settings.yml` to keep it.

### Try a line of code

```
/bl run players.count()
```

`/bl run` executes Lua straight away and shows the result. In game, `player` is you.

## The Bundled Examples

A new server starts with working examples to read and change:

| Example | What it shows |
|---------|---------------|
| `scripts/welcome.lua` | An event and a command in one small file |
| `projects/coinshop` | Coins for mining, a `/shop` menu, `/coins` with subcommands, a settings file |
| `projects/ranks` | A second project that spends the coins of the first |

Do not want one? Delete it and run `/bl reload`, or run `/bl disable <name>`. They are only created when the `scripts` folder does not exist yet.

## Where Things Live

```
plugins/BlueLua/
├── settings.yml            # plugin settings
├── scripts/                # one .lua file per script
├── projects/<name>/        # one folder per project
├── data/<name>/            # what each script has stored
└── types/bluelua.d.lua     # completion for your editor
```

## Editor Completion

The plugin writes `types/bluelua.d.lua` on every start, describing the whole API of the version you are running.

In **Visual Studio Code**:

1. Install the **Lua** extension by sumneko
2. Open the `plugins/BlueLua` folder
3. Create `.luarc.json` in it:

```json
{
  "workspace.library": ["types"]
}
```

You get completion, parameter hints and a warning when a name does not exist.

## Next Steps

- [Scripts & Projects](scripts-projects.md) - how files load and when to use a project
- [Events](events.md) - everything you can react to
- [Custom Commands](custom-commands.md) - commands with real arguments
