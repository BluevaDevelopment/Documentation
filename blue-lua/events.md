# Events

```lua
on("block.break", function(event)
  if event.block.type == "diamond_ore" then
    players.broadcast("<aqua>" .. event.player.name .. " found diamonds!")
  end
end)
```

`on(name, [options], handler)` runs the function every time something happens. `once` does the same a single time.

Both return a subscription: `sub:off()` stops it and `sub.active` tells whether it is still on.

## The Event Object

- `event.name` and the fields listed below
- `event:cancel()` stops it from happening, in events marked **C**. `event.cancelled` can be read and written
- Fields marked with `*` can be changed:

```lua
on("player.join", function(event)
  event.message = "<gray>[<green>+<gray>] " .. event.player.name
end)

on("entity.death", { entity = "zombie" }, function(event)
  event.drops = { item("emerald", { amount = 2 }) }
  event.xp = 20
end)
```

Setting a `message` to `nil` hides it. An event you cannot change any more, because you called `wait`, raises an error if you try.

## Options

| Option | Default | Meaning |
|--------|---------|---------|
| `priority` | `"normal"` | `lowest`, `low`, `normal`, `high`, `highest` or `monitor` |
| `ignore_cancelled` | `true` | Skip events somebody already cancelled |
| `world` | any | A world name, or a list |
| `permission` | none | Only for players with this permission |
| `fail_closed` | `false` | Cancel the event if this handler has an error. Useful for protections |

Handlers with `monitor` run last and can only look: they cannot cancel or change anything.

### Filters

Some events can be filtered by `block`, `item`, `entity`, `action`, `cause` or `hand`, with one value or a list:

```lua
on("block.break", { block = { "diamond_ore", "deepslate_diamond_ore" }, world = "mine" }, function(event)
  event.player:actionbar("<aqua>Shiny!")
end)

on("player.interact", { action = "right", item = "compass", hand = "main" }, function(event)
  event.player:send("<gray>You used the compass")
end)
```

Prefer a filter over an `if`: events that do not match never reach your script, which makes it much faster.

> `player.interact` and `player.interact_entity` fire once per hand. Add `hand = "main"` to get a single call.

## Custom Events

Scripts can talk to each other with their own events:

```lua
-- one script
on("shop.buy", function(event)
  if event.data.price > 100 then
    event.result = "Too expensive"
    event:cancel()
  end
end)
```

```lua
-- any other script
command("buy", { players_only = true }, function(ctx)
  local result = events.emit("shop.buy", { player = ctx.player, price = 500 })
  if result.cancelled then
    return ctx:fail("<red>" .. result.result)
  end
  ctx:reply("<green>Bought!")
end)
```

`event.data` is what was sent and `event.source` the name of the script that sent it. The name needs a dot and cannot start with the subject of a built-in event, such as `player.` or `block.`.

---

# Event List

- **C**: can be cancelled
- **A**: runs outside the main thread. You can send messages and use `store`, but to touch the world use `task.sync`
- **P**: only on Paper and its forks
- `*`: can be changed
- `?`: may be `nil`

Subscribing to an event your server does not have logs a warning, and it never fires. `server:supports("event:player.jump")` checks it.

## Script and Server

| Event | | Fields |
|---|---|---|
| `script.load` | | |
| `script.unload` | | `reason`: `reload`, `disable` or `shutdown` |
| `server.ready` | | |
| `server.list_ping` | A | `ip`, `motd*`, `max_players*`, `online*` (changing it needs Paper) |
| `server.console_command` | C | `command*` |
| `server.tab_complete` | C A P | `sender?`, `buffer`, `completions*` |

## Player Session and Chat

| Event | | Fields |
|---|---|---|
| `player.pre_login` | C A | `name`, `uuid`, `ip`, and `event:deny(reason)` |
| `player.join` | | `player`, `message*`, `first` |
| `player.quit` | | `player`, `message*`, `reason?` (Paper) |
| `player.kick` | C | `player`, `reason*`, `message*` |
| `player.chat` | C A | `player`, `message*`, `format*`, `recipients*` |
| `player.command` | C | `player`, `command`, `args`, `line*` |

The chat `format` accepts `{name}` and `{message}`:

```lua
on("player.chat", function(event)
  event.format = "<gray>{name}: <white>{message}"
end)
```

## Player Movement

| Event | | Fields |
|---|---|---|
| `player.move` | C | `player`, `from`, `to*`. Only when they change block |
| `player.look` | C | `player`, `from`, `to*`. When they turn their head |
| `player.jump` | C P | `player`, `from`, `to` |
| `player.teleport` | C | `player`, `from`, `to*`, `cause` |
| `player.world_change` | | `player`, `from`, `to` (worlds) |
| `player.sneak` | C | `player`, `sneaking` |
| `player.sprint` | C | `player`, `sprinting` |
| `player.fly` | C | `player`, `flying` |
| `player.glide` | C | `player`, `gliding` |
| `player.swim` | C | `player`, `swimming` |
| `player.portal` | C | `player`, `from`, `to*`, `cause` |

## Player Actions

| Event | | Fields | Filters |
|---|---|---|---|
| `player.interact` | C | `player`, `action` (`left`, `right`, `physical`), `block?`, `face?`, `item?`, `hand` | block, item, action, hand |
| `player.interact_entity` | C | `player`, `entity`, `item?`, `hand` | entity, item, hand |
| `player.attack` | C | `player`, `entity`, `damage*`, `item?` | entity, item |
| `player.consume` | C | `player`, `item*`, `hand` | item, hand |
| `player.fish` | C | `player`, `state`, `entity?`, `xp*` | |
| `player.swap_hands` | C | `player`, `main*`, `off*` | |
| `player.hotbar` | C | `player`, `from`, `to` (1 to 9) | |
| `player.drop` | C | `player`, `item*`, `entity` | item |
| `player.pickup` | C | `player`, `item*`, `entity`, `remaining` | item |
| `player.bucket_fill` | C | `player`, `block`, `bucket`, `result*` | block, item |
| `player.bucket_empty` | C | `player`, `block`, `bucket`, `result*` | block, item |
| `player.sign_edit` | C | `player`, `block`, `lines*` | block |
| `player.book_edit` | C | `player`, `pages*`, `title*`, `signing` | |
| `player.bed_enter` | C | `player`, `block` | block |
| `player.bed_leave` | C | `player`, `block` | block |

## Player State

| Event | | Fields | Filters |
|---|---|---|---|
| `player.death` | C | `player`, `killer?`, `cause`, `drops*`, `message*`, `keep_inventory*`, `keep_level*`, `xp*`. Cancelling needs Paper | |
| `player.respawn` | | `player`, `location*`, `bed` | |
| `player.damage` | C | `player`, `damage*`, `final_damage`, `cause`, `attacker?` | cause |
| `player.heal` | C | `player`, `amount*`, `reason` | |
| `player.food` | C | `player`, `level*`, `item?` | item |
| `player.xp` | | `player`, `amount*` | |
| `player.level` | | `player`, `from`, `to` | |
| `player.gamemode` | C | `player`, `gamemode` | |
| `player.advancement` | | `player`, `advancement` | |
| `player.item_damage` | C | `player`, `item`, `damage*` | item |
| `player.craft` | C | `player`, `result*`, `recipe`, `inventory`, `shift` | |
| `player.enchant` | C | `player`, `item`, `enchants*`, `cost*` | item |

When a player hits another, both `player.attack` and `player.damage` fire.

## Entities

All of them accept the `entity` filter, except `item.spawn` and `item.despawn`, which accept `item`.

| Event | | Fields |
|---|---|---|
| `entity.spawn` | C | `entity`, `location`, `reason` |
| `entity.death` | C | `entity`, `killer?`, `drops*`, `xp*`. Cancelling needs Paper |
| `entity.damage` | C | `entity`, `damage*`, `final_damage`, `cause`, `attacker?`. Also filters by `cause` |
| `entity.target` | C | `entity`, `target*`, `reason` |
| `entity.explode` | C | `entity`, `location`, `blocks*`, `yield*` |
| `entity.breed` | C | `entity`, `mother`, `father`, `breeder?`, `xp*` |
| `entity.tame` | C | `entity`, `player?` |
| `entity.mount` | C | `entity`, `vehicle` |
| `entity.dismount` | C | `entity`, `vehicle` |
| `entity.change_block` | C | `entity`, `block`, `to`. Also filters by `block` |
| `entity.combust` | C | `entity`, `duration*` |
| `projectile.launch` | C | `entity`, `shooter?` |
| `projectile.hit` | C | `entity`, `shooter?`, `block?`, `target?`. Also filters by `block` |
| `vehicle.destroy` | C | `entity`, `attacker?` |
| `item.spawn` | C | `entity`, `item` |
| `item.despawn` | C | `entity`, `item` |

`entity.damage`, `entity.death` and `entity.target` never fire for players: use the `player.` events.

## Blocks

All of them accept the `block` filter.

| Event | | Fields |
|---|---|---|
| `block.break` | C | `player`, `block`, `item?`, `drops*`, `xp*`. Also filters by `item` |
| `block.place` | C | `player`, `block`, `against`, `item`, `hand`. Also filters by `item` and `hand` |
| `block.damage` | C | `player`, `block`, `instant*` |
| `block.burn` | C | `block`, `source?` |
| `block.ignite` | C | `block`, `cause`, `player?`. Also filters by `cause` |
| `block.spread` | C | `block`, `source`, `to` |
| `block.grow` | C | `block`, `to` |
| `block.fade` | C | `block`, `to` |
| `block.form` | C | `block`, `to` |
| `block.flow` | C | `block`, `to` (a block) |
| `block.physics` | C | `block`, `source` |
| `block.redstone` | | `block`, `from`, `current*` |
| `block.piston` | C | `block`, `blocks`, `direction`, `extending` |
| `block.dispense` | C | `block`, `item*`, `velocity*`. Also filters by `item` |
| `block.explode` | C | `block`, `blocks*`, `yield*` |
| `leaves.decay` | C | `block` |

In `spread`, `grow`, `fade` and `form`, `to` is the type the block turns into.

> `block.physics` fires thousands of times per second. Always filter it, or avoid it.

## Inventories

| Event | | Fields |
|---|---|---|
| `inventory.open` | C | `player`, `inventory` |
| `inventory.close` | | `player`, `inventory`, `reason` |
| `inventory.click` | C | `player`, `inventory?` (the one clicked), `slot`, `item?`, `cursor?`, `click`, `action`. Filters by `item` |
| `inventory.drag` | C | `player`, `inventory`, `slots`, `items` |
| `inventory.move_item` | C | `source`, `destination`, `item*`. Filters by `item` |
| `craft.prepare` | | `player`, `inventory`, `result*` |
| `anvil.prepare` | | `player`, `inventory`, `result*`, `cost*` |
| `furnace.smelt` | C | `block`, `source`, `result*`. Filters by `block` |

[Script menus](interface.md#menus) handle their own clicks and do not fire these.

## Worlds

| Event | | Fields |
|---|---|---|
| `world.load` | | `world` |
| `world.unload` | C | `world` |
| `world.save` | | `world` |
| `world.weather` | C | `world`, `raining` |
| `world.thunder` | C | `world`, `thundering` |
| `world.lightning` | C | `world`, `location`, `cause` |
| `world.time_skip` | C | `world`, `amount*`, `reason` |
| `chunk.load` | | `world`, `x`, `z`, `new` |
| `chunk.unload` | | `world`, `x`, `z` |
| `portal.create` | C | `world`, `blocks`, `reason`, `entity?` |
| `structure.grow` | C | `location`, `type`, `blocks`, `player?` |
