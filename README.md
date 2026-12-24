# Custom Doom Emacs configuration

## Requirements
- GNU Emacs (tested with Emacs 31.1 and Doom 2.2.4 on Omarchy)
- Git, `ripgrep`, and `fd` available in `$PATH`
- Python 3 with pip for CMake LSP, or uv on Linux as described below
- Optional but recommended: GitHub CLI (`gh`) for the Copilot GPT backend
- `clang` or a package that provides `clangd`

macOS (Homebrew):
```bash
brew install emacs ripgrep fd git gh
```

Windows 11 (winget):
```powershell
winget install GNU.Emacs ripgrep.ripgrep sharkdp.fd Git.Git GitHub.cli
```

## Linux / Omarchy setup

Run these commands in a normal interactive Bash terminal. The paths below use Doom's XDG layout. Keep existing checkouts when updating an installation.

```bash
sudo pacman -S --needed emacs git ripgrep fd clang mise uv curl libarchive fontconfig \
  direnv shfmt shellcheck tidy ttf-jetbrains-mono noto-fonts ttf-nerd-fonts-symbols-mono
mkdir -p ~/.local/bin ~/org ~/.config
git clone --depth 1 https://github.com/doomemacs/doomemacs ~/.config/emacs
git clone https://github.com/hhsaez/.doom.d.git ~/.config/doom
ln -s ~/.config/emacs/bin/doom ~/.local/bin/doom
```

Omarchy already puts `~/.local/bin` on PATH. The link makes Doom available outside interactive Bash. Add this line once at the end of `~/.bashrc` and open a new terminal so Bash uses the same CLI directory as Doom's environment snapshot.

```bash
export PATH="$HOME/.config/emacs/bin:$PATH"
```

### Language tools

These commands set the user-wide mise defaults. The npm tools belong to the selected Node version. Reinstall them after switching Node versions if needed.

```bash
mise use -g node@lts swiftformat@latest
mise exec node@lts -- npm install -g typescript typescript-language-server stylelint js-beautify marked
mise reshim
uv tool install --python 3.13 grip
uv tool install --python 3.13 --with pygls==1.3.1 cmake-language-server==0.1.11
cmake-language-server --version
```

Grip and Marked provide Markdown previews. uv installs isolated Python environments and exposes the commands in `~/.local/bin`. The pinned CMake server uses the pygls 1.x API. Python 3.13 avoids compatibility issues with newer asyncio versions.

### Symbola fallback font

The upstream archive linked by the AUR package returned HTTP 404 during setup. Extract only the font from Debian's package and verify the archive against the checksum recorded for this installation.

```bash
(
  set -eo pipefail
  cd "$(mktemp -d)"
  curl -fsSLO https://deb.debian.org/debian/pool/main/t/ttf-ancient-fonts/fonts-symbola_2.60-5_all.deb
  echo 'deecec10efa70f382f7bae63872dca6ef8c86d9e24617a5d00b0642f00fb294d  fonts-symbola_2.60-5_all.deb' | sha256sum -c -
  bsdtar -xOf *.deb 'data.tar.*' | bsdtar -xf - '*Symbola*.ttf'
  install -Dm644 usr/share/fonts/truetype/ancient-scripts/Symbola_hint.ttf ~/.local/share/fonts/Symbola_hint.ttf
  fc-cache ~/.local/share/fonts
  fc-match Symbola
)
```

### Install and verify

From a fresh terminal in your home directory, run `doom install` on first setup only. Then run the following after setup or configuration changes.

```bash
doom sync
doom doctor
```

If only PATH changed, run `doom sync -r` from the same shell you normally use for `doom doctor`. Save work and restart Emacs. For the Omarchy user service, run `systemctl --user restart emacs` and reopen your client. This closes existing Emacs frames. See the post-install notes below for tree-sitter grammars.

## Install Doom Emacs on macOS or Windows
1. Clone Doom:
   - macOS: `git clone https://github.com/doomemacs/doomemacs ~/.emacs.d`
   - Windows 11: `git clone https://github.com/doomemacs/doomemacs $env:USERPROFILE\.emacs.d`
2. Clone this config repo to the matching Doom directory (`~/.doom.d` on macOS, `%USERPROFILE%\.doom.d` on Windows).
3. Run Doom’s installer (`~/.emacs.d/bin/doom install` on macOS, `~\.emacs.d\bin\doom install` in PowerShell).
4. Whenever you change `init.el`, `packages.el`, or `config.org`, run `doom sync`.
5. Restart Emacs after `doom sync` so the updated config loads.

## Post-install steps
- Install the fonts used by the theme:
  - JetBrains Mono (main code font)
    - macOS: `brew install --cask font-jetbrains-mono`
    - Windows 11: download from <https://www.jetbrains.com/lp/mono/> and double-click to install.
  - Noto Sans Symbols (Org heading bullets)
    - macOS: `brew tap homebrew/cask-fonts && brew install --cask font-noto-sans-symbols-2`
    - Windows 11: download from <https://fonts.google.com/noto/specimen/Noto+Sans+Symbols> and install via Settings ▸ Personalization ▸ Fonts.
- Restart Emacs (or run `M-x doom/reload-font`) after installing fonts so Doom picks them up.
- On macOS and Windows, run `M-x nerd-icons-install-fonts` for Doom icons. On Windows, install the downloaded font manually. Install Symbola for fallback glyphs.
- Doom may prompt to install missing tree-sitter grammars the first time you open a tree-sitter-enabled language buffer after `doom sync`. Accept the prompt when you want that language to use tree-sitter-backed modes.

## Optional integrations
- **GitHub Copilot chat via gptel**: install GitHub CLI (`gh`), authenticate with `gh auth login --scopes "copilot"`, and ensure `gh` is on your `PATH`. Set `GITHUB_TOKEN` or rely on the CLI auth cache before launching Emacs.
- **Org directory**: the config expects `~/org/`. Create it or adjust the path in `config.org`.
- **Codex CLI**: install the `codex` binary and run `M-x hhsaez/codex-run` from any Projectile project to open an interactive Codex session in a proper terminal buffer (falls back to Emacs `term`, so it works even without vterm).
- **Terminal Emacs on macOS**: configure your terminal to send Option/Alt as Meta (Terminal.app: Settings ▸ Profiles ▸ Keyboard ▸ “Use Option as Meta key”; iTerm2: Profiles ▸ Keys ▸ Left/Right Option Key = Esc+). Super is not available in `-nw` sessions, and this config uses Option/Alt as Meta in GUI sessions too.
- **Hyprland (Omarchy)**: if you use Omarchy’s macOS-like keybindings, make sure `Ctrl+F` is excluded from remapping so Emacs still sees `C-f`. After editing Hyprland bindings, run `hyprctl reload` or restart your session.

## Troubleshooting

### clangd is crashing with segmentation fault
Symptom: The crash occurs during preamble build and AST serialization involving concept/template-heavy code.
Likely fix: upgrade `clangd` to a newer release, ideally `17+`

## C++ formatting

Native Emacs C++ indentation in `config.org` is tuned to approximate the project's `.clang-format`, mainly for indentation-sensitive constructs such as access modifiers, namespace contents, argument lists, inheritance lists, and constructor initializer lists.

Exact `.clang-format` parity is not expected from native indentation alone. Spacing rules, brace placement, line wrapping, include sorting, and comment formatting still require `clang-format` or `clangd` formatting support.
