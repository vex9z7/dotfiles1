# Tasks

## 1. Flake foundation

- [x] 1.1 Create `dotfiles/flake.nix` for standalone Home Manager.
- [x] 1.2 Pin `nixpkgs` and `home-manager` in `dotfiles/flake.lock`.
- [x] 1.3 Define at least one initial `homeConfigurations` target.
- [x] 1.4 Define and document the initial `home.stateVersion`.

## 2. Module structure

- [x] 2.1 Create `dotfiles/home/home.nix` as the root Home Manager module.
- [x] 2.2 Create `dotfiles/home/packages.nix` for user packages.
- [x] 2.3 Create `dotfiles/home/zsh.nix` for zsh behavior.

## 3. Source files

- [x] 3.1 Copy `.p10k.zsh` from parent references into `dotfiles/files/zsh/p10k.zsh`.
- [x] 3.2 Copy `.zsh_plugins.txt` from parent references into `dotfiles/files/zsh/zsh_plugins.txt`.
- [x] 3.3 Ensure generated plugin bundles and caches are ignored.

## 4. zsh behavior

- [x] 4.1 Preserve history options and history size.
- [x] 4.2 Preserve aliases and keybindings.
- [x] 4.3 Preserve vi mode cursor behavior.
- [x] 4.4 Preserve fzf and fzf-tab behavior with portable Nix/Home Manager paths.
- [x] 4.5 Preserve Powerlevel10k instant prompt and `.p10k.zsh` sourcing.
- [x] 4.6 Preserve `EDITOR`, `VISUAL`, `PAGER`, and `LESS` environment variables.
- [x] 4.7 Preserve login-shell `TERM` behavior without breaking tmux.
- [x] 4.8 Guard optional Cargo and fnm initialization so fresh machines do not fail when those tools are absent.
- [x] 4.9 Remove the current `nvim --listen 0.0.0.0:16667` alias from the migrated configuration.
- [x] 4.10 Avoid hardcoded `/home/vex9z7` paths in migrated shell snippets.

## 5. Antidote

- [x] 5.1 Choose and document the Antidote management approach.
- [x] 5.2 Ensure plugin list source is managed declaratively.
- [x] 5.3 Ensure plugin bundle generation is reproducible or clearly triggered.
- [x] 5.4 Ensure a fresh machine does not silently depend on a pre-existing `~/.antidote` checkout unless that prerequisite is documented.

## 6. Validation

- [x] 6.1 Run `nix flake check` inside `dotfiles/`.
- [x] 6.2 Build the Home Manager activation package.
- [ ] 6.3 Test activation in a disposable Linux environment before using the real host.
- [x] 6.4 Document any host prerequisites in `dotfiles/README.md`.
