# Languages & Global Values

Since 3.7.0, every text of Blue Arcade lives in **one file per language**, and the values shared by all of them (server name, colors, prefix) live in `global.yml`.

## Files

| File | Contents |
|------|----------|
| `plugins/BlueArcade3/global.yml` | Server name, website, colors, separators and prefix, shared by every language |
| `plugins/BlueArcade3/language/en.yml` | English texts |
| `plugins/BlueArcade3/language/es.yml` | Spanish texts |

Apply your changes with `/baa reload lang` and `/baa reload global`, or `/baa reload all`.

## Changing the Server Name, Colors or Prefix

Edit `global.yml` once and every language uses it:

```yaml
server:
  name: 'My Server'
  website: 'www.example.com'

colors:
  primary: 'aqua'
  secondary: 'light_purple'

prefix: '<bold><gradient:{color_primary}:{color_secondary}>{server_name}</gradient></bold> <gray>»</gray>'
```

Texts use these values as `{server_name}`, `{server_website}`, `{color_primary}`, `{color_secondary}`, `{prefix}` and so on.

### Different Values for One Language

Each language file starts by reading its values from `global.yml`. Replace a `{global:...}` with your own text to change it only in that language:

```yaml
# language/es.yml
server:
  name: 'Mi Servidor'
  website: '{global:server.website}'
```

## Adding Your Own Values

Add any key to `global.yml` and use it as `{global:key}` in languages, menus, items and scoreboards:

```yaml
# global.yml
discord: 'discord.gg/example'
```

```yaml
# Any text
- '<gray>Join us at {global:discord}</gray>'
```

## Syntax Errors

If a language file or `global.yml` has a syntax error, the plugin still loads. The console shows the line to fix, the file is not modified, and the last working texts are used until you correct it.

## Updating from 3.6 or Older

Nothing has to be done by hand. On the first startup:

- Your language files are merged into the new single files, keeping your changes. The old ones are saved in `plugins/BlueArcade3/backup/language`.
- The server name, website, colors and prefix of your default language are moved to `global.yml`. Languages where you had not changed them use those values too.
