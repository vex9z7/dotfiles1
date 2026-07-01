# Nix / Home Manager Best Practices for This Project

## Standalone Home Manager first

This project should use Home Manager in standalone mode first. It should not be coupled to NixOS modules initially, because the target machines include Debian/Ubuntu and possibly other Linux systems.

## Use flakes for reproducibility

The real `dotfiles/` repo should contain:

- `flake.nix`
- `flake.lock`

`flake.lock` should be committed so that `nixpkgs` and `home-manager` inputs are pinned and reproducible.

## Keep migration incremental

Do not rewrite every config into Nix immediately.

Recommended order:

1. Manage packages.
2. Manage simple programs such as git, fzf, bat, fd, ripgrep.
3. Import existing zsh behavior gradually.
4. Keep `.p10k.zsh` unchanged at first.
5. Keep Antidote and manage its plugin list as source input.
6. Migrate custom shell initialization only after behavior is understood.

## Prefer source files over generated files

Version-control:

- Nix modules
- hand-written configuration
- plugin lists
- scripts that are part of the user environment

Do not version-control generated caches, build outputs, or machine-local state.

## Portability rule

Avoid assumptions specific to NixOS unless a module is explicitly marked as NixOS-only. The first implementation target is standalone Home Manager on generic Linux.
