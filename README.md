# Modus Vivendi for The Lounge

A dark, high-contrast theme for [The Lounge](https://thelounge.chat/) IRC client,
based on the [Modus Vivendi](https://github.com/protesilaos/modus-themes) palette
by Protesilaos Stavrou.

The default dark theme ("Morning") is fairly muted. This theme uses Modus Vivendi's
near-black backgrounds with bright foreground/accent colors, aiming for WCAG AAA
contrast for normal message text and nick colors.

## Palette mapping

| Role | Modus Vivendi color |
| --- | --- |
| Chat background | `#000000` (`bg-main`) |
| Sidebar/form background | `#1e1e1e` (`bg-dim`) |
| Main text | `#ffffff` (`fg-main`) |
| Muted text | `#b0b0b0` |
| Links | `#2fafff` (`blue`) |
| Buttons/accents | `#44bc44` (`green`) |
| Headings | `#c6daff` (`fg-alt`) |
| Date marker | `#44bc44` |
| Unread marker | `#ff5f59` (`red`) |
| Mention highlight | `#381d0f` (`bg-yellow-nuanced`) with `#fec43f` border |
| Active channel | `#2f447f` (`bg-completion`) |

The 32 The Lounge nickname colors are taken from the Modus accent families
(`red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, and the uncommon accents),
and all of them have strong contrast on the `#000000` chat background.

IRC formatting colors (0–98) are also remapped: foreground colors are shifted
to the Modus palette where needed, and background colors are converted to dark
Modus backgrounds so that default white text stays readable on them.

## Installation

### From this directory (local package)

From the machine running The Lounge:

```sh
thelounge install file:/home/user/thelounge-theme-modus-vivendi
```

Or, if you copied the folder somewhere else:

```sh
cd /path/to/containing/folder
thelounge install "file:$PWD/thelounge-theme-modus-vivendi"
```

Then either:

- Open The Lounge settings → Appearance/Theme and select **Modus Vivendi**, or
- Set it as the default for new users in `~/.thelounge/config.js`:

```js
theme: "thelounge-theme-modus-vivendi",
```

Restart The Lounge if the theme does not show up immediately.

If you're using the linuxserver Docker image, copy the theme into the config directory and try something like the following:

```sh
docker exec -it thelounge s6-setuidgid abc thelounge install file:/config/thelounge-theme-modus-vivendi
```

## Notes

- Compatible with The Lounge v4.5.x (including the LinuxServer image) as well as newer master builds. In v4.5.x the message input background is hardcoded white, so this theme overrides `#form` explicitly.
- The theme relies on The Lounge's CSS custom properties, but also overrides
  the built-in light-mode hardcoded colors (inputs, menus, code blocks, previews,
  settings cards, etc.).
- The Modus palette values come from `modus-themes.el` in
  `protesilaos/modus-themes`.

## AI Disclosure

This was drafted by Deepseek V4.1 Flash 1214 and supervised by Daniel

## License

MIT
