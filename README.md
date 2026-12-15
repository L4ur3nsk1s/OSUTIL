# OSUTIL

Personal initialization scripts for setting up a development environment on
Linux-like systems — mainly **Termux** (Android) and **Ubuntu under WSL**.
They automate the repetitive parts of a fresh install: package installation,
Zsh + Oh My Zsh, Neovim, tmux, SSH, and shell configuration.

> ⚠️ These are personal setup scripts, shared as-is. Read a script before
> running it: several of them upgrade all packages, overwrite `~/.zshrc`
> (with a timestamped backup), change your default shell, and generate SSH
> keys. Run them on a fresh environment, not blindly on a machine you depend on.

## Scripts

| Script | Platform | What it does |
| --- | --- | --- |
| `sc.sh` | Termux | Full setup: updates packages, installs Python, Node.js, Rust, Neovim, Zsh, tmux, fzf, ripgrep and more; installs Oh My Zsh with autosuggestions + syntax highlighting; writes a configured `.zshrc` (agnoster theme, aliases); sets up SSH with connection multiplexing; installs vim-plug and a starter Neovim config; adds a fastfetch config. |
| `init.py` | Termux | Lighter Python alternative to `sc.sh`: installs essentials (git, zsh, neovim, curl, wget, fastfetch, btop) and dev tools (Node.js, Python, clang, make), installs Oh My Zsh, sets Zsh as the default shell, and writes a Neovim config with vim-plug, fzf and coc.nvim. |
| `wsl-test.sh` | Ubuntu / WSL | The WSL counterpart of `sc.sh`: apt-based package install (latest Neovim from the official tarball), Oh My Zsh + plugins, configured `.zshrc`, SSH setup, Rust components, NvChad starter config for Neovim, and fastfetch. Note: it launches Neovim at the end so plugins can install. |
| `termux-ui.sh` | Termux | Installs Ubuntu via proot-distro with an XFCE desktop, PulseAudio, and Termux:X11, creates a user (prompts for username/password), and launches the desktop. |
| `nvim.sh` | Termux | Installs Neovim + ripgrep and the NvChad starter config (backs up any existing `~/.config/nvim`). |
| `nvim11.sh` | Linux (x86_64) | Downloads the latest Neovim release tarball, installs it to `/usr/local/nvim`, and adds it to `PATH` in `~/.zshrc`. |
| `tmux-test.sh` | Linux (apt/yum) | Installs tmux and TPM (Tmux Plugin Manager), writes a `.tmux.conf` with `Ctrl+a` prefix, mouse support, a themed status bar, and plugins (resurrect, continuum, yank, cpu, and more). Inside tmux, press `Ctrl+a` then `I` to install plugins. |
| `termux-test/` | Termux | Experimental Termux scripts (`test.sh`, `termux-api.sh`). Expect rough edges. |

## Usage

Clone the repository:

```bash
git clone https://github.com/L4ur3nsk1s/OSUTIL.git
cd OSUTIL
```

Then run the script for your platform, for example:

```bash
# Termux — full setup
chmod +x sc.sh
./sc.sh

# Termux — lighter Python setup
python3 init.py

# Ubuntu / WSL
chmod +x wsl-test.sh
./wsl-test.sh
```

After a setup script finishes, restart your terminal session (or run `zsh`)
so the new shell and configuration take effect.

## What gets configured

- **Shell** — Zsh as the default shell, Oh My Zsh (agnoster theme),
  zsh-autosuggestions, zsh-syntax-highlighting, and a set of aliases
  (`ll`, `gs`, `gd`, `gc`, `gp`, `vi` → `nvim`, and others). Existing
  `.zshrc` files are backed up with a timestamp before being replaced.
- **Editor** — Neovim with vim-plug or the NvChad starter config.
- **Toolchains** — Python, Node.js, and Rust, plus everyday CLI tools
  (git, tmux, fzf, ripgrep, fd, bat, htop/btop, fastfetch).
- **SSH** — an RSA key pair if none exists, plus connection multiplexing
  (`ControlMaster`) in `~/.ssh/config`.

## Notes

- Scripts with `test` in the name are works in progress; they work for my
  setup but may need tweaks for yours.
- There is no license file yet — if you want to reuse these scripts, ask first.
