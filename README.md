# Everforest

A [themectl](https://github.com/Nico-Mayer/themectl) theme family.

```bash
themectl install https://github.com/Themectl-Themes/everforest
```

## Variants

| variant | appearance |
| --- | --- |
| `everforest/dark-hard` | dark |

Only the hard dark variant is ported so far.

## Integrations

| integration | source |
| --- | --- |
| ghostty, helix, zed, vscode | theme name only |
| eza, yazi, rio | bundled |
| windows-terminal | scheme from [iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes), tab and title bar colors bundled |

VS Code uses `sainnhe.everforest`, which picks hard, medium or soft through its
own `everforest.darkContrast` setting. themectl only sets the theme name.

`delta.gitconfig` is not a themectl integration. It ships here so a git config
can include `~/.config/themectl/current/delta.gitconfig`.
