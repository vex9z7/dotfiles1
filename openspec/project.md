# Project: Portable Nix Dotfiles Migration

## Purpose

This project manages the migration of existing user dotfiles into a portable Nix/Home Manager setup.

The parent repository is used for planning, specifications, design notes, and migration references. The nested `dotfiles/` repository is the clean implementation repository that will eventually contain the real flake-based Home Manager configuration.

## Constraints

- Use standalone Home Manager first; do not require NixOS.
- Preserve the existing shell experience before optimizing or refactoring.
- Keep migration incremental and reversible.
- Keep Powerlevel10k configuration unchanged during the first migration pass.
- Keep Antidote initially; manage the plugin list as source input.
- Prefer portable Linux behavior across Debian, Ubuntu, and other Nix-capable systems.

## Repository Boundary

- Parent repo:
  - `docs/` design and migration notes
  - `references/` current machine configuration snapshots
  - `openspec/` proposals and specs
- `dotfiles/` nested repo:
  - future `flake.nix` and `flake.lock`
  - Home Manager modules
  - source dotfiles used by Home Manager
  - minimal end-user README

## Current References

Current zsh-related reference files are stored under:

- `references/current-config/home/.zshrc`
- `references/current-config/home/.zshenv`
- `references/current-config/home/.zprofile`
- `references/current-config/home/.p10k.zsh`
- `references/current-config/home/.zsh_plugins.txt`

## Validation Expectations

Before applying changes to a real user environment, prefer:

1. Nix evaluation/build checks.
2. Disposable Linux container or VM testing.
3. Fresh-machine rehearsal.

See also:

- `docs/Nix_Dotfiles_Migration_Plan.md`
- `docs/Repository_Structure.md`
- `docs/Testing_Strategy.md`
- `docs/Nix_Best_Practices.md`
