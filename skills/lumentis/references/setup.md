# Lumentis setup

Read this file only when configuration is missing or invalid, a named vault is not configured or the user requests setup changes. After setup succeeds, continue the active Lumentis request.

## Configure vaults

Store the configuration outside the skill and every vault:

- macOS: `~/.config/lumentis/config.json`
- Linux: `~/.config/lumentis/config.json`
- Windows: `%LOCALAPPDATA%\lumentis\config.json`

Use only this shape:

```json
{
  "vaults": [
    {
      "name": "Vault name",
      "path": "/absolute/path/to/the/vault",
      "purpose": "Short description of the knowledge kept here"
    }
  ]
}
```

Ask for the name, exact local vault path and short purpose. The path must identify the vault directory that contains the notes. `.obsidian`, when present, is inside that directory. It is not the vault path and its parent does not need to be named `.obsidian`.

If the Obsidian CLI is registered, use `obsidian vaults verbose` to list known vault paths and ask the user to confirm the selected path. Otherwise get the exact path from the operating system's file manager. On macOS, locate the vault in Finder and use **Copy as Pathname**. On Windows, use **Copy as path** or copy the full path from File Explorer. On Linux, use the file manager's location field or `realpath` for the selected directory. iCloud paths often have `Obsidian` as a normal parent folder.

Confirm that the directory exists, is accessible and has locally available note files before saving it. Never create a missing vault path. If a network mount, synchronized folder or iCloud item is unavailable, ask the user to locate, download or reconfigure it. Never guess a replacement.

To add, change or remove a vault later, edit only the configuration entry after confirming the intended name and path. Never change the vault or its files as part of configuration maintenance.

## Configure attachments

For each vault, open **Settings -> Files and links -> Default location for new attachments**, select **In the folder specified below** and enter `Attachments`. Apply the same convention on each device that edits a shared vault. Lumentis follows an existing vault convention or uses a top-level `Attachments/` folder when none exists. This setting does not need to block the active distillation.

## Enable recovery

For each device that edits a vault:

1. In **Settings -> Core plugins**, enable **File recovery**.
2. Open its settings and set snapshot retention to 30 days.
3. In **Settings -> Files and links -> Deleted files**, select **Move to Obsidian trash**.
4. In **Settings -> Files and links**, enable **Automatically update internal links** so Obsidian-aware moves and renames update links.

Apply these settings on the other participant's device for a shared vault. File Recovery is useful for short-term recovery but is not a complete backup.

## Enable the official Obsidian CLI

Install a current Obsidian desktop installer that supports the official CLI. In Obsidian, open **Settings -> General**, enable **Command line interface** and follow the registration prompt. Obsidian may need to be running when commands execute.

Restart the terminal, then verify registration:

- macOS or Linux: `command -v obsidian`, then `obsidian help`
- Windows PowerShell: `Get-Command obsidian`, then `obsidian help`

Registration can create a command, symlink or PATH entry. On macOS it normally creates `/usr/local/bin/obsidian`, so successful registration might not add a line to `.zshrc`. On Linux it can register `~/.local/bin/obsidian`; confirm that directory is on `PATH`. See the [official Obsidian CLI guide](https://obsidian.md/help/cli) for current installer requirements and troubleshooting.

Lumentis can still use focused Markdown file operations and `rg` when the CLI is unavailable.

## Optional local Git setup

Git is optional and no remote is required. Use one repository for each independently versioned vault. Initialize it and create commits manually outside a Lumentis run. A remote can be added later.

Consider excluding `.trash` so deleted notes do not remain indefinitely in repository history. Lumentis does not change `.gitignore` automatically.

For a shared or synchronized vault, designate one computer to run Git synchronization and create commits. Other devices can edit normal Obsidian notes, but they should not commit. A live `.git` directory synchronized through iCloud or another file-sharing service can still conflict or become corrupt. Keep backups and let synchronization finish before using Git from a different computer.
