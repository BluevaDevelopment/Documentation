# Commands and Permissions

**Notation:**
- `<required>`: required parameter
- `[optional]`: optional parameter
- `<a|b>`: choose one

Main command: `/bluelua` (aliases `bl`, `lua`)

`<name>` is the name of a script or project, without `.lua`.

---

## Commands

| Command | Permission | Description |
|---------|-----------|-------------|
| `/bl help` | `bluelua.command.help` | Help |
| `/bl status` | `bluelua.command.status` | Version, loaded scripts, time spent and memory |
| `/bl list` | `bluelua.command.list` | Every script and its state |
| `/bl info <name>` | `bluelua.command.info` | Commands, events, tasks and dependencies of one |
| `/bl new <name> [script\|project]` | `bluelua.command.new` | Create one from a template and load it |
| `/bl reload [name\|all\|settings]` | `bluelua.command.reload` | Reload one, all, or `settings.yml` |
| `/bl enable <name>` | `bluelua.command.enable` | Turn on a disabled script |
| `/bl disable <name>` | `bluelua.command.disable` | Unload it and keep it off, also after a restart |
| `/bl check [name]` | `bluelua.command.check` | Look for errors without running anything: syntax, misspelled globals and projects used without declaring them |
| `/bl errors [name]` | `bluelua.command.errors` | The latest errors |
| `/bl profile [name]` | `bluelua.command.profile` | What takes the most time |
| `/bl watch <on\|off>` | `bluelua.command.watch` | Reload scripts as you save them |
| `/bl run <code>` | `bluelua.command.run` | Run a line of Lua |

## Permission Reference

| Node | Default | Grants |
|------|---------|--------|
| `bluelua.admin` | op | Every BlueLua command |
| `bluelua.command.<command>` | op | One command |

> `/bl run` can do anything a script can, including running console commands. Give it only to people who already have access to the server.

The commands your scripts create use whatever permission you set in them. See [Custom Commands](custom-commands.md).

---

## Finding Slow Scripts

`/bl status` shows the time scripts take per tick, averaged over the last five seconds. A tick has 50 ms in total.

If it is high, `/bl profile` lists each event, command and task with its total time, how many times it ran and its slowest run. The figures start from the last reload of each script.

The usual fixes:

- Use [event filters](events.md#filters) instead of an `if` inside the handler
- Avoid `player.look` and `block.physics`
- Update sidebars and menus every second or two, not every tick
- Split long loops with `wait("1t")`
