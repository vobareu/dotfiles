# dotfiles

## Setup dotfiles

On Linux

```bash
sh -c "$(curl -fsLS get.chezmoi.io/lb)"

~/.local/bin/chezmoi init --apply vobareu
```

On Windows

```powershell
winget install twpayne.chezmoi

chezmoi init --apply vobareu
```

## Set ZSH as default shell

```bash
chsh -s $(which zsh)
```

## Updating dotfiles

```bash
chezmoi update
```

