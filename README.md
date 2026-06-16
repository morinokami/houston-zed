# Houston for Zed

A Zed theme featuring cool blues, minty greens, and soft purples — a port of [Astro](https://astro.build)'s official [Houston theme for VS Code](https://github.com/withastro/houston-vscode).

## Installation

### As a dev extension

1. Open Zed and run `zed: extensions` from the command palette
2. Click **Install Dev Extension**
3. Select this directory

### As a local theme (no extension)

Copy the theme file into Zed's local themes directory:

```sh
mkdir -p ~/.config/zed/themes
cp themes/houston.json ~/.config/zed/themes/
```

Restart Zed, then select **Houston** via `theme selector: toggle` (`cmd-k cmd-t`).

## Customization

You can tweak individual colors without editing the theme file by using `theme_overrides` in your `settings.json`:

```json
{
  "theme_overrides": {
    "Houston": {
      "editor.background": "#17191e"
    }
  }
}
```
