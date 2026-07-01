# zsh-home-manager Specification Delta

## ADDED Requirements

### Requirement: Standalone Home Manager zsh configuration

The dotfiles implementation SHALL provide a standalone Home Manager configuration for zsh that does not require NixOS.

#### Scenario: Evaluate on a non-NixOS Linux host

- **Given** a Linux host with Nix and Home Manager available
- **When** the user evaluates the flake from `dotfiles/`
- **Then** the zsh Home Manager configuration is available without importing NixOS modules

### Requirement: Preserve current zsh behavior

The dotfiles implementation SHALL preserve the behavior captured in the current zsh reference files unless a difference is explicitly documented.

#### Scenario: Existing zsh options are migrated

- **Given** the reference `.zshrc`
- **When** the Home Manager zsh module is implemented
- **Then** shell options, history behavior, completion settings, vi mode, aliases, keybindings, fzf settings, and fzf-tab settings are represented in the managed configuration

### Requirement: Preserve Powerlevel10k configuration

The dotfiles implementation SHALL manage the existing Powerlevel10k configuration as a source file without regenerating or rewriting it.

#### Scenario: Prompt config is installed

- **Given** `files/zsh/p10k.zsh` exists in `dotfiles/`
- **When** Home Manager activates the configuration
- **Then** the user has a `.p10k.zsh` equivalent sourced by zsh

### Requirement: Preserve Antidote plugin source list

The dotfiles implementation SHALL manage the Antidote plugin list as source input and avoid committing generated plugin cache or bundle files.

#### Scenario: Plugin list is source-controlled

- **Given** `files/zsh/zsh_plugins.txt` exists in `dotfiles/`
- **When** the zsh configuration is activated
- **Then** the configured plugins correspond to the source-controlled plugin list

### Requirement: Portable command behavior

The dotfiles implementation SHALL account for distro-specific command differences currently present in the reference configuration.

#### Scenario: Tools are installed through Nix

- **Given** fd, bat, fzf, and ripgrep are installed through Nix packages
- **When** zsh starts
- **Then** shell aliases and fzf commands use portable command names or documented compatibility aliases

### Requirement: Safe validation before activation

The dotfiles implementation SHALL support validation before applying changes to the real user environment.

#### Scenario: Build activation package

- **Given** the flake-based Home Manager configuration exists
- **When** the activation package is built
- **Then** Nix can evaluate and build the user environment without switching the real shell configuration
