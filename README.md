# VS Code Settings

My VS Code setup: a minimal, distraction-free layout (activity bar, status bar and menu hidden), the Min Dark theme, Symbols icons and tools for C#/.NET, TypeScript and Claude Code.

## What's inside

| File | Content |
|---|---|
| `settings.json` | Editor, layout and formatting settings |
| `keybindings.json` | Custom keyboard shortcuts |
| `extensions.txt` | Extensions I use, one per line |

## How to use

1. Install the extensions:

   ```bash
   cat extensions.txt | xargs -L 1 code --install-extension
   ```

2. Copy `settings.json` and `keybindings.json` to your VS Code user folder:

   | OS | Folder |
   |---|---|
   | Windows | `%APPDATA%\Code\User` |
   | macOS | `~/Library/Application Support/Code/User` |
   | Linux | `~/.config/Code/User` |

Back up your own files first: these replace them.
