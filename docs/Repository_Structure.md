# Repository Structure

This project intentionally separates planning/discussion from the real portable dotfiles implementation.

## Parent repository

The parent repository is used for migration work:

- migration plans
- design notes
- testing strategy
- decisions and tradeoffs
- experiments before they become stable dotfiles code

The parent repository is not intended to be the final Home Manager configuration consumed on a new machine.

## `dotfiles/` local repository

`dotfiles/` is a clean nested Git repository that will contain the real Home Manager configuration.

For now it is local-only and has no remote. Later, when the implementation stabilizes, it can become a proper Git submodule by adding a remote repository and recording it in the parent repository.

Target responsibilities:

- `flake.nix` and `flake.lock`
- Home Manager modules
- source dotfiles such as Powerlevel10k config and Antidote plugin list
- minimal install/usage docs

Target command:

```bash
home-manager switch --flake .
```

## Boundary rule

- Put discussion, design, and migration history in the parent repo.
- Put only reproducible user-environment configuration in `dotfiles/`.
