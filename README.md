# macOS Nix Configuration

This repository contains the Nix configuration for my macOS system. It leverages `nix-darwin` for system-wide settings and `home-manager` for user-specific configurations, providing a reproducible and declarative development environment.

## ⚠️ Compatibility

This configuration is specifically designed for:

- **OS**: macOS
- **Architecture**: Apple Silicon (M1/M2/M3/etc. - `aarch64-darwin`)

## Installation & Setup

### 1. Install Determinate Systems Nix

This configuration requires the Nix installer from Determinate Systems. Follow the instructions at [Determinate Systems](https://determinate.systems/nix/install) to install Nix on your Mac.

### 2. Apply Configuration

Once Nix is installed, you can apply this configuration by running the following command:

```bash
nix run nix-darwin --extra-experimental-features nix-command --extra-experimental-features flakes -- switch --flake ~/.config/nix
```

## What's Included

### System Configuration (`nix-darwin`)

- **User Setup**: Configures the primary user `simondeeley`.
- **Security**: Enables TouchID for `sudo` authentication.
- **Shell**: Configures `zsh` as the default shell with auto-suggestions and completion.
- **Binary Cache**: Uses a custom Cachix cache (`simondeeley.cachix.org`) for faster builds.

### User Configuration (`home-manager`)

- **Core Utilities**: Installs a set of essential CLI tools:
  - `bat` (cat clone with syntax highlighting)
  - `eza` (modern ls replacement)
  - `fd` (simple, fast find)
  - `fzf` (command-line fuzzy finder)
  - `gh` (GitHub CLI - sourced from nixpkgs-unstable)
  - `htop` (interactive process viewer)
  - `ripgrep` (fast text search)
  - `tree` (recursive directory listing)
- **Zsh**: Custom shell aliases for Git, `eza`, and `bat`.
- **Git**:
  - GPG signing enabled by default.
  - Custom aliases for common git operations and a pretty log format.
- **Development**:
  - `direnv` integration for per-project environments.
  - `gpg-agent` configuration with long-term key caching.
- **Appearance**: Custom `Xresources` configuration.

## Maintenance

To apply changes after modifying the configuration, run the `switch` alias or the full `darwin-rebuild switch --flake ~/.config/nix` command.
