# Custom Commands

```lua
command("hello", function(ctx)
  ctx:reply("<green>Hello!")
end)
```

With options:

```lua
command("pay", {
  description = "Send money",
  permission = "shop.pay",
  players_only = true,
  cooldown = "5s",
  args = {
    { "target", "player" },
    { "amount", "integer", min = 1 },
    { "note", "text", optional = true },
  },
}, function(ctx)
  local target, amount = ctx.args.target, ctx.args.amount
  ctx:reply("<green>Sent " .. amount .. " to " .. target.name)
  target:send("<green>" .. ctx.player.name .. " sent you " .. amount)
end)
```

The plugin checks permission, arguments and cooldown, and answers the player when something is wrong. Your function only runs when everything is right.

---

## Options

| Option | Default | Meaning |
|--------|---------|---------|
| `description` | empty | Shown in the server help |
| `usage` | generated | Text shown when the command is misused |
| `aliases` | none | List of other names |
| `permission` | none | Who may use it. Without one, everybody |
| `permission_message` | built in | Shown to those without permission |
| `players_only` | `false` | Refuse the console |
| `cooldown` | none | Time between uses, per player |
| `cooldown_message` | built in | `{remaining}` is replaced with the time left |
| `args` | free | The arguments, see below |
| `sub` | none | Subcommands, see below |
| `run` | | The function, when you prefer it inside the options |
| `override` | `false` | Take the name even if another plugin has it |

## Arguments

Each argument is `{ name, type }` plus any of `optional`, `default`, `min`, `max` and `suggest`.

| Type | You receive |
|------|-------------|
| `string` | One word, or several `"in quotes"` |
| `text` | The rest of the line. It must be the last one |
| `integer`, `number` | A number, checked against `min` and `max` |
| `boolean` | `true` or `false`. Accepts `on`/`off` and `yes`/`no` |
| `player` | An online player |
| `players` | A list of players. Accepts `@a`, `@p`, `@r` and `@s` |
| `offline_player` | The name typed. Look it up with `players.offline` |
| `world` | A world |
| `material`, `entity_type`, `sound` | The key, such as `"diamond_sword"` |
| `location` | Three coordinates. Accepts `~` |
| `duration` | Seconds. Accepts `10s`, `5m`, `1h30m` |
| `{ "easy", "hard" }` | One of the choices |

- Optional arguments go after the required ones
- An argument with a `default` is optional
- Without `args`, `ctx.args` is a plain list with every word
- `players` selectors require the `minecraft.command.selector` permission

### Suggestions

Most types complete themselves. For your own list use `suggest`:

```lua
local warps = store.map("warps")

command("warp", {
  players_only = true,
  args = {
    { "name", "string", suggest = function() return warps:keys() end },
  },
}, function(ctx)
  local warp = warps:get(ctx.args.name)
  if not warp then
    return ctx:fail("<red>There is no warp with that name.")
  end
  ctx.player:teleport(loc(warp.x, warp.y, warp.z, warp.world))
end)
```

The function receives `ctx`, with the words already typed in `ctx.args`. It cannot `wait`.

## Subcommands

```lua
command("team", {
  description = "Teams",
  sub = {
    create = {
      permission = "teams.create",
      args = { { "name", "string" } },
      run = function(ctx)
        ctx:reply("<green>Created " .. ctx.args.name)
      end,
    },
    list = {
      run = function(ctx)
        ctx:reply("<gray>No teams yet.")
      end,
    },
  },
}, function(ctx)
  ctx:reply("<gray>Use /team create or /team list")
end)
```

Subcommands accept the same options and can have their own `sub`. They inherit `permission`, `permission_message` and `players_only`. The last function is optional: without it, a bare `/team` shows the usage.

## The ctx Object

| Member | Meaning |
|--------|---------|
| `ctx.sender` | Who ran it: a player or the console |
| `ctx.player` | The player, or `nil` from the console |
| `ctx.args` | The arguments, by name |
| `ctx.label` | The name or alias that was typed |
| `ctx:reply(text)` | Answer the sender |
| `ctx:usage()` | Show how the command is used |
| `ctx:fail([text])` | Answer and do not spend the cooldown |

The console has `name`, `send(text)` and `has_permission(node)`.

The cooldown is only spent when the command works. It is not spent if you call `ctx:fail`, if there is an error, or if you return `false`, which also shows the usage.

## Names Already Taken

- **By another script**: the second one does not load, and the error says who has the name
- **By another plugin**: the other plugin keeps it. Yours works as `/bluelua:<name>`, with a warning in the console. Use `override = true` to take it
- `bluelua`, `bl` and `lua` are reserved

`command` returns an object with `remove()`, in case you want to take the command away before the script unloads.
