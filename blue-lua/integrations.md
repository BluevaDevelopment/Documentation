# Integrations

Every integration is optional. Without the plugin it needs, calling the function raises an error that says which one is missing.

---

## Economy

With [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin:

```lua
command("buyfly", { players_only = true }, function(ctx)
  local player = ctx.player
  if not economy.take(player, 500) then
    return ctx:fail("<red>You need " .. economy.format(500))
  end
  player.allow_flight = true
  ctx:reply("<green>You can fly until you leave.")
end)
```

| Function | Returns |
|----------|---------|
| `economy.balance(player)` | Number |
| `economy.has(player, amount)` | Whether they have that much |
| `economy.give(player, amount)` | Whether it worked |
| `economy.take(player, amount)` | Whether it worked |
| `economy.format(amount)` | Text with the currency |

They also accept offline players from `players.offline`.

## Permissions and Groups

With Vault and a permissions plugin, such as LuckPerms:

| Function | What it does |
|----------|--------------|
| `permissions.add(player, node)` | Give a permission |
| `permissions.remove(player, node)` | Take it away |
| `permissions.group_add(player, group)` | Add them to a group |
| `permissions.group_remove(player, group)` | Take them out |
| `permissions.groups(player)` | List of their groups |

To check a permission use `player:has_permission(node)`, which does not need Vault.

## Placeholders

With [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) your scripts can create placeholders for scoreboards, tab lists and other plugins:

```lua
local kills = store.map("kills")

on("script.load", function()
  placeholders.register("kills", function(player)
    return player and tostring(kills:get(player.uuid, 0)) or "0"
  end)

  placeholders.register("top", function(player, params)
    local entry = kills:top(10)[tonumber(params) or 1]
    return entry and tostring(entry.value) or "-"
  end)
end)
```

| You register | It is used as |
|--------------|---------------|
| `kills` | `%bluelua_kills%` |
| `top` | `%bluelua_top_1%`, where `params` is `"1"` |

`player` may be `nil` if the player is offline. The function has to return text, and cannot `wait`.

To read placeholders from other plugins:

```lua
command("mytime", { players_only = true }, function(ctx)
  ctx:reply(ctx.player:placeholder("<gray>You have played %statistic_hours_played% hours"))
end)
```

Without a player, as in tasks, use `server:placeholder(text)`. It works with those that do not depend on one.

## Other Plugins

```lua
on("server.ready", function()
  local luckperms = server:plugin("LuckPerms")
  if luckperms and luckperms.enabled then
    log.info("LuckPerms " .. luckperms.version .. " found")
  end
end)
```

`server:plugin(name)` returns `nil` when it is not installed.

## Custom Items

`item` accepts items from **ItemsAdder**, **Oraxen** and **Nexo**, with the name of the plugin in front:

```lua
command("ruby", { players_only = true }, function(ctx)
  ctx.player:give(item("itemsadder:ruby"))
end)
```

ItemsAdder ids with their own namespace, such as `myitems:ruby`, are not supported yet.

---

## Web Requests

```lua
command("joke", function(ctx)
  local response = http.get("https://official-joke-api.appspot.com/random_joke", { timeout = "5s" })
  if response.status ~= 200 then
    return ctx:fail("<red>No jokes today.")
  end
  local joke = json.decode(response.body)
  ctx:reply("<yellow>" .. text.escape(joke.setup))
  wait("2s")
  ctx:reply("<green>" .. text.escape(joke.punchline))
end)
```

`http.get(url, [options])`, `http.post(url, [options])` and `http.request(method, url, [options])`, with the options `body`, `headers` and `timeout` (15 seconds by default, 2 minutes at most).

They return `status`, `body` and `headers`, and [wait](tasks.md#functions-that-wait-by-themselves) without blocking the server. If there is no answer at all they raise an error, which you can catch with `pcall`.

### Discord webhook

```lua
local webhook = config.load({ webhook = "" }).webhook

on("player.death", function(event)
  if webhook == "" then
    return
  end
  http.post(webhook, {
    headers = { ["Content-Type"] = "application/json" },
    body = json.encode({ content = event.player.name .. " died" }),
  })
end)
```

> Keep addresses and passwords in the settings file, not in the code, so you can share the script safely.

---

## BungeeCord and Velocity

`player:connect("lobby")` sends a player to another server of the network. On Velocity, `bungee-plugin-message-channel` has to be enabled, as it is by default.

To exchange messages with other plugins or a client mod, use plugin channels:

```lua
channels.on("myserver:updates", function(player, data)
  log.info("Received from " .. player.name .. ": " .. data)
end)

command("ping", { players_only = true }, function(ctx)
  channels.send(ctx.player, "myserver:updates", "hello")
end)
```

> Anybody with a modified client can send messages to a channel. Never trust what arrives without checking it.

---

## Checking What Is Available

```lua
on("server.ready", function()
  if not server:supports("placeholders") then
    log.warn("Install PlaceholderAPI to get the placeholders")
  end
end)
```

| Feature | True when |
|---------|-----------|
| `"economy"` | Vault is installed |
| `"placeholders"` | PlaceholderAPI is installed |
| `"forms"` | Floodgate or Geyser is installed |
| `"dialogs"` | The server supports dialogs |
| `"folia"` | The server is Folia |
| `"event:<name>"` | That event exists on this server |
| `"attribute:<name>"` | That [attribute](lua-api.md#attributes) exists |
| `"entity:<type>"` | That entity exists, such as `"entity:mannequin"` |
| `"plugin:<name>"` | That plugin is installed and enabled |
