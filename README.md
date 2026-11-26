# Dotfiles

Managed with [chezmoi](https://www.chezmoi.io/).

## What's included

- **Neovim** (`~/.config/nvim`) – Full IDE setup with LSP, Telescope, Neo-tree, and more
- **tmux** (`~/.config/tmux/tmux.conf`) – Terminal multiplexer with vim-tmux-navigator
- **Rex** (`~/.config/rex/init.lua`) – Tmux-style prefix, popups, and custom actions for the [Rex](https://www.superlogical.com/rex) terminal multiplexer

## Setup on a new machine

### One-liner (macOS with Homebrew)

```bash
curl -fsSL https://raw.githubusercontent.com/FLoppix/dotfiles/master/install.sh | bash
```

Or clone and run locally:

```bash
git clone https://github.com/FLoppix/dotfiles.git ~/code/dotfiles
~/code/dotfiles/install.sh
```

### Manual steps

If you prefer to do it manually:

```bash
# 1. Install chezmoi
brew install chezmoi

# 2. Apply dotfiles
chezmoi init --apply https://github.com/FLoppix/dotfiles.git

# 3. Install tree-sitter CLI (required by nvim-treesitter)
brew install tree-sitter

# 4. Install TPM (Tmux Plugin Manager)
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# 5. Open Neovim to let plugins install automatically
nvim
```

Rex is a separate app install — get it from https://www.superlogical.com/rex. Its
config is applied by chezmoi like the rest; reload it with `rex config reload`.

## Day-to-day workflow

### Edit a config

```bash
# Edit in your editor, applies on save
chezmoi edit ~/.config/nvim/init.lua

# Or edit directly in the source directory
cd ~/code/dotfiles
nvim dot_config/nvim/init.lua
chezmoi --source ~/code/dotfiles apply
```

### See what would change

```bash
chezmoi --source ~/code/dotfiles diff
```

### Apply all changes

```bash
chezmoi --source ~/code/dotfiles apply
```

After changing the Rex config, reload it in the running server:

```bash
rex config check          # validate without applying
rex config reload         # apply to the running server
```

### Update from remote

```bash
chezmoi update
```

### Add a new file to dotfiles

```bash
chezmoi add ~/.someconfig
chezmoi cd
git add .
git commit -m "Add someconfig"
git push
```

## Key Neovim mappings

| Key | Action |
|---|---|
| `<leader>e` | Toggle file tree (Neo-tree) |
| `<leader>ff` | Find files (Telescope, dotfiles included) |
| `<leader>fw` | Live grep (Telescope) |
| `<leader>fs` | Find symbols in buffer |
| `<leader>fS` | Find symbols in workspace |
| `<leader>cd` | List diagnostics (buffer) |
| `<leader>cD` | List diagnostics (global) |
| `<leader>ca` | Code actions |
| `<leader>rn` | Rename symbol |
| `gd` | Go to definition |
| `gr` | Find references |
| `K` | Hover docs |
| `dd` | Delete line without copying |
| `<leader>|` | Vertical split |
| `<leader>-` | Horizontal split |
| `<Tab>` / `<S-Tab>` | Cycle buffers |
| `<leader>bb` | Fuzzy switch buffer |
| `<leader>bd` | Delete buffer |
| `<C-s>` | Save buffer |

## Key tmux mappings

| Key | Action |
|---|---|
| `C-space` | Prefix key |
| `C-space + \|` | Split horizontal |
| `C-space + -` | Split vertical |
| `C-h/j/k/l` | Navigate panes (nvim splits first, then the pane) |
| `C-space + r` | Reload config |
| `C-space + arrows` | Resize panes |

## Key Rex mappings

Rex keeps its own defaults; the prefix sequences below mirror the tmux workflow.

| Key | Action |
|---|---|
| `C-space` | Prefix for the sequences below |
| `C-h/j/k/l` | Move between nvim splits, then out to the neighbouring Rex pane |
| `C-space + \|` | Split right |
| `C-space + -` | Split down |
| `C-space + c` | New tab |
| `C-space + n` / `p` | Next / previous tab |
| `C-space + 1`–`9` | Jump to tab N |
| `C-space + ,` | Rename tab (tmux `prefix + ,`) |
| `C-space + $` | Rename session (tmux `prefix + $`) |
| `C-space + l` | Rename pane |
| `C-space + z` | Zoom pane |
| `C-space + x` | Close pane |
| `C-space + arrows` | Resize pane (`Shift` + arrows = bigger step) |
| `C-space + f` | Session switcher (= worktree switcher) |
| `C-space + ]` / `[` | Next / previous session |
| `C-space + g` | lazygit popup |
| `C-space + G` | ghui popup |
| `C-space + h` | plannotator code review popup (annotate + send to agent) |
| `C-space + Shift-h` | plannotator change picker (uncommitted / staged / branch / commits) |
| `C-space + a` | plannotator: review the agent's last reply |
| `C-space + t` | worktree switch popup |
| `C-space + w` | New worktree session (agent + name prompt) |
| `C-space + o` | Open worktree session (fzf picker) |
| `C-space + m` | Merge a worktree, then clean it up |
| `C-space + s` | Rerun setup in the current worktree |
| `C-space + W` | Remove worktree session (fzf picker) |
| `C-space + r` | Reload Rex config |
| `C-space + C-space` | Send a literal `C-space` to the terminal |

> Rex's own defaults (Cmd-based shortcuts) still apply; the config is additive.
> The popups open as floating panes in the focused pane's working directory. Their commands run through the login shell (`zsh -lic`), so tools inside them (and anything they spawn, like git hooks) see the full terminal PATH.

## Worktree sessions (workmux-style)

Full usage guide: [`dot_config/rex/WORKREX.md`](dot_config/rex/WORKREX.md),
also installed at `~/.config/rex/WORKREX.md`.

`dot_config/rex/worktrees.lua` gives Rex a workmux-like flow: **one git
worktree per session**, named `<project>/<name>` (e.g. `dotfiles/stripe-fix`).
A session opens with an `nvim` window and an agent window for pi / claude /
codex / opencode / amp. When the repository configures setup steps, a `setup`
window runs them first and the agent window opens only after they succeed.

Switch between worktrees with the session picker (`C-space + f`) or
`C-space + ]` / `[`. Agents are configured at the top of `worktrees.lua`; the
picker lists the ones installed, most recently used first.

The fastest way in: **`C-space + w`** (pick agent, type name),
**`C-space + o`** (pick an existing worktree), **`C-space + W`** (remove).

From the CLI:

```bash
# Create <repo>__worktrees/<name> on branch wm/<name> and open its session
rex do worktree_add name=my-feature
rex do worktree_add name=my-feature agent=claude

# Open an existing worktree (reuses the live session when present)
rex do worktree_open name=my-feature agent=pi

# Remove the worktree, close its session, delete the branch when merged
rex do worktree_remove name=my-feature
rex do worktree_remove name=my-feature force=true   # discard changes
```

Merge and recover:

```bash
# Merge into the recorded base, then remove the worktree and its session
rex do worktree_merge name=my-feature
rex do worktree_merge name=my-feature strategy=squash
rex do worktree_merge name=my-feature into=release allow_dirty=true keep=true

# Diagnose a stuck setup or a missing agent window
rex do workrex_fix name=my-feature
```

### Per-repo setup: `.workrex.lua`

Commit a `.workrex.lua` at the repository root. It is optional, and a missing
file keeps the old two-window behavior plus a default `.env*` copy.

```lua
return {
  base = "origin/main",
  files = {
    copy = { ".env*" },          -- gitignored files copied from the main checkout
    symlink = { "node_modules" }, -- relative links back into the main checkout
  },
  setup = { "pnpm install" },     -- runs in the setup window, streamed
  post_create = { "pnpm run codegen" },
  pre_merge = { "pnpm typecheck" },
  pre_remove = { "rm -rf ../cache/$WORKREX_WORKSPACE_NAME" },
  port_block = 10,                -- WORKREX_PORT .. WORKREX_PORT + 9
}
```

The loader runs with a stripped Lua environment, so a repository config cannot
read `io`, `os`, or `require`. Both `setup` and `post_create` run in the setup
window, which stays open with a retry prompt when a step fails. The agent window
opens only after every step succeeds. `C-space + s` reruns setup in a fresh
window. A `.workrex.local.lua` overrides the committed file on one machine and
is added to `.git/info/exclude` automatically.

Every worktree gets `WORKREX_WORKSPACE_PATH`, `WORKREX_ROOT_PATH`,
`WORKREX_WORKSPACE_NAME`, `WORKREX_BRANCH`, `WORKREX_BASE_BRANCH`, and
`WORKREX_PORT` (plus `WORKREX_PORTS`) in `.workrex/env`, exported into each
window. Source that file from a shell you open later.

Notes:

- Worktrees live beside the repo in `<project>__worktrees/`; branches are `wm/<name>`.
- Lifecycle state lives in git config: `branch.<branch>.workrex-base` and
  `workrex.worktree."<name>".*`.
- `worktree_merge` refuses a dirty source, a dirty target, a running setup, and
  merging from inside the worktree's own session.
- `worktree_remove` refuses uncommitted changes and a running setup unless
  `force=true`. It keeps an unmerged branch.
- Running an action from inside another worktree still targets the main checkout
  (it reads `git worktree list`).
- Removing the worktree you are currently in is refused: switch sessions first.
- `worktree_add` rolls back the worktree and branch if the session can't be created.
- The last used agent is remembered in `~/.local/state/rex/worktree-agent`.
- Picker failures are appended to `~/.local/state/rex/worktree.log`; the popup keeps the error on screen until you press Enter.
- Renaming a worktree session is safe: the worktree → session id mapping is kept in `~/.local/state/rex/worktree-sessions`, so open/remove still find it.
- Actions have ~30s to finish, so keep creation hooks short; long setup work
  belongs in a window.

## License

MIT
