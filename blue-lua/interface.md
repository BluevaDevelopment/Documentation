# Menus & Interface

Everything on this page disappears by itself when the script unloads. All text is [MiniMessage](https://docs.advntr.dev/minimessage/format.html).

---

## Menus

```lua
local menu = menus.create({ title = "Kits", rows = 3 })

menu:button(12, item("stone_sword", { name = "<white>Warrior" }), function(click)
  click.player:give("stone_sword")
  click.player:close()
end)

menu:button(16, item("bow", { name = "<green>Archer" }), function(click)
  click.player:give("bow")
  click.player:give("arrow", 32)
  click.player:close()
end)

menu:fill(item("gray_stained_glass_pane", { name = " " }))

command("kits", { players_only = true }, function(ctx)
  ctx.player:open(menu)
end)
```

Slots start at 1 and go up to 54, in up to 6 rows. Players cannot take anything out of a menu.

| Method | What it does |
|--------|--------------|
| `button(slot, item, on_click)` | An item that does something |
| `item(slot, [item])` | An item that does nothing, or an empty slot |
| `fill(item)` | Fill the empty slots |
| `border(item)` | Put it around the edge, replacing what is there |
| `clear()` | Empty the menu |
| `open(player)` | Same as `player:open(menu)` |
| `close()` | Close it for everybody |
| `on_close(fn)` | Runs `fn(player)` when somebody closes it |
| `update_every(interval, fn)` | Runs `fn(menu)` while somebody is looking |

`title` and `size` can be read.

The click has `player`, `slot`, `click` (`left`, `right`, `shift_left`...), `item` and `menu`.

A menu is **shared**: everybody sees the same one. For content that depends on the player, create it when they open it:

```lua
command("profile", { players_only = true }, function(ctx)
  local player = ctx.player
  local menu = menus.create({ title = player.name, rows = 1 })
  menu:item(5, item("experience_bottle", { name = "<green>Level " .. player.level }))
  player:open(menu)
end)
```

### Pages

`paginate(slots, entries, render, [on_click])` spreads a list over several pages:

```lua
command("online", { players_only = true }, function(ctx)
  local menu = menus.create({ title = "Online players", rows = 4 })

  local slots = {}
  for slot = 1, 27 do
    slots[slot] = slot
  end

  menu:paginate(slots, players.all(), function(player)
    return item("player_head", { name = "<white>" .. player.name })
  end, function(click, player)
    click.player:send("<gray>" .. player.name .. " has " .. player.ping .. " ms")
  end)

  menu:button(28, item("arrow", { name = "Previous" }), function() menu:previous_page() end)
  menu:button(36, item("arrow", { name = "Next" }), function() menu:next_page() end)

  ctx.player:open(menu)
end)
```

`menu.page` can be read and changed, and `menu.page_count` tells how many there are.

### Plain inventories

`inventory(rows, [title])` creates a chest players can freely put things in and take them out of. Open it with `player:open` too.

---

## Sidebars

```lua
local board = sidebars.create({
  title = "<gradient:#19c9ec:#023cff><bold>My Server",
  lines = function(player)
    return {
      "",
      "<gray>Online: <white>" .. players.count(),
      "<gray>Ping: <white>" .. player.ping,
      "",
      "<aqua>play.example.com",
    }
  end,
})

on("player.join", function(event)
  board:show(event.player)
end)

on("script.load", function()
  for _, player in ipairs(players.all()) do
    board:show(player)
  end
end)
```

`lines` is a list, or a function that receives the player and returns one. Up to 15 lines. With a function it refreshes every second; change it with `update_every`.

It has `show(player)`, `hide(player)`, `update()`, and `title` and `lines`, which can be changed.

> The `script.load` part shows the sidebar again to whoever is already online after a reload.

## Boss Bars

```lua
local bar = bossbars.create("<red>The boss arrives in 10 seconds", { color = "red", style = "segmented_10" })

command("boss", { permission = "admin" }, function(ctx)
  for _, player in ipairs(players.all()) do
    bar:add(player)
  end
  for second = 10, 1, -1 do
    bar.text = "<red>The boss arrives in " .. second .. " seconds"
    bar.progress = second / 10
    wait("1s")
  end
  bar:clear()
end)
```

- **Options**: `color` (`pink`, `blue`, `red`, `green`, `yellow`, `purple`, `white`), `style` (`solid`, `segmented_6`, `segmented_10`, `segmented_12`, `segmented_20`), `progress` from 0 to 1
- **Fields**: `text`, `progress`, `color`, `visible`, and `players` to read who sees it
- **Methods**: `add(player)`, `remove(player)`, `clear()`

## Titles, Action Bar and Tab List

```lua
on("player.join", { permission = "server.vip" }, function(event)
  local player = event.player
  player:title({ title = "<gold>Welcome", subtitle = "<gray>Good to see you", fade_in = "10t", stay = "3s", fade_out = "10t" })
  player:actionbar("<yellow>You are a VIP")
  player:sound("entity.player.levelup", { volume = 1, pitch = 1.5 })
  tablist.set(player, { header = "<aqua>My Server", footer = "<gray>play.example.com" })
end)
```

`player:title("Title", "Subtitle")` also works.

---

## Holograms

```lua
local hologram = holograms.create(loc(0.5, 66, 0.5, "world"), {
  "<gold><bold>Spawn",
  "<gray>Welcome to the server",
})

task.every("5s", function()
  hologram.lines = { "<gold><bold>Spawn", "<gray>Online: " .. players.count() }
end)
```

`lines` and `location` can be changed. `hide(player)` and `show(player)` decide who sees it, and `remove()` deletes it.

Needs Minecraft 1.19.4 or higher.

## NPCs

```lua
local guide = npcs.create(loc(3.5, 65, 0.5, "world"), {
  name = "<green>Guide",
  skin = "Notch",
  look_at_players = true,
  glow = "green",
  on_click = function(click)
    click.player:send("<green>Guide: <white>Use /kits to begin.")
  end,
})

guide:equip("diamond_sword")
```

- **Options**: `name`, `skin` (the name of a player, or a table with `value` and `signature`), `look_at_players`, `glow`, `on_click`
- **Fields**: `name`, `location` and `glow`, all can be changed
- **Methods**: `on_click(fn)`, `look_at(player)`, `skin(name_or_table)`, `equip([item])`, `show(player)`, `hide(player)`, `remove()`

`glow` draws an outline around the NPC. It takes the name of a chat color, like `aqua` or `dark_red`, and `npc.glow = nil` turns it off. On Folia the outline is always white.

The click has `player`, `npc` and `click` (`left` or `right`). Not available on 1.18.2.

> Holograms and NPCs are not saved in the world: they exist while the script does. Create them in the main file and they will be there after every restart. Players see them within 64 blocks.

---

## Dialogs

Native windows of Minecraft **1.21.6** and higher:

```lua
command("report", { players_only = true }, function(ctx)
  local shown = ctx.player:dialog({
    title = "Report a player",
    body = { "<gray>Tell us what happened." },
    inputs = {
      { id = "name", label = "Player" },
      { id = "reason", type = "dropdown", label = "Reason", options = { "Cheating", "Insults", "Other" } },
    },
    buttons = {
      { text = "<green>Send", on_click = function(player, values)
        log.info(player.name .. " reported " .. values.name .. " for " .. values.reason)
        player:send("<green>Thank you.")
      end },
      { text = "Cancel" },
    },
  })
  if not shown then
    ctx:reply("<red>Your version does not support this.")
  end
end)
```

| Option | Meaning |
|--------|---------|
| `title`, `body` | The title, and a list of lines |
| `inputs` | Fields to fill in, see below |
| `buttons` | List of `{ text, on_click }` |
| `yes`, `no` | Two buttons, for a confirmation, instead of `buttons` |
| `columns` | Buttons per row, 2 by default |
| `can_close` | Whether Escape closes it, `true` by default |

`on_click` receives the player and what they filled in, by `id`.

## Bedrock Forms

For players who join from Bedrock through Geyser and Floodgate:

```lua
command("menu", { players_only = true }, function(ctx)
  local shown = ctx.player:form({
    title = "Menu",
    content = "Where do you want to go?",
    buttons = {
      { text = "Spawn", on_click = function(player) player:run("spawn") end },
      { text = "Shop", on_click = function(player) player:run("shop") end },
    },
  })
  if not shown then
    ctx.player:run("kits")
  end
end)
```

There are three kinds:

| With | You get |
|------|---------|
| `buttons` | A list of buttons |
| `yes` and `no` | A question with two answers |
| `inputs` and `on_submit` | A form to fill in. `on_submit(player, values)` receives the answers |

All of them accept `title`, `content` and `on_close(player)`.

`player:form` returns `false` for Java players, and `player:dialog` when the server does not support dialogs, so you can offer something else. `player.bedrock` tells them apart.

### Inputs

| Type | Options | Value |
|------|---------|-------|
| `text` (default) | `default`, `placeholder` (forms only) | Text |
| `toggle` | `default` | `true` or `false` |
| `slider` | `min`, `max`, `step`, `default` | Number |
| `dropdown` | `options`, `default` (forms only) | Text of the chosen option |

All of them need an `id`, and accept a `label`.

---

## Regions

```lua
local spawn = region(loc(-20, 60, -20, "world"), loc(20, 100, 20, "world"))

spawn:on_enter(function(player)
  player:actionbar("<green>You are now safe")
end)

spawn:on_leave(function(player)
  player:actionbar("<red>You are no longer protected")
end)

on("player.damage", function(event)
  if spawn:contains(event.player) then
    event:cancel()
  end
end)
```

Both corners are included. `min`, `max`, `world`, `volume`, `contains(location_or_entity)`, `players()`, `entities()` and `fill(type)`, which changes up to 1,000,000 blocks and returns how many changed.

## Recipes

```lua
recipes.shaped("super_pickaxe", {
  result = item("diamond_pickaxe", { name = "<aqua>Super pickaxe", enchants = { efficiency = 6 } }),
  shape = { "DDD", " S ", " S " },
  ingredients = { D = "diamond_block", S = "stick" },
})

recipes.shapeless("leather", { result = "leather", ingredients = { "rotten_flesh", "rotten_flesh" } })

recipes.smelting("nuggets", { result = "iron_nugget", input = "chain", xp = 0.1, duration = "5s" })
```

`recipes.remove(id)` takes one away.
