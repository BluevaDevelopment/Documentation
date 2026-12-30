# Scripts & Projects

There are two ways to organise your code:

| | Script | Project |
|---|---|---|
| **Where** | `scripts/<name>.lua` | `projects/<name>/` |
| **Files** | One | As many as you like |
| **`require`** | No | Yes |
| **Share functions with others** | No | Yes, with `export` |
| **Good for** | A command, a few events | A shop, a minigame, an economy |

Names use `a-z`, `0-9`, `_` and `-`, up to 48 characters, and are unique across scripts and projects.

Every script and project is isolated: it has its own globals, its own data and its own commands. A global in one is invisible to the rest.

> Subfolders inside `scripts/` are not loaded. To keep a file without loading it, start its name with `-`, as in `-old-shop.lua`.

---

## Projects

```
projects/bank/
├── project.yml
├── settings.yml        # optional, read with config.load()
├── main.lua            # runs when the project loads
└── lib/
    └── format.lua      # require("lib.format")
```

Create one with `/bl new bank project`.

### project.yml

Every key is optional. An unknown key is an error, so a typo does not go unnoticed.

```yaml
api: 1
version: "1.0"
description: Coins for everybody.
main: main.lua
depends: [database]
optional: [ranks]
```

| Key | Default | Meaning |
|-----|---------|---------|
| `api` | `1` | API level the project is written for |
| `version` | empty | Shown in `/bl info`, readable as `script.version` |
| `description` | empty | Shown in `/bl info` |
| `main` | `main.lua` | The file that runs |
| `depends` | none | Projects that must be loaded first. Without them this one does not load |
| `optional` | none | Projects loaded first if they are there |

### Splitting code into files

Only `main.lua` runs by itself. Any other file runs when somebody asks for it with `require`, and only once: later calls get back what the first one returned.

```lua
-- lib/format.lua
local format = {}

function format.coins(amount)
  return "<gold>" .. text.number(amount) .. " coins"
end

return format
```

```lua
-- main.lua
local format = require("lib.format")

command("price", function(ctx)
  ctx:reply(format.coins(1500))
end)
```

Folders are separated with dots. Two files that require each other raise an error.

---

## Connecting Projects

A project publishes functions with `export`, once, while it loads:

```lua
-- projects/bank/main.lua
local accounts = store.map("accounts")

export({
  balance = function(player)
    return accounts:get(player.uuid, 0)
  end,
  add = function(player, amount)
    return accounts:increment(player.uuid, amount)
  end,
})
```

Another one lists it in `depends` and reaches it with `use`:

```yaml
# projects/rewards/project.yml
depends: [bank]
```

```lua
-- projects/rewards/main.lua
local bank = use("bank")

on("player.advancement", function(event)
  bank.add(event.player, 10)
  event.player:send("<gold>+10 coins")
end)
```

Good to know:

- What `use` returns stays valid when the other project reloads. There is no need to reload yours
- It is read only
- Tables are copied when they cross from one project to the other. Players, entities, blocks and items pass as they are
- Exported functions cannot `wait`

### Optional projects

`use` returns `nil` when an optional project is not there:

```lua
local ranks = use("ranks")

if ranks then
  log.info("Ranks found")
end
```

### Custom events

When you only need to announce something, [custom events](events.md#custom-events) work between any scripts, with no dependency.

---

## How Loading Works

1. Dependencies go first, then alphabetical order
2. Every `.lua` file is compiled. A syntax error stops here
3. The main file runs. Events, commands, tasks and menus it creates are prepared, not active yet
4. If it finished without errors, everything becomes active and `script.load` fires
5. `server.ready` fires once the server is fully up, or right after `script.load` if it already was

The main file cannot `wait`, and neither can anything that needs to, such as `http` or a database query. Start that work from `script.load`:

```lua
on("script.load", function()
  wait("2s")
  log.info("Two seconds later")
end)
```

## How Reloading Works

The new version is prepared **while the old one keeps running**. If it fails, nothing changes in game and the error is reported.

If it works, the old version is closed and everything it created disappears: events, commands, tasks, menus, holograms, NPCs, boss bars, sidebars and recipes. You never have to clean up by hand.

| Survives a reload | Is lost |
|---|---|
| `store`, `player.data`, block and entity `data` | Variables and globals |
| Player and command cooldowns | Pending `wait` and tasks |
| Files and databases | |

To save something before closing:

```lua
local arena = { round = 1 }

on("script.unload", function(event)
  store.set("arena", arena)
  log.info("Closing because of " .. event.reason)
end)
```

`event.reason` is `"reload"`, `"disable"` or `"shutdown"`.

---

## The Lua You Can Use

Lua **5.5**, with `string`, `table`, `math`, `utf8`, `coroutine`, and `os.time`, `os.date`, `os.clock` and `os.difftime`.

`io`, `debug`, `package`, `load`, `loadfile`, `dofile` and the rest of `os` are not available. To work with files use [`files`](storage.md#files).

> `/` always gives a decimal number: `10 / 2` is `5.0`. Use `//` when you want `5`.

## API Levels

A script declares the API level it was written for: `api: 1` in `project.yml`, or `--! api 1` as the first line of a loose script. Without it, level 1 is used.

Within a level, updates only add. If something ever has to change, it will happen in a new level, and scripts that declare the old one keep working as they did.
