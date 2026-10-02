# dotfiles

Personal configuration files for my machines.

## layout

Files are grouped by topic:

* `agterm/`
* `claude/`
* `codex/`
* `ghostty/`
* `git/`
* `gnupg/`
* `llms/`
* `ssh/`
* `tmux/`
* `zed/`
* `zsh/`

Files ending with `.symlink` are intended to be symlinked manually to their target locations.

The `_local/` directory contains machine-specific overrides. Only its `*.example` templates
are committed — see [overrides](#overrides).

## files

The following files are expected to be symlinked:

* `claude/settings.json.symlink` → `~/.claude/settings.json`
* `codex/config.toml.symlink` → `~/.codex/config.toml`
* `codex/hooks.json.symlink` → `~/.codex/hooks.json`
* `claude/hooks.symlink` → `~/.claude/hooks`
* `claude/mods.symlink` → `~/.claude/mods`
* `claude/skills.symlink` → `~/.claude/skills`
* `claude/skills.symlink/<skill>` → `~/.codex/skills/<skill>` (optional, one link per skill)
* `claude/statusline.sh.symlink` → `~/.claude/statusline.sh`
* `llms/AGENTS.md.symlink` → `~/.claude/CLAUDE.md`
* `llms/AGENTS.md.symlink` → `~/.codex/AGENTS.md`
* `ghostty/config.symlink` → `~/.config/ghostty/config`
* `agterm/<name>.symlink` → `~/.config/agterm/<name>` for `ghostty.conf`, `keymap.conf`,
  `hooks.conf` and `restore-denylist.conf`
* `git/gitconfig.symlink` → `~/.gitconfig`
* `git/ignore.symlink` → `~/.config/git/ignore`
* `gnupg/gpg-agent.conf.symlink` → `~/.gnupg/gpg-agent.conf`
* `gnupg/gpg.conf.symlink` → `~/.gnupg/gpg.conf`
* `ssh/config.symlink` → `~/.ssh/config`
* `tmux/tmux.conf.symlink` → `~/.tmux.conf`
* `zed/settings.json.symlink` → `~/.config/zed/settings.json`
* `zsh/zprofile.symlink` → `~/.zprofile`
* `zsh/zshrc.symlink` → `~/.zshrc`

## installation

Clone the repository:

```sh
git clone https://github.com/bjakushka/dotfiles.git ~/.dotfiles
```

Enable the repository hooks:

```sh
git -C ~/.dotfiles config core.hooksPath .githooks
```

Create symlinks manually:

```sh
mkdir -p ~/.claude
ln -s ~/.dotfiles/claude/settings.json.symlink ~/.claude/settings.json
ln -s ~/.dotfiles/claude/hooks.symlink ~/.claude/hooks
ln -s ~/.dotfiles/claude/mods.symlink ~/.claude/mods
ln -s ~/.dotfiles/claude/skills.symlink ~/.claude/skills
ln -s ~/.dotfiles/claude/statusline.sh.symlink ~/.claude/statusline.sh

mkdir -p ~/.codex/skills
ln -s ~/.dotfiles/codex/config.toml.symlink ~/.codex/config.toml
ln -s ~/.dotfiles/codex/hooks.json.symlink ~/.codex/hooks.json

# Link whichever skills you want available in Codex, one by one:
ln -s ~/.dotfiles/claude/skills.symlink/<skill> ~/.codex/skills/<skill>

ln -s ~/.dotfiles/llms/AGENTS.md.symlink ~/.claude/CLAUDE.md
ln -s ~/.dotfiles/llms/AGENTS.md.symlink ~/.codex/AGENTS.md

mkdir -p ~/.config/ghostty
ln -s ~/.dotfiles/ghostty/config.symlink ~/.config/ghostty/config

mkdir -p ~/.config/agterm
ln -s ~/.dotfiles/agterm/ghostty.conf.symlink ~/.config/agterm/ghostty.conf
ln -s ~/.dotfiles/agterm/keymap.conf.symlink ~/.config/agterm/keymap.conf
ln -s ~/.dotfiles/agterm/hooks.conf.symlink ~/.config/agterm/hooks.conf
ln -s ~/.dotfiles/agterm/restore-denylist.conf.symlink ~/.config/agterm/restore-denylist.conf

mkdir -p ~/.config/git
ln -s ~/.dotfiles/git/gitconfig.symlink ~/.gitconfig
ln -s ~/.dotfiles/git/ignore.symlink ~/.config/git/ignore

mkdir -p ~/.gnupg
ln -s ~/.dotfiles/gnupg/gpg-agent.conf.symlink ~/.gnupg/gpg-agent.conf
ln -s ~/.dotfiles/gnupg/gpg.conf.symlink ~/.gnupg/gpg.conf

mkdir -p -m 700 ~/.ssh
ln -s ~/.dotfiles/ssh/config.symlink ~/.ssh/config

ln -s ~/.dotfiles/tmux/tmux.conf.symlink ~/.tmux.conf

mkdir -p ~/.config/zed
ln -s ~/.dotfiles/zed/settings.json.symlink ~/.config/zed/settings.json

ln -s ~/.dotfiles/zsh/zprofile.symlink ~/.zprofile
ln -s ~/.dotfiles/zsh/zshrc.symlink ~/.zshrc
```

## overrides

Each file is created manually per machine. Start from a template whenever one exists
(`gitconfig` as example):

```sh
cp ~/.dotfiles/_local/gitconfig.example ~/.dotfiles/_local/gitconfig
```

### Loaded automatically

The main configs already reference these paths, so creating the file is enough:

* `_local/AGENTS.local.md` — imported by `llms/AGENTS.md.symlink`; Codex reads it through the `SessionStart` hook
* `_local/commit-blocklist` — patterns `.githooks/pre-commit` refuses to commit
* `_local/gitconfig` — `[include]` in `git/gitconfig.symlink`, placed last so overrides win
* `_local/ssh_config` — `Include` in `ssh/config.symlink`
* `_local/zprofile` — sourced from `zsh/zprofile.symlink`
* `_local/zshrc` — sourced from `zsh/zshrc.symlink`

### Linked manually

`_local/local.config.toml` holds machine-local Codex state — project trust and hook trust
hashes — which must stay out of the repository. It needs its own symlink:

```sh
cp ~/.dotfiles/_local/local.config.toml.example ~/.dotfiles/_local/local.config.toml
ln -s ~/.dotfiles/_local/local.config.toml ~/.codex/local.config.toml
```

Shared Codex configuration stays in `codex/config.toml.symlink`. The shared shell config
aliases `codex` to `codex --profile local`, so Codex loads both `~/.codex/config.toml` and
`~/.codex/local.config.toml`.

`_local/rclone.conf` holds the rclone remotes with their OAuth tokens, so it stays out of
the repository too. The template names the remotes without tokens; `rclone config
reconnect <remote>:` fills a token in after the copy:

```sh
cp ~/.dotfiles/_local/rclone.conf.example ~/.dotfiles/_local/rclone.conf
mkdir -p ~/.config/rclone
ln -s ~/.dotfiles/_local/rclone.conf ~/.config/rclone/rclone.conf
```

## scripts

Shell scripts run through aliases in `zsh/zshrc.symlink`, so they need no symlink:

* `ghostty/tab-color.sh` (`tab-color`) marks the current Ghostty tab with a color: a tinted
  background and a heart emoji in front of the tab title. Run it without arguments for the
  list of colors; `tab-color none` resets both. The tab title is read and set over AppleScript,
  so macOS may ask to let the terminal control Ghostty on the first run. In agterm it tints the
  session background and its sidebar row through `agtermctl` instead, leaving the title alone.

## thanks

I used [Zach Holman](https://github.com/holman)'s excellent
[dotfiles](http://github.com/holman/dotfiles) as inspiration.
