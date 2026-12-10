# Zellij Auto-Layout System

This directory contains custom zellij layouts and an auto-layout system that automatically selects the appropriate layout based on the current directory.

## Available Layouts

- **dev.kdl**: General development/project layout with editor, terminal, and file browser panes
- **dotfiles.kdl**: Specialized layout for working with chezmoi dotfiles
- **salt.kdl**: SaltStack project layout with specialized Salt and SSH tabs

For other directories, zellij's built-in default layout will be used.

Notes are managed in Obsidian, so the former `notes` layout was removed. The
`dev` and `project` layouts were merged into the single `dev` layout above.

The `dev` layout is also set as `default_layout` in `config.kdl`, so sessions
created through zellij's session manager (e.g. when zellij is launched as a
GUI application on macOS) still get a useful layout.

Command panes that need Homebrew-installed tools (`yazi`, `watch`, `chezmoi`)
are run through `zsh -lc` so that the login-shell PATH is available even when
zellij itself was launched by a GUI application with launchd's minimal PATH.
Panes running system tools (`echo`, `du`, `git`) don't need the wrapper.

## Layout Templating

The layouts are managed using chezmoi's templating system, which allows for reusing common components across multiple layouts:

- **zellij-swap-stacked-panes.tmpl / zellij-swap-floating*.tmpl**: Shared swap layouts for tiled and floating pane arrangements

To modify layouts:

1. Edit the `.kdl.tmpl` files in the chezmoi source directory
2. Apply changes with `chezmoi apply ~/.config/zellij/layouts/`

To add new shared components:

1. Create a new template in the `.chezmoitemplates` directory
2. Include it in your layouts with `{{ template "template-name.tmpl" . }}`

## Auto-Layout Script

The `auto_layout.sh` script provides several functions to streamline your zellij workflow:

### Main Commands

1. `zj [directory]`: Smart session management
   - If no directory is specified, uses the current directory
   - If a session for the directory already exists, attaches to it
   - Otherwise, creates a new session with the appropriate layout:
     - Uses `dotfiles` layout in chezmoi directories
     - Uses `salt` layout in SaltStack project directories
     - Uses `dev` layout in git repositories and directories with package.json, Cargo.toml, or Makefile
     - Uses zellij's built-in default layout elsewhere
   - Session names are derived from the directory name, sanitized and truncated
     to 32 characters (zellij derives a unix socket path from the session name,
     so long names cause session creation to fail)
   - If run inside a zellij session, adds a new tab with the detected layout
     in the target directory, and renames the session if it has an
     auto-generated `adjective-noun` name (deliberately-named sessions are
     left alone)

2. `zjs`: Interactive session selector
   - Lists all active sessions
   - Allows you to select a session to attach to
   - Uses `fzf` for fuzzy finding if available, otherwise shows a numbered menu

3. `zja`: Attach or create
   - If no sessions exist, creates a new one for the current directory
   - If sessions exist, shows the interactive session selector

4. `zji`: Use zoxide's interactive picker (`zi`) to choose a directory, then
   start/attach a session for it

## Usage Examples

```bash
# Start/attach to a session for the current directory
zj

# Start/attach to a session for a specific directory
zj ~/projects/my-project

# Select and attach to an existing session
zjs

# Attach to an existing session or create a new one
zja
```

## Layout Details

### Development Layout (dev.kdl)

- **Editor Tab**: Main editor with terminal and build/test panes
- **Files Tab**: Full-width file browser using yazi

### Dotfiles Layout (dotfiles.kdl)

- **Dotfiles Tab**: Editor with auto-refreshing chezmoi status
- **Chezmoi Tab**: Chezmoi diff, managed files, and data

### SaltStack Layout (salt.kdl)

- **Editor Tab**: Main editor with terminal
- **SSH Tab**: SSH connections to remote servers with Salt command reference
- **Files Tab**: Full-width file browser using yazi

## Custom Directory Rules

The auto-layout system detects the appropriate layout based on directory contents:

- **dotfiles layout**: Used in directories containing `.local/share/chezmoi` or with `dotfiles` in the name
- **salt layout**: Used in directories with `salt` and `pillar` subdirectories, or with `Saltfile`, or with `srv/salt` subdirectory, or with `salt` in the directory name
- **dev layout**: Used in directories with `.git`, `package.json`, `Cargo.toml`, or `Makefile`
- **default zellij layout**: Used in all other directories

## Customization

To add more layout detection rules, edit the `auto_layout.sh` script and modify the conditions in the `detect_layout()` function.

You can also use zellij's built-in layout switching capabilities with `Ctrl+p` followed by `Space` to cycle through available layouts.
