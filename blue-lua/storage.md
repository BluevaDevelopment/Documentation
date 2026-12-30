# Storage & Data

| Use | For |
|-----|-----|
| [`store`](#store) | Data of your script: warps, scores, balances |
| [`player.data`](#player-data) | Data of one player |
| [`block.data`, `entity.data`, `item.data`](#data-on-blocks-entities-and-items) | Data that travels with the thing itself |
| [`config`](#settings-files) | Settings an administrator edits by hand |
| [`files`](#files) | Text files |
| [`db`](#databases) | SQLite, or MySQL shared between servers |

Everything is private to each script. To share it, [export functions](scripts-projects.md#connecting-projects).

---

## store

```lua
store.set("event_active", true)

local active = store.get("event_active", false)
local visits = store.increment("visits")
```

| Function | Returns |
|----------|---------|
| `store.get(key, [default])` | The value, or the default |
| `store.set(key, value)` | Nothing. `nil` deletes it |
| `store.delete(key)` | Whether it existed |
| `store.increment(key, [by])` | The new value. Starts at 0, adds 1 by default |
| `store.keys()` | List of keys |
| `store.map(name)` | A separate group of keys |
| `store.flush()` | Nothing. Waits until it is written to disk |

You can store text, numbers, booleans and tables of them. Keys are text, up to 128 characters. To keep an item use `item:serialize()`, and for a player their `uuid`.

Reading and writing is instant: it happens in memory. The plugin writes to disk in the background every 60 seconds (`save_interval`), and when the script unloads or the server stops.

> Tables are copied when they go in and out. After changing one, `set` it again.

```lua
local stats = store.get("stats", { wins = 0 })
stats.wins = stats.wins + 1
store.set("stats", stats)
```

### Maps

A map groups keys that belong together, and can sort them:

```lua
local kills = store.map("kills")

on("player.death", function(event)
  local killer = event.killer
  if killer and killer.type == "player" then
    kills:increment(killer.uuid)
  end
end)

command("topkills", function(ctx)
  for place, entry in ipairs(kills:top(10)) do
    local who = players.offline(entry.key)
    ctx:reply("<gray>" .. place .. ". <white>" .. (who and who.name or "?") .. " <red>" .. entry.value)
  end
end)
```

It has `get`, `set`, `delete`, `increment`, `keys()`, `size()`, `clear()` and `top(limit, [ascending])`.

## Player Data

```lua
on("player.join", function(event)
  local joins = event.player.data:increment("joins")
  event.player:send("<gray>You have joined " .. joins .. " times")
end)
```

`get`, `set`, `delete` and `increment`. It also works on offline players obtained with `players.offline`.

## Data on Blocks, Entities and Items

Blocks and entities have the same four methods, and the data is saved with the world:

```lua
on("block.place", { block = "chest" }, function(event)
  event.block.data:set("owner", event.player.uuid)
end)

on("block.break", { block = "chest" }, function(event)
  local owner = event.block.data:get("owner")
  if owner and owner ~= event.player.uuid then
    event.player:send("<red>That chest is not yours.")
    event:cancel()
  else
    event.block.data:delete("owner")
  end
end)
```

> The data belongs to the position. If a block without its own storage, such as stone, is replaced, delete its data yourself.

Items carry a plain table instead, visible to every script. It is the reliable way to recognise your own items, since names can be copied with an anvil:

```lua
local wand = item("blaze_rod", { name = "<light_purple>Magic wand", data = { wand = true } })

on("player.interact", { action = "right", hand = "main" }, function(event)
  if event.item and event.item.data and event.item.data.wand then
    event.player:sound("entity.blaze.shoot")
  end
end)

command("wand", { players_only = true }, function(ctx)
  ctx.player:give(wand)
end)
```

## Cooldowns

```lua
on("player.interact", { action = "right", item = "feather", hand = "main" }, function(event)
  local ready, remaining = event.player:cooldown("jump", "10s")
  if not ready then
    return event.player:actionbar("<red>Wait " .. text.duration(remaining))
  end
  event.player.velocity = vec(0, 1.2, 0)
end)
```

It answers `true` and starts counting, or `false` and the seconds left. Cooldowns survive reloads, not restarts.

---

## Settings Files

```lua
local settings = config.load({
  prefix = "<gold>[Shop]",
  prices = { diamond = 100, emerald = 50 },
})

log.info("A diamond costs " .. settings.prices.diamond)
```

`config.load` reads `settings.yml`, adds the keys that are missing and saves it. In a project the file is in its own folder; in a loose script, in `data/<name>/`.

`config.save(table)` writes it. Both rewrite the file, so comments may be lost when a key is added. To keep them, ship a complete `settings.yml` and call `config.load()` with nothing.

Run `/bl reload <name>` after editing the file. `watch` only looks at `.lua` files and `project.yml`.

## Files

```lua
files.append("log.txt", time.date("%H:%M") .. " something happened\n")

local content = files.read("log.txt")
```

`read` (or `nil`), `write`, `append`, `exists`, `delete` and `list([folder])`. Everything stays inside `data/<name>/files/`; there is no way out of it.

`json.encode`, `json.decode`, `yaml.encode` and `yaml.decode` turn tables into text and back.

---

## Databases

For most scripts `store` is enough. Use a database when the data is large, or when several servers share it.

```lua
local database = db.open({ type = "sqlite", file = "homes.db" })

on("script.load", function()
  database:execute("CREATE TABLE IF NOT EXISTS homes (uuid TEXT PRIMARY KEY, x REAL, y REAL, z REAL, world TEXT)")
end)

command("sethome", { players_only = true }, function(ctx)
  local at = ctx.player.location
  database:execute("REPLACE INTO homes VALUES (?, ?, ?, ?, ?)", ctx.player.uuid, at.x, at.y, at.z, at.world.name)
  ctx:reply("<green>Home saved.")
end)

command("home", { players_only = true }, function(ctx)
  local home = database:query("SELECT * FROM homes WHERE uuid = ?", ctx.player.uuid)[1]
  if not home then
    return ctx:fail("<red>You have no home yet.")
  end
  ctx.player:teleport(loc(home.x, home.y, home.z, home.world))
end)
```

For MySQL or MariaDB (`type` accepts both names):

```lua
local database = db.open({
  type = "mysql",
  host = "localhost",
  port = 3306,
  database = "minecraft",
  user = "server",
  password = "secret",
})
```

| Method | Returns |
|--------|---------|
| `query(sql, ...)` | List of rows, up to 10,000 |
| `execute(sql, ...)` | Number of rows changed |
| `transaction({ { sql, ... }, ... })` | Rows changed. All the statements apply, or none |
| `close()` | Nothing. Happens by itself on unload |

> Always pass values with `?`, never by joining text. Otherwise a player can alter your query.

These calls [wait](tasks.md#functions-that-wait-by-themselves), so they do not work directly in the main file. `db.open` does.
