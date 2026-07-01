# Testing Strategy

The dotfiles should remain portable and should not require NixOS. Testing should start with low-risk checks and only later move to real machines.

## Level 1: evaluation and build checks

Run these inside `dotfiles/` once a flake exists:

```bash
nix flake check
nix build .#homeConfigurations.<user>@<host>.activationPackage
```

Purpose:

- validate Nix syntax and module composition
- catch missing packages or invalid Home Manager options
- avoid applying changes to the real user environment too early

## Level 2: disposable Linux environment

Use a container or VM with Debian/Ubuntu, install Nix, then test standalone Home Manager:

```bash
home-manager switch --flake .
```

Purpose:

- test activation behavior
- detect file conflicts
- verify zsh, fzf, git, ripgrep, fd, bat, and related packages
- keep the host machine safe while learning Nix

## Level 3: fresh-machine rehearsal

Use a clean VM to simulate the final bootstrap flow:

```bash
git clone <dotfiles-repo>
cd dotfiles
home-manager switch --flake .
```

Purpose:

- prove that no manual edits are required
- verify portability across machines
- document missing prerequisites clearly
