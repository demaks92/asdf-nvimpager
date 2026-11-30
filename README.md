# asdf-nvimpager

An [asdf](https://asdf-vm.com/) plugin for [lucc/nvimpager](https://github.com/lucc/nvimpager).

## Requirements

- Bash, Git and Make to install; Neovim on `PATH` to run the pager (Neovim 0.9+ for nvimpager 0.14.0).
- An asdf install path without whitespace or shell metacharacters, as required by the upstream makefile.

## Usage

```sh
asdf plugin add nvimpager https://github.com/demaks92/asdf-nvimpager.git
asdf list all nvimpager
asdf install nvimpager latest
asdf set nvimpager latest
nvimpager -v
export PAGER=nvimpager
```

`asdf set` (asdf 0.16+) selects the version for the current directory. The plugin installs numbered releases starting at 0.12.0 using upstream's `install-no-man` target. This installs the launcher, Lua runtime and Zsh completion without requiring `scdoc`. It does not install Neovim or change your shell configuration.
