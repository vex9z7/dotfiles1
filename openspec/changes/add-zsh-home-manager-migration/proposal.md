# Change: Add zsh Home Manager Migration Foundation

## Why

The current zsh setup works well but is manually maintained on each machine. Reproducing the same shell behavior on a new Linux machine requires copying multiple files, installing tools manually, and remembering distro-specific details.

This change establishes the first Home Manager-based migration target for zsh while keeping behavior as close as possible to the current configuration.

## What Changes

- Introduce a minimal flake-based standalone Home Manager project inside `dotfiles/`.
- Add modular Home Manager configuration for zsh-related behavior.
- Preserve existing zsh behavior from the reference files in the parent repo.
- Keep `.p10k.zsh` unchanged and managed as a source file.
- Keep Antidote and manage the plugin list as a source file.
- Add enough package/configuration support for zsh, Powerlevel10k, fzf, fd, bat, and related shell integrations to work in a portable Linux environment.
- Add validation instructions for evaluating/building the Home Manager configuration before switching a real machine.

## Out of Scope

- Migrating to NixOS.
- Replacing Antidote with a Nix-native plugin manager.
- Rewriting the Powerlevel10k configuration.
- Fully migrating every non-zsh dotfile.
- Aggressive cleanup or behavior changes beyond what is required for portability.
- Preserving the current `nvim --listen 0.0.0.0:16667` alias; this alias should be removed during migration.

## Impact

The `dotfiles/` repository becomes the implementation target for portable zsh configuration. The parent repo remains the planning and reference workspace.
