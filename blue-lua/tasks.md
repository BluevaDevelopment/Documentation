# Tasks & Waiting

## Durations

Wherever a time is expected you can write a number of seconds or a text:

| Text | Meaning |
|------|---------|
| `"10t"` | 10 ticks, half a second |
| `"500ms"` | Milliseconds |
| `"5s"`, `"2m"`, `"1h"`, `"1d"` | Seconds, minutes, hours, days |
| `"1h30m"` | They can be combined |

Times are rounded up to whole ticks (50 ms).

## wait

`wait` pauses your function. The server keeps running.

```lua
command("countdown", { players_only = true }, function(ctx)
  for number = 3, 1, -1 do
    ctx.player:title("<yellow>" .. number)
    wait("1s")
  end
  ctx.player:title("<green>Go!")
end)
```

It works in event handlers, commands, tasks, and menu, NPC and form callbacks.

It does **not** work in:

- The main file while it loads. Use `script.load`
- `script.unload`
- Functions called through `export`, `suggest`, placeholders and sidebar lines
- Coroutines you create yourself, or callbacks of Lua functions such as `table.sort`

If the function belongs to a player and they leave, it stops there: whatever comes after the `wait` does not run.

> **After a `wait`, the event is over.** You can still read its fields, but no longer change or cancel it. Cancel first, wait later.

## Tasks

```lua
task.after("10s", function()
  players.broadcast("<yellow>Ten seconds later")
end)

task.every("5m", function()
  players.broadcast("<aqua>Remember to vote!")
end)

task.cron("0 20 * * 5", function()
  players.broadcast("<gold>Friday event starting now!")
end)
```

| Function | What it does |
|----------|--------------|
| `task.after(delay, fn, ...)` | Once, after a while |
| `task.every(interval, [options], fn)` | Repeatedly |
| `task.cron(expression, fn)` | At fixed times: minute, hour, day, month, weekday, in the server's time zone |
| `task.next_tick(fn, ...)` | On the next tick |
| `task.spawn(fn, ...)` | Right now, without holding up the code that follows |
| `task.sync([subject], fn, ...)` | On the thread that owns a location, entity or block. See [Folia](#folia) |

Extra values after the function are passed to it.

`task.every` accepts `delay`, the time before the first run (the interval by default), and `times`, how many runs. The function receives the task itself:

```lua
task.every("1s", { delay = 0, times = 10 }, function(self)
  log.info("Run number " .. self.runs)
  if players.count() == 0 then
    self:cancel()
  end
end)
```

Every task has `cancel()`, `active` and `runs`.

- If a run is still waiting when the next one is due, that one is skipped
- A repeating task that fails 10 times in a row is cancelled, with a warning
- Tasks end by themselves when the script unloads

## Functions That Wait by Themselves

Some functions look something up outside the game. They pause your function until the answer is there, and follow the same rules as `wait`:

`players.offline`, `store.flush`, `http.get`, `http.post`, `http.request`, and `query`, `execute` and `transaction` on a database.

```lua
command("seen", { args = { { "name", "offline_player" } } }, function(ctx)
  local target = players.offline(ctx.args.name)
  if not target then
    return ctx:fail("<red>That player has never been here.")
  end
  ctx:reply("<gray>Last seen on " .. time.date("%d/%m/%Y %H:%M", target.last_seen))
end)
```

## Folia

Folia splits the world into regions, each with its own thread. Event handlers and commands already run in the right place, so most scripts work unchanged.

Tasks are the exception, since they belong to no place. To touch the world from one, say where:

```lua
local chest = loc(100, 64, 100)

task.every("10m", function()
  task.sync(chest, function()
    chest:block().type = "chest"
  end)
end)
```

This also works on Spigot and Paper, so a script written this way runs everywhere. `server.folia` tells you where you are.
