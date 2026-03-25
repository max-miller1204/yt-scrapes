# Summary: How to Use NixOS Flakes (2026 Edition) | Full Install Guide

- **Channel:** tony
- **Published:** 2025-07-26
- **Duration:** 19:58
- **Views:** 28,824
- **URL:** https://www.youtube.com/watch?v=v5RK3oNRiNY

---

## Overview

A beginner-friendly, end-to-end walkthrough of installing NixOS with the GUI installer, enabling flakes, creating a flake-based configuration, version controlling it with git, and reproducing the exact setup on a second machine.

## NixOS Installation (GUI Installer)

- Download the KDE Plasma ISO from nixos.org
- Walk through Calamares installer: timezone, keyboard, user, desktop environment
- Check "unfree software" if you need proprietary drivers
- Use default partition scheme (erase disk, swap, no hibernate)

## Initial Configuration

- Config files live in `/etc/nixos/`: `configuration.nix` and `hardware-configuration.nix`
- Add packages to `environment.systemPackages` (e.g., vim, ghostty)
- Use mynixos.com to look up package names
- Run `nixos-rebuild switch` to apply changes

## Enabling Flakes

- Add to configuration.nix: `nix.settings.experimental-features = [ "nix-command" "flakes" ]`
- Run `nixos-rebuild switch` to enable
- Initialize with `nix flake init` in `/etc/nixos/`

## Creating the Flake

- `flake.nix` structure: `inputs` (nixpkgs source) and `outputs` (system configuration)
- Use `nixpkgs.lib.nixosSystem` in outputs
- Set `modules = [ ./configuration.nix ]` to point to your existing config
- The hostname in the flake must match your system hostname (or specify it explicitly in the rebuild command)
- Run `nixos-rebuild switch` to generate `flake.lock`

## Understanding flake.lock

- Records the exact nixpkgs commit and all input versions
- Ensures every package version is locked/pinned
- `nix flake update` updates the lock file (equivalent to `pacman -Syu` or `apt update && apt upgrade`)
- Then `nixos-rebuild switch` to apply the updated packages

## Moving to a User Directory & Version Control

- Copy flake files to `~/nixos-flakes-btw/` (or any user directory)
- Change `hardware-configuration.nix` import path to absolute `/etc/nixos/hardware-configuration.nix`
- Don't version control hardware-configuration.nix (it's machine-specific)
- `git init`, commit, push to GitHub

## Reproducing on Another Machine

- On new machine: `git clone` the repo
- Run `sudo nixos-rebuild switch --impure --flake .`
- Ensure hostname matches or specify it
- The exact same packages and versions are installed from the flake.lock
- Full system reproduction in minutes

## Key Takeaways

- Flakes pin package versions via `flake.lock` -- full reproducibility
- You control when updates happen (`nix flake update`)
- `flake.nix` replaces channels as the way to manage your NixOS config
- Version control your flake in git for easy sharing and multi-machine deployment
- `hardware-configuration.nix` stays machine-local, everything else is portable
- Home Manager can be added as an additional module in the flake
