# Lua API

Every function, field and method. For explanations and longer examples, see the page of each topic.

Everything below is available to every script; nothing has to be imported.

## Conventions

- **Fields use a dot and actions a colon**: `player.health = 20`, `player:send("hi")`
- Fields marked `rw` can be changed. The rest are read only
- `[brackets]` mark optional parameters, and `?` a value that may be `nil`
- **Names are Minecraft keys** in lower case: `"diamond_sword"`, `"zombie"`, `"speed"`. `minecraft:` in front is optional
- **Text is MiniMessage** everywhere: `"<red>Hello"`
- **Durations** are seconds or text: `"10t"`, `"5s"`, `"1h30m"`. See [Tasks & Waiting](tasks.md#durations)
- **Lists and slots start at 1**
- A name that does not exist, in a field or an option, is an error. A typo never goes unnoticed
- *waits* marks functions that pause your code, with the [same rules as `wait`](tasks.md#wait)

---

## Global Functions

| Function | Description |
|----------|-------------|
| `on(name, [options], handler)` | Listen to an [event](events.md). Returns a subscription |
| `once(name, [options], handler)` | The same, a single time |
| `command(name, [options], handler)` | Create a [command](custom-commands.md) |
| `wait(duration)` | [Pause](tasks.md#wait) this function |
| `item(key, [options])` | Create an [item](#item) |
| `loc(x, y, z, [world], [yaw], [pitch])` | Create a [location](#location). Without a world, the main one |
| `vec(x, y, z)` | Create a [vector](#vector) |
| `inventory(rows_or_type, [title])` | Create an [inventory](#inventory) |
| `region(a, b)` | Create a [region](interface.md#regions) between two locations |
| `print(...)` | Write to the console |
| `require(name)` | Load another file of the [project](scripts-projects.md#splitting-code-into-files) |
| `export(table)` | [Publish](scripts-projects.md#connecting-projects) functions for other projects |
| `use(name)` | Reach what another project exports |

---

## players

| Function | Returns |
|----------|---------|
| `players.get(name)` | The online player, or `nil` |
| `players.by_uuid(uuid)` | The online player, or `nil` |
| `players.all()` | List of online players |
| `players.count()` | How many are online |
| `players.random()` | One at random, or `nil` |
| `players.broadcast(text, [permission])` | How many received it |
| `players.offline(name_or_uuid)` | An [offline player](#offline-player), or `nil` if they never joined. *waits* |

## Player

A player is also an [entity](#entity), so everything from there works too.

### Fields

| Field | Type | |
|-------|------|---|
| `name`, `uuid`, `ip`, `locale`, `client` | text | |
| `online`, `valid`, `bedrock`, `sneaking`, `sprinting` | boolean | |
| `ping` | milliseconds | |
| `display_name`, `tab_name` | text | rw |
| `health`, `max_health` | number | rw |
| `food` | 0 to 20 | rw |
| `saturation` | 0 to 20 | rw |
| `level` | number | rw |
| `xp` | 0 to 1, progress to the next level | rw |
| `gamemode` | `survival`, `creative`, `adventure`, `spectator` | rw |
| `flying`, `allow_flight`, `invulnerable`, `op` | boolean | rw |
| `walk_speed`, `fly_speed` | -1 to 1 | rw |
| `location` | location. Changing it teleports them | rw |
| `velocity` | vector | rw |
| `compass_target` | location | rw |
| `time` | 0 to 23999, the hour only they see, or `nil` to follow the world | rw |
| `skin` | table with `value` and `signature`, or `nil` | |
| `world` | world | |
| `inventory` | [player inventory](#inventory) | |
| `ender_chest` | inventory | |
| `target_block` | the block they look at, up to 5 blocks away, or `nil` | |
| `target_entity` | the same for entities | |
| `first_join`, `last_seen` | [time](#time) | |
| `data` | [player data](storage.md#player-data) | |

### Methods

| Method | Description |
|--------|-------------|
| `send(text)` | Send a message |
| `actionbar(text)` | Text above the hotbar |
| `title(title, [subtitle])` | Show a title. Also accepts a table with `title`, `subtitle`, `fade_in`, `stay` and `fade_out` |
| `clear_title()` | Remove it |
| `chat(message)` | Make them say something |
| `run(command)` | Make them run a command, with their permissions |
| `sound(key, [options])` | Play a sound. Options: `volume`, `pitch`, `location` |
| `stop_sound([key])` | Stop one, or all |
| `particle(key, location, [options])` | [Particles](#particles) only they see |
| `replace_blocks([blocks])` | Show them [other blocks](#blocks-only-one-player-sees) |
| `teleport(location_or_entity)` | Move them. Returns whether it worked |
| `connect(server)` | Send them to another server of the proxy |
| `kick([reason])` | Kick |
| `ban([options])` | Ban. Options: `reason`, `duration`, `kick` (`true` by default) |
| `heal([amount])`, `feed([amount])` | Completely, or by an amount |
| `kill()` | Kill |
| `effect(key, duration, [options])` | Potion effect. Options: `level`, `particles`, `icon` |
| `has_effect(key)` | Whether they have it |
| `clear_effect(key)`, `clear_effects()` | Remove one, or all |
| `give(item, [amount])` | Give an item. Returns how many did not fit |
| `take(item, [amount])` | Take it. `false`, and takes nothing, if they do not have enough |
| `has(item, [amount])` | Whether they have it |
| `open(inventory_or_menu)`, `close()` | Open or close a window |
| `has_permission(node)` | Whether they have the permission |
| `hide(player, [options])`, `show(player)` | Hide another player from them. With `listed = true` they stay in the tab list (1.19.3+) |
| `cooldown(key, duration)` | `true`, or `false` and the seconds left. See [Cooldowns](storage.md#cooldowns) |
| `placeholder(text)` | Replace [PlaceholderAPI](integrations.md#placeholders) placeholders |
| `dialog(options)`, `form(options)` | [Dialogs](interface.md#dialogs) and [Bedrock forms](interface.md#bedrock-forms) |

Where an `item` is expected you can pass a key, `player:has("diamond", 5)`, or an item. A key matches any item of that type; an item also has to match in name, enchantments and everything else.

### Blocks Only One Player Sees

```lua
command("night", { players_only = true }, function(ctx)
  ctx.player:replace_blocks({ white_concrete = "black_concrete", white_wool = "gray_concrete" })
  ctx.player.time = 18000
end)

command("day", { players_only = true }, function(ctx)
  ctx.player:replace_blocks()
  ctx.player.time = nil
end)
```

Nothing changes in the world, and the other players see it as it is. Each call replaces the previous table, and without one everything goes back to normal. Stairs, doors and the like keep their direction. Air cannot be replaced.

> The server still uses the real block. Choose others with the same shape and hardness, or the player will notice when walking or mining.

The blocks, the `time` and the [attributes](#attributes) of a player go back to normal when the script unloads or they leave.

## Offline Player

| Member | Description |
|--------|-------------|
| `uuid`, `name?`, `online`, `banned` | |
| `player` | The player, if they are online |
| `first_join`, `last_seen` | [Time](#time) |
| `op`, `whitelisted` | rw |
| `data` | [Player data](storage.md#player-data) |
| `ban([options])`, `unban()` | Options: `reason`, `duration` |

---

## Entity

| Field | Type | |
|-------|------|---|
| `type`, `uuid` | text | |
| `valid` | whether it still exists | |
| `world` | world | |
| `location` | location | rw |
| `velocity` | vector | rw |
| `name` | text, or `nil`. For players use `display_name` | rw |
| `name_visible`, `glowing`, `gravity`, `invulnerable`, `silent`, `persistent` | boolean | rw |
| `invisible` | boolean. Living entities only, not players | rw |
| `skin` | of a mannequin. Write the name of a player, or a table with `value` and `signature` | rw |
| `description` | text under the name of a mannequin, or `nil` for none | rw |
| `fire_ticks` | ticks on fire | rw |
| `health`, `max_health` | number. Living entities only | rw |
| `ai` | boolean. Living entities only | rw |
| `target` | who a mob attacks, or `nil` | rw |
| `equipment` | table with `helmet`, `chestplate`, `leggings`, `boots`, `main_hand`, `off_hand` | |
| `passengers` | list | |
| `vehicle` | entity, or `nil` | |
| `data` | [saved data](storage.md#data-on-blocks-entities-and-items) | |

| Method | Description |
|--------|-------------|
| `teleport(location_or_entity)` | Move it. Returns whether it worked |
| `remove()` | Delete it. Not for players |
| `damage(amount, [source])` | Hurt it |
| `equip(slot, [item])` | Put on equipment. Slots as in `equipment` |
| `effect(key, duration, [options])`, `clear_effects()` | Potion effects |
| `mount(vehicle)`, `eject()` | Ride something, or drop its passengers |
| `path_to(location_or_entity, [speed])` | Make a mob walk there. Needs Paper |
| `attribute(name, [value])` | Read or change an [attribute](#attributes) |
| `reset_attribute(name)` | Give it back its original value |
| `display(options)` | What a [display](#displays) shows |

```lua
command("guard", { players_only = true }, function(ctx)
  local guard = ctx.player.world:spawn("iron_golem", ctx.player.location)
  guard.name = "<red>Guard of " .. ctx.player.name
  guard.name_visible = true
  guard.max_health = 200
  guard.health = 200
end)
```

An entity that dies or unloads stops being `valid`, and using it raises an error. If you keep one, check first.

Mannequins need Minecraft 1.21.9 or higher.

### Attributes

Size, speed, strength and everything else Minecraft keeps as an attribute:

```lua
command("giant", { players_only = true }, function(ctx)
  ctx.player:attribute("scale", 3)
end)

command("normal", { players_only = true }, function(ctx)
  ctx.player:reset_attribute("scale")
end)
```

The names are [those of Minecraft](https://minecraft.wiki/w/Attribute), such as `scale`, `jump_strength` or `movement_speed`. Some do not exist on older versions: `server:supports("attribute:scale")` checks it.

### Displays

`block_display`, `item_display` and `text_display` entities, on Minecraft 1.19.4 and higher:

```lua
command("sign", { players_only = true }, function(ctx)
  local at = ctx.player.location:add(0, 2, 0)
  ctx.player.world:spawn("text_display", at, {
    display = { text = "<aqua>Welcome", scale = 2, billboard = "center", background = "#80000000" },
  })
end)
```

| Option | Meaning |
|--------|---------|
| `block` | Block of a `block_display`, as in `"oak_stairs[facing=east]"` |
| `item` | Key or item of an `item_display` |
| `text` | Text of a `text_display` |
| `background` | Background of the text, as `"#rrggbb"` or `"#aarrggbb"` with transparency |
| `line_width`, `shadowed`, `see_through` | More options of the text |
| `scale` | A number, or a vector for each side |
| `translation`, `rotation` | Vectors. The rotation is in degrees |
| `brightness` | 0 to 15, or a table with `block` and `sky` |
| `billboard` | Whether it turns to face players: `fixed`, `vertical`, `horizontal`, `center` |
| `interpolation` | How long the next changes of size and rotation take |
| `teleport_duration` | The same when it moves. Minecraft 1.20.2 and higher |
| `view_range` | From how far away it is seen. 1 is normal |

To change one later, call `entity:display` with only what is different.

---

## worlds

| Function | Returns |
|----------|---------|
| `worlds.get(name)` | The world, or `nil` |
| `worlds.all()` | List |
| `worlds.create(name, [options])` | The world, created or loaded. Options: `environment`, `type`, `seed`, `generator` |
| `worlds.unload(name, [save])` | Whether it worked |

## World

| Field | Type | |
|-------|------|---|
| `name`, `environment` | text | |
| `players` | list | |
| `time` | 0 to 23999 | rw |
| `raining`, `thundering` | boolean | rw |
| `difficulty` | `peaceful`, `easy`, `normal`, `hard` | rw |
| `spawn_location` | location | rw |
| `border_size` | number | rw |
| `border_center` | location | rw |
| `min_height`, `max_height`, `seed` | number | |

| Method | Description |
|--------|-------------|
| `block(x, y, z)` | The [block](#block) there |
| `entities([type])` | List of entities |
| `nearby(location, radius, [type])` | List of entities around |
| `spawn(type, location, [options])` | Create an entity and return it. See [the options](#spawn-options) |
| `keep_loaded(a, [b])` | Keep the chunks between two locations loaded, up to 1024. Returns an area with `chunks`, how many there are, and `remove()` |
| `drop(item, location)` | Drop an item and return its entity |
| `explode(location, power, [options])` | Explosion. Options: `fire` (`false`), `blocks` (`true`) |
| `lightning(location, [effect_only])` | Lightning, or only its effect |
| `sound(key, location, [options])` | Sound for everybody nearby. Options: `volume`, `pitch` |
| `particle(key, location, [options])` | [Particles](#particles) |
| `fill(a, b, type)` | Fill between two locations, up to 1,000,000 blocks. Returns how many changed |
| `raycast(from, distance)` | What is in that direction: `block?`, `entity?` and `position`, or `nil` |
| `rule(name, [value])` | Read or change a game rule |
| `save()` | Save it |

Chunks are released when the script unloads.

### Spawn Options

They apply before anybody sees the entity:

```lua
on("server.ready", function()
  local at = loc(0.5, 65, 0.5, "world")
  at.world:spawn("armor_stand", at, { name = "<gold>Shop", name_visible = true, invisible = true, marker = true })
end)
```

- **Fields of the entity**: `name`, `name_visible`, `invisible`, `glowing`, `gravity`, `invulnerable`, `silent`, `persistent`, `ai`, `max_health`, `health`, `fire_ticks`, `velocity`, `skin` and `description`
- **`attributes`**: a table, such as `{ scale = 2 }`
- **`display`**: the options of a [display](#displays)
- **Armor stands only**: `base_plate`, `marker`, `small` and `arms`

### Particles

Options for all of them: `count`, `offset` (a number or a vector) and `speed`. Some have their own:

| Option | Particles |
|--------|-----------|
| `color` (`"#ff8800"`) | `dust`, `dust_color_transition`, `entity_effect`, `trail`, `flash`, `tinted_leaves` |
| `size` | `dust`, `dust_color_transition` |
| `to_color` | `dust_color_transition` |
| `block`, `item` | Those of blocks and items |
| `target`, `duration` | `trail` and `vibration`: a location or an entity to go to, and how long it takes |
| `power` | `dragon_breath`, `effect` |
| `roll` | `sculk_charge` |
| `delay` | `shriek` |

```lua
command("sparkle", { players_only = true }, function(ctx)
  local at = ctx.player.location:add(0, 1, 0)
  ctx.player.world:particle("dust", at, { count = 30, offset = 0.5, color = "#19c9ec", size = 1.5 })
end)
```

---

## Block

| Field | Type | |
|-------|------|---|
| `type` | key | rw |
| `state` | table, such as `{ facing = "north" }` | rw |
| `x`, `y`, `z` | number | |
| `world`, `location` | | |
| `light` | 0 to 15 | |
| `biome` | key | rw |
| `solid` | boolean | |
| `inventory` | of a chest, furnace..., or `nil` | |
| `sign_lines` | four lines, or `nil` if it is not a sign | rw |
| `data` | [saved data](storage.md#data-on-blocks-entities-and-items) | |

| Method | Description |
|--------|-------------|
| `relative(face, [distance])` | The block next to it: `north`, `south`, `east`, `west`, `up`, `down` |
| `break_naturally([tool])` | Break it, dropping its items |
| `drops([tool])` | List of what it would drop |

Changing `type` resets the `state`. When you write `state` you only need the parts that change.

## Location

| Member | Description |
|--------|-------------|
| `x`, `y`, `z`, `yaw`, `pitch`, `world` | rw |
| `block_x`, `block_y`, `block_z` | Whole coordinates |
| `block()` | The block there |
| `add(x, y, z)`, `sub(x, y, z)` | A new location. They also accept a vector |
| `distance(other)` | Blocks between them. Both in the same world |
| `center()` | The middle of the block |
| `direction()` | Vector of where it looks |
| `toward(other)` | Vector pointing to another location |
| `clone()` | A copy |

Locations, vectors and items are **copies**. Changing one does nothing until you put it back:

```lua
command("up", { players_only = true }, function(ctx)
  local at = ctx.player.location
  at.y = at.y + 10
  ctx.player.location = at
end)
```

Functions that take a location also accept an entity or a block.

## Vector

`x`, `y` and `z` (rw), `length()`, `normalize()`, `dot(other)`, `cross(other)` and `clone()`. They can be added, subtracted and multiplied by a number, and added to or subtracted from a location.

---

## Item

```lua
local sword = item("diamond_sword", {
  name = "<gradient:#19c9ec:#023cff>Frostbite",
  lore = { "<gray>Cold to the touch" },
  enchants = { sharpness = 5, unbreaking = 3 },
  flags = { "hide_enchants" },
  unbreakable = true,
})
```

These are the options of `item`, and also fields you can read and change:

| Field | Type |
|-------|------|
| `amount` | 1 to 127 |
| `name` | text, or `nil` |
| `lore` | list of texts |
| `enchants` | table of enchantment and level |
| `flags` | list, such as `"hide_enchants"` |
| `unbreakable`, `glint` | boolean |
| `model` | custom model data |
| `damage` | durability used |
| `data` | [your own table](storage.md#data-on-blocks-entities-and-items) |

An item also has `type` (rw), `max_amount` and `max_damage`.

| Method | Description |
|--------|-------------|
| `clone()` | A copy |
| `matches(item_or_key)` | Whether it is the same, ignoring the amount |
| `serialize()` | Turn it into text, to store it |
| `item.deserialize(text)` | The other way round |
| `item.head(name_or_texture)` | A player head, from a name or a texture value or address |

`==` also compares the amount. An empty slot is `nil`. See [Custom Items](integrations.md#custom-items) for those of other plugins.

## Inventory

`inventory(rows, [title])` with 1 to 6 rows, or `inventory(type, [title])`, as in `inventory("hopper")`.

| Member | Description |
|--------|-------------|
| `size`, `type`, `title`, `viewers` | |
| `get(slot)`, `set(slot, [item])` | Read or write a slot. `get` returns a copy |
| `add(item, [amount])` | Returns how many did not fit |
| `remove(item, [amount])` | `false`, and removes nothing, if there are not enough |
| `count(item)`, `contains(item, [amount])` | |
| `first_empty()` | The first free slot, or `nil` |
| `items()` | Table of slot and item |
| `clear()` | Empty it |

A player's inventory also has `held_slot` (1 to 9), `main_hand`, `off_hand`, `helmet`, `chestplate`, `leggings` and `boots`, all rw.

---

## server

| Member | Description |
|--------|-------------|
| `server.version`, `server.name` | `"1.21.11"`, `"Paper"` |
| `server.tps`, `server.mspt` | Performance. Paper only: elsewhere always 20 and 0 |
| `server.max_players`, `server.motd`, `server.folia` | |
| `server:run(command, [options])` | Run a command from the console. With `silent = true` its output is hidden, except on Spigot |
| `server:plugin(name)` | Table with `name`, `version` and `enabled`, or `nil` if it is not installed |
| `server:placeholder(text)` | Replace [placeholders](integrations.md#placeholders) that do not need a player |
| `server:supports(feature)` | [What is available](integrations.md#checking-what-is-available) |
| `server:shutdown()` | Stop the server |

> Never build a console command with text written by a player without checking it.

Since Minecraft 1.21, a command run from inside another command takes effect once the first one ends. On Folia, `server:run` inside an event or a command runs a moment later, and always returns `true`.

## text

| Function | Returns |
|----------|---------|
| `text.escape(input)` | The text with its tags disabled. Use it with what players write |
| `text.plain(input)` | The text without tags |
| `text.legacy(input)` | `&` codes turned into MiniMessage |
| `text.number(value, [decimals])` | `1,234,567` |
| `text.duration(seconds)` | `1h 30m` |

## time

| Function | Returns |
|----------|---------|
| `time.now()` | Seconds since 1970, with decimals |
| `time.millis()` | The same in milliseconds |
| `time.date(format, [time])` | Text, as in `time.date("%d/%m/%Y %H:%M")` |
| `time.tick()` | A counter that goes up 20 times per second, to measure intervals |

`time.date` accepts `%d`, `%m`, `%Y`, `%y`, `%H`, `%M`, `%S`, `%A` (weekday) and `%B` (month).

## log and script

`log.info(message)`, `log.warn(message)` and `log.error(message)` write to the console with the name of the script.

`script.name`, `script.version` and `script.api` describe the script itself. `project.loaded(name)` tells whether another one is loaded.

## json and yaml

`json.encode(value, [pretty])`, `json.decode(text)`, `yaml.encode(table)` and `yaml.decode(text)`.

---

## Everything Else

| Namespace | Functions | Page |
|-----------|-----------|------|
| `task` | `after`, `every`, `cron`, `next_tick`, `spawn`, `sync` | [Tasks & Waiting](tasks.md) |
| `events` | `emit` | [Events](events.md#custom-events) |
| `store` | `get`, `set`, `delete`, `increment`, `keys`, `map`, `flush` | [Storage & Data](storage.md#store) |
| `config` | `load`, `save` | [Storage & Data](storage.md#settings-files) |
| `files` | `read`, `write`, `append`, `exists`, `delete`, `list` | [Storage & Data](storage.md#files) |
| `db` | `open` | [Storage & Data](storage.md#databases) |
| `menus`, `sidebars`, `bossbars` | `create` | [Menus & Interface](interface.md) |
| `holograms`, `npcs` | `create` | [Menus & Interface](interface.md#holograms) |
| `tablist` | `set` | [Menus & Interface](interface.md#titles-action-bar-and-tab-list) |
| `recipes` | `shaped`, `shapeless`, `smelting`, `remove` | [Menus & Interface](interface.md#recipes) |
| `economy` | `balance`, `has`, `give`, `take`, `format` | [Integrations](integrations.md#economy) |
| `permissions` | `add`, `remove`, `group_add`, `group_remove`, `groups` | [Integrations](integrations.md#permissions-and-groups) |
| `placeholders` | `register` | [Integrations](integrations.md#placeholders) |
| `http` | `get`, `post`, `request` | [Integrations](integrations.md#web-requests) |
| `channels` | `on`, `send` | [Integrations](integrations.md#bungeecord-and-velocity) |
