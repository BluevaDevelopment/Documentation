# Why Blue Arcade Uses Dynamic Arenas

Every match of a **dynamic arena** runs in a fresh temporary world created from a saved template. When the match ends, the world is deleted, and the next match starts from a clean copy.

Older versions also had **static arenas**, which ran inside a persistent world and restored it block by block after each match. They were **removed in 3.7.0**, and existing ones are [converted automatically](#static-arenas-from-older-versions).

## Advantages

### Clean and Fast Resets

Restoring a persistent world took longer the more blocks a match changed: at 2,000 blocks per tick, an arena with 500,000 changed blocks needed 12.5 seconds, and one with 5,000,000 needed more than two minutes.

A dynamic arena has nothing to repair. It only has to load a new copy of the template, no matter how many blocks were changed.

### Arena On Demand

Arena On Demand can create extra instances of an arena when more players need to join, because each match runs in its own temporary world.

### Replays, Podiums and Tie-Breaks

The [replay system](replay-system.md) rebuilds a match inside a fresh copy of the arena template. [Podiums and tie-breaks](podiums.md) are also built around isolated match worlds.

### Easier Debug Sharing

If you report a bug, you can send the template of the affected arena instead of a full server world.

## Static Arenas from Older Versions

When you update to 3.7.0, every static arena is converted to dynamic on the first startup. There is nothing to run by hand.

- **Backup**: the original files of each arena are saved in `plugins/BlueArcade3/backup/` first.
- **State**: arenas that were enabled stay enabled.
- **What is copied**: blocks, chest contents, sign text, heads, banners, item frames, paintings, armor stands, displays and mobs without AI.
- **What is not copied**: mobs with AI and dropped items.

The server may lag until the conversion finishes. Check your arenas afterwards, before opening the server to players.

### If an Arena Cannot Be Converted

Its files are left as they were and the console explains the reason. Fix it, then restart the server or run this from the console:

```text
/baa arena migrate [id]
/baa arena migrate [id] confirm
```

The confirmation must be run within 30 seconds.

### On Folia

Static arenas cannot be converted on Folia. Start the server once with Paper to convert them, and then go back to Folia.

## Virtual Arenas

Dynamic arenas are the default and the recommended type for production. They can be converted to the experimental [virtual arena](virtual-arenas.md) type with `/baa arena migrate [id] virtual`, also from the console and with a backup.
