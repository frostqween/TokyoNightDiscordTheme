# Tokyo Night Discord Theme

A Discord theme based on the [Tokyo Night](https://marketplace.visualstudio.com/items?itemName=enkia.tokyo-night) VS Code color scheme. Works with BetterDiscord and Vencord.

## Screenshots

### Basic view (barebone server)

![Basic example](assets/basic.png)

### Full server

![Server example](assets/server.png)

### Settings modal

![Settings modal](assets/settings.png)

## Color Palette

The theme uses the Tokyo Night color palette throughout the Discord UI.

| Color       | Hex       | Usage                           |
|-------------|-----------|---------------------------------|
| Red         | `#f7768e` | Keywords, HTML elements, danger |
| Orange      | `#ff9e64` | Number/Boolean constants        |
| Yellow      | `#e0af68` | Function parameters, warnings   |
| Green       | `#9ece6a` | Strings, CSS class names        |
| Teal        | `#73daca` | Object keys, Markdown links     |
| Light Cyan  | `#b4f9f8` | Regex literals                  |
| Cyan        | `#2ac3de` | Language support functions       |
| Sky Blue    | `#7dcfff` | Object properties, headings     |
| Blue        | `#7aa2f7` | Function names, accent color    |
| Purple      | `#bb9af7` | Control keywords, storage types |
| White       | `#c0caf5` | Variables, class names          |
| Foreground  | `#a9b1d6` | Editor foreground               |
| Comments    | `#565f89` | Comments, muted text            |
| Background  | `#1a1b26` | Main background (Night variant) |

## Installation

### BetterDiscord

1. Download `tokyo-night.theme.css` and `tokyo-night.css`.
2. Place both files in your BetterDiscord themes folder (Settings > Themes > Open Themes Folder).
3. Open `tokyo-night.theme.css` and change the `@import` line to load the local file:
   ```css
   @import url("./tokyo-night.css");
   ```
4. Enable the theme in Settings > Themes.

### Vencord

1. Go to Settings > Vencord > Themes.
2. Paste the raw GitHub URL of `tokyo-night.theme.css` into the theme URL field:
   ```
   https://raw.githubusercontent.com/frostqween/TokyoNightDiscordTheme/main/tokyo-night.theme.css
   ```
   This will pull `tokyo-night.css` automatically via the `@import` inside the file.
3. Enable the theme.

Alternatively, you can download both CSS files and load them locally the same way as BetterDiscord.

## Credits

- Inspired by [Dyzean/Tokyo-Night](https://github.com/Dyzean/Tokyo-Night) Discord theme
