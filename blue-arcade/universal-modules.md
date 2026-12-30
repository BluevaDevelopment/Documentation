# Universal Modules

**Universal modules** are the module format of Blue Arcade, distributed as `.bamodule` files. A universal module ships its game logic as sandboxed Lua scripts instead of compiled Java, and the same file runs on every platform Blue Arcade supports.

Since **3.7.0**, universal modules are the only format offered by the module store and by automatic updates. The versions published in the store require Blue Arcade 3.7.0 or newer.

| Term | Format | Meaning |
|------|--------|---------|
| Universal module | `.bamodule` | Lua source in a sandboxed archive. One file runs on every platform |
| Legacy module | `.jar` | Compiled Java, one build per platform, full server privileges. Deprecated |

All 27 official minigames are universal modules. Their source is at [BlueArcade_Modules](https://github.com/BluevaDevelopment/BlueArcade_Modules).

## Legacy Modules

The `.jar` modules used before 3.7.0 are called **legacy modules** and are **deprecated**. The ones you have installed keep working, but Blue Arcade no longer downloads or updates them, and their Java API stays at version 3.5 with no new features.

Support for the legacy format will be removed in a later version. When that happens, Blueva will port third party modules to the universal format **for free**, so no module is left behind.

### Updating from 3.6 or Older

With automatic module updates enabled (the default), official `.jar` modules are replaced by their universal version when the server starts. Your arenas, settings and language files are kept, and the old `.jar` is saved in `plugins/BlueArcade3/modules/.previous`.

If both versions of a module are installed, only the universal one is loaded.

## Why the Change

### One module, every platform

A legacy module has to be written once per platform. Several official minigames already ship a Minecraft build and a Hytale build of the same game, and every new backend multiplies that cost.

A universal module is written against a platform neutral API, so it is written once and runs on every backend. Only the binding layer inside Blue Arcade has to be ported, and that is work Blue Arcade has to do anyway.

### Sandboxing

A legacy module runs as arbitrary Java code with full plugin privileges: filesystem, network, reflection, process execution. There is no technical barrier between a module you install and your server.

A universal module runs inside a Lua sandbox with a curated set of capabilities. It can only do what the API allows, and sensitive capabilities such as running commands or accessing the internet need [your approval](#permissions). This is also a requirement of the marketplaces we want to distribute through.

### Anyone can write a minigame

Writing a legacy module requires Java or Kotlin, a build system, and familiarity with the Bukkit event model. Writing a universal module requires a text editor. That difference decides how many people can build for Blue Arcade at all.

### Version support stops being a per module problem

Supporting a range of Minecraft versions from a legacy module is painful, and every module pays that cost separately: renamed materials, renamed sounds and particles, block data replacing data values, item and entity changes, and reflection wherever the API falls short. Across the official modules alone there are hundreds of places where a version difference can break something.

A universal module never names a platform value. It says `minecraft:snow_block` and `minecraft:block.snow.break`, and Blue Arcade resolves those to whatever the running server version calls them. Supporting a new Minecraft release becomes one Blue Arcade update instead of 27 module updates, and a module written today keeps working years later without its author touching it.

### Virtual worlds need it

Since 3.6.0, Blue Arcade ships experimental [virtual arenas](virtual-arenas.md): matches held in memory and rendered to players through packets instead of real server worlds. In a virtual world the server fires no Bukkit events, and every legacy module is built on exactly those events.

Virtual worlds therefore cannot work with legacy modules. They need modules that listen to Blue Arcade's own event stream, which is the same thing cross platform modules need: a virtual arena only accepts universal `.bamodule` minigames. One design solves both.

## Using Universal Modules

Install them from the store:

```text
/baa module store download [module_id]
```

Or put the `.bamodule` file in `plugins/BlueArcade3/modules/` and run `/baa module load [module_id]`. Modules downloaded with the command are verified with a digital signature, and are not installed if they have been modified.

### Automatic Updates

Installed modules are checked for updates on startup and every 30 minutes. Configure it in `settings.yml`:

```yaml
updates:
  module_updates:
    enabled: true
    run_on_startup: true
    check_interval_minutes: 30
```

- An update waits until no arena is playing the module.
- If the new version does not load, the previous one is restored.

## Permissions

A universal module cannot run commands or access the internet unless it asks for it and you approve it. You are asked when you install the module, or when an update needs something new.

| Permission | Allows the module to |
|------------|----------------------|
| `commands.console` | Run commands from the console |
| `commands.player` | Run commands as a player |
| `network.access` | Access the internet and download files into its own folder |
| `achievements.commands` | Run the commands you add as rewards in its `achievements.yml` |

Review or change them at any time:

```text
/baa module permissions [module_id]
/baa module allow [module_id] [permission]
/baa module deny [module_id] [permission]
```

Official modules downloaded from the store are approved automatically. For example, Chairs and Block Party use `network.access` to download their music the first time. To approve them yourself like any other module, change this in `settings.yml`:

```yaml
modules:
  trust_official_modules: false
```

A permission you deny stays denied either way. Credit and XP rewards never need approval.

## Creating a Universal Module

Universal modules are authored with `bacli`, a standalone command line tool that scaffolds, validates, builds and tests a module without needing the Blue Arcade source:

```text
bacli init
bacli check
bacli build
bacli test
```

A module is a folder with a `module.toml` manifest, Lua sources under `src/`, and its settings and language files under `resources/`. Module scripts run on **Lua 5.5**.

### API Version

Universal modules have their own API version, independent from the version of Blue Arcade. It is currently **1.1**. Declare the one your module needs in `module.toml`, along with any permission it uses:

```toml
id = "my_module"
name = "My Module"
type = "MICROGAME"
api = "^1.1"
permissions = ["network.access"]
entry = "src/main.lua"
```

Only declare the permissions your module really needs, since server owners have to approve them.
