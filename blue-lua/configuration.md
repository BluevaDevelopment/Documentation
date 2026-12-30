# Configuration

Everything is in `plugins/BlueLua/settings.yml`. The settings of your own scripts are [separate files](storage.md#settings-files).

---

## Metrics and updates

```yaml
metrics: true
check_for_updates: true
```

`metrics` sends anonymous statistics to bStats. `check_for_updates` tells the console when there is a newer version. Both apply on restart.

## Scripts

```yaml
watch: false
save_interval: 60
```

| Setting | Meaning |
|---------|---------|
| `watch` | Reload a script a moment after its files are saved. `/bl watch on` turns it on until the next restart |
| `save_interval` | Seconds between saves of script data. The minimum is 5 |

Both apply on restart. `watch` is handy while you write; on a live server it is safer to reload by hand.

## Limits

```yaml
limits:
  instructions: 10000000
  memory_mb: 128
  tasks: 10000
```

| Setting | Meaning |
|---------|---------|
| `instructions` | Lua instructions a single run may execute before it is stopped |
| `memory_mb` | Megabytes a single run may allocate |
| `tasks` | Scheduled tasks one script may hold |

They stop a mistake, such as a loop that never ends, from freezing the server. A run is one event, command or task, and the count starts again after each `wait`.

The defaults are generous. If a script reaches them, first try splitting the work:

```lua
command("replace", { permission = "admin" }, function(ctx)
  local world = worlds.get("world")
  for x = 0, 200 do
    for z = 0, 200 do
      world:block(x, 64, z).type = "grass_block"
    end
    wait("1t")
  end
  ctx:reply("<green>Done.")
end)
```

## Security

```yaml
java_access: false
```

Lets scripts reach any Java class. With it, a script can do anything the server can, including reading files and stopping it. Leave it off unless you have read every script you run.

Scripts that use it are outside the compatibility promise, since they depend on the internals of the server.

## Applying Changes

```
/bl reload settings
/bl reload
```

The first reads `limits` and `java_access` again. The second reloads the scripts, which is when they take effect. Everything else needs a restart.
