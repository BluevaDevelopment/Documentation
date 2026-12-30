# Common Issues

## The Plugin Does Not Start

**Check Java.** BlueLua needs Java 17 or higher:

```bash
java -version
```

**Check the connection.** On the first start the plugin downloads its libraries from `repo.blueva.net` and Maven Central. If a firewall blocks them, the plugin turns itself off and the console says what failed. Once downloaded, they are not needed again until an update.

## My Script Does Not Load

Run `/bl list` to see its state, and `/bl errors <name>` to see why.

| Message | What to do |
|---------|------------|
| `there is no script '...'` | The file must be in `scripts/`, not in a subfolder, and end in `.lua` |
| `names may only use a-z, 0-9, _ and -` | Rename the file. Capital letters and spaces are not allowed |
| `a script and a project share this name` | Rename one of them |
| `needs '...', which is not loaded` | A project in `depends` is missing, disabled or has an error |
| `dependency cycle` | Two projects depend on each other. Connect one of them with [custom events](events.md#custom-events) |
| `unknown key in project.yml` | There is a typo in the file |

## I Changed the Script and Nothing Happens

- Did you run `/bl reload <name>`?
- If the reload failed, the **previous version is still running**. `/bl info <name>` shows whether the last reload failed
- After editing `settings.yml` of a script, reload it too. `watch` does not look at that file

## Common Errors

### `'wait' cannot wait here`

The main file cannot wait, nor can the functions listed in [Tasks & Waiting](tasks.md#wait). The same message appears with `http.get`, `players.offline` or a database query. Move the code to `script.load`, an event or a command.

### `cannot cancel after wait`

An event is over as soon as your function waits. Cancel or change it before the first `wait`.

### `attempt to index a nil value`

You used something that was not there. `ctx.player` is `nil` from the console, `event.item` with an empty hand, and `players.get` when the player is offline. Check first:

```lua
command("find", { args = { { "name", "string" } } }, function(ctx)
  local target = players.get(ctx.args.name)
  if not target then
    return ctx:fail("<red>They are not online.")
  end
  ctx:reply("<gray>They are in " .. target.world.name)
end)
```

### Too many instructions, or too much memory

Usually a loop that never ends. If the work really is that large, split it with `wait("1t")` or raise the [limits](configuration.md#limits).

## My Command Belongs to Another Plugin

Another plugin already uses that name. Yours works as `/bluelua:<name>`. Rename it, or add `override = true` to [take it](custom-commands.md#names-already-taken).

## Colours Show as Text

BlueLua uses [MiniMessage](https://docs.advntr.dev/minimessage/format.html): `<red>`, `<bold>`, `<gradient:#19c9ec:#023cff>`. If you have text with `&` codes, convert it with `text.legacy("&aHello")`.

## Players Can Use Colours or Click Actions in My Messages

Text written by a player is also read as MiniMessage when you join it to yours. Escape it:

```lua
command("say", { args = { { "message", "text" } } }, function(ctx)
  players.broadcast("<gold>" .. ctx.sender.name .. ": <white>" .. text.escape(ctx.args.message))
end)
```

## Holograms or NPCs Do Not Work

Holograms need Minecraft 1.19.4 or higher, and NPCs do not work on 1.18.2. Players see both from up to 64 blocks away.

## Still Stuck?

Ask on [Discord](https://discord.gg/CRFJ32NdcK). Include your server version, the output of `/bl status`, and that of `/bl errors <name>`.
