# Design: zsh Home Manager Migration Foundation

## Context

The current shell configuration is captured in `references/current-config/home/`. The implementation should move stable source inputs into `dotfiles/` and use standalone Home Manager to generate or manage user-level files.

## Repository Placement

Implementation belongs in the nested `dotfiles/` repository, not in the parent repo.

Expected implementation shape:

```text
dotfiles/
├── flake.nix
├── flake.lock
├── home/
│   ├── home.nix
│   ├── zsh.nix
│   └── packages.nix
└── files/
    └── zsh/
        ├── p10k.zsh
        └── zsh_plugins.txt
```

## Home Manager Scope

Use standalone Home Manager so the configuration works on non-NixOS Linux hosts.

The first pass should manage:

- zsh enablement and shell init content
- shell aliases and history settings
- `.zshenv` and `.zprofile` equivalents where Home Manager supports them cleanly
- `.p10k.zsh` as a managed file
- Antidote plugin list as a managed file
- packages needed by the shell experience

## Portability Notes

The current config contains Debian/Ubuntu-specific command names and paths:

- `batcat` vs `bat`
- `fdfind` vs `fd`
- `/usr/share/doc/fzf/examples/*.zsh`

When tools are installed through Nix, prefer Nix package names and Home Manager integrations. Compatibility aliases may be kept temporarily if they preserve behavior during migration.

## Antidote Strategy

Keep Antidote in the first migration pass. The plugin list should be source-controlled. Generated plugin bundle files should not be committed unless there is a deliberate reason.

The implementation must decide whether Home Manager will:

1. install/manage Antidote directly, or
2. expect an Antidote checkout and only manage the plugin list/bootstrap.

The first option is preferred if it remains simple and portable.

## Testing Strategy

Before running `home-manager switch` on the real host, validate with:

- `nix flake check`
- build of the Home Manager activation package
- disposable container or VM activation test

See `docs/Testing_Strategy.md` for the broader test ladder.
