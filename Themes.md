# Themes

Kiri has 27 built-in themes and supports your own as JSON files. Your choice is remembered and applies to the interactive shell and to direct commands. Output that goes to a file or another program has no colors.

## Commands

```sh
# Show the active theme
kiri theme

# List all themes with a color preview
kiri theme list

# Switch to a theme
kiri theme catppuccin-mocha
```

Upper and lower case don't matter in theme names.

## Built-in themes

| Family | Names |
| --- | --- |
| Default | `default` |
| Vesper | `vesper` |
| Catppuccin | `catppuccin-latte`, `catppuccin-frappe`, `catppuccin-macchiato`, `catppuccin-mocha` |
| Nord | `nord` |
| Dracula | `dracula` |
| Everforest | `everforest-dark-hard`, `everforest-dark-medium`, `everforest-dark-soft`, `everforest-light-hard`, `everforest-light-medium`, `everforest-light-soft` |
| Gruvbox | `gruvbox-dark-hard`, `gruvbox-dark-medium`, `gruvbox-dark-soft`, `gruvbox-light-hard`, `gruvbox-light-medium`, `gruvbox-light-soft` |
| Rosé Pine | `rose-pine`, `rose-pine-moon`, `rose-pine-dawn` |
| Tokyo Night | `tokyo-night`, `tokyo-night-storm`, `tokyo-night-moon`, `tokyo-night-day` |

## Custom themes

1. Go to `<data_dir>/themes/`. See [Configuration and Files](Configuration-and-Files#data-directory) for its location.
2. Copy `_example.json` to a new file, such as `my-theme.json`, and change the colors.
3. Run `kiri theme my-theme`.

The filename without `.json` is the theme's name. Kiri ignores files that start with `_` or `.`. A custom theme replaces a built-in theme with the same name.

### Colors

Every field is optional and takes a `#RRGGBB` color. Fields you leave out use the color from `default`:

```json
{
  "prompt": "#cba6f7",
  "accent": "#89b4fa",
  "text": "#cdd6f4",
  "muted": "#7f849c",
  "selectionFg": "#cdd6f4",
  "selectionBg": "#313244",
  "service": "#89dceb",
  "info": "#a6e3a1",
  "warning": "#f9e2af",
  "error": "#f38ba8"
}
```
