# Nix Migration Plan for Dotfiles

## Background

Current environment:

-   Shell: zsh
-   Prompt: Powerlevel10k
-   Plugin manager: Antidote
-   Existing handwritten `.zshrc`
-   Multiple Linux machines (Debian/Ubuntu today, possibly Nix later)

The current configuration works well, but it is difficult to migrate to
new machines. The goal is to make the environment reproducible while
avoiding a risky "big bang" migration.

------------------------------------------------------------------------

# Goals

## Primary Goals

1.  Store all user configuration in a Git repository.
2.  Use Home Manager to manage the user environment.
3.  Reproduce the same shell experience on any machine with a single
    command.
4.  Keep migration incremental instead of rewriting everything.

------------------------------------------------------------------------

# Non-goals

For the initial migration:

-   Do NOT migrate to full NixOS.
-   Do NOT rewrite Powerlevel10k configuration.
-   Do NOT replace every tool with a Nix-native alternative.
-   Do NOT optimize aggressively.

The priority is reproducibility.

------------------------------------------------------------------------

# Current Configuration

## Configuration files

Current shell configuration includes:

-   \~/.zshrc
-   \~/.p10k.zsh
-   \~/.zsh_plugins.txt (or equivalent plugin list)
-   Antidote plugin bundle
-   Aliases
-   setopt options
-   fzf integration
-   fnm initialization
-   environment variables

------------------------------------------------------------------------

# Target Repository Layout

``` text
dotfiles/
├── flake.nix
├── home/
│   ├── home.nix
│   ├── zsh.nix
│   ├── git.nix
│   ├── packages.nix
│   └── ...
├── files/
│   └── zsh/
│       ├── p10k.zsh
│       └── zsh_plugins.txt
└── README.md
```

------------------------------------------------------------------------

# Technical Route

## Phase 1

Create a Git repository containing all dotfiles.

No behavior changes.

------------------------------------------------------------------------

## Phase 2

Introduce Home Manager.

Use Home Manager to manage:

-   packages
-   zsh
-   git
-   fzf
-   bat
-   fd
-   ripgrep

------------------------------------------------------------------------

## Phase 3

Move shell options into Home Manager.

Examples:

-   setopt
-   aliases
-   history
-   completion
-   keybindings

Goal:

Generate `.zshrc` from Nix.

------------------------------------------------------------------------

## Phase 4

Keep Powerlevel10k unchanged.

Reuse existing:

-   `.p10k.zsh`

Do not regenerate it.

------------------------------------------------------------------------

## Phase 5

Keep Antidote.

Manage only:

-   plugin list

Allow Home Manager to invoke Antidote bundle generation when
appropriate.

------------------------------------------------------------------------

## Phase 6

Gradually migrate remaining custom initialization.

Examples:

-   fnm
-   environment variables
-   local scripts

------------------------------------------------------------------------

# Migration Principles

## Preserve Inputs

Version-control:

-   source configuration
-   plugin list
-   Nix modules

Do NOT version generated cache files.

------------------------------------------------------------------------

## Declarative First

Nix should describe:

-   what software exists
-   what configuration exists

Avoid imperative installation steps whenever possible.

------------------------------------------------------------------------

# Deliverables

The coding agent should produce:

1.  A working flake-based Home Manager project.
2.  Modular Home Manager configuration.
3.  Generated `.zshrc`.
4.  Existing shell behavior preserved.
5.  Documentation explaining repository structure.
6.  Installation instructions for a fresh Linux machine.

------------------------------------------------------------------------

# Success Criteria

A fresh machine should require only:

``` bash
git clone <repository>
cd dotfiles
home-manager switch --flake .
```

After execution, the machine should have:

-   identical zsh behavior
-   identical prompt
-   identical aliases
-   identical plugins
-   identical shell options
-   identical package set

No manual editing should be required.

------------------------------------------------------------------------

# Important Constraint

Prefer incremental migration.

The resulting shell should behave as closely as possible to the current
environment throughout the migration process.
