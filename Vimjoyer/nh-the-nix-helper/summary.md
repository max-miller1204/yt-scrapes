# Summary: NH The Nix Helper

- **Channel:** Vimjoyer
- **Published:** 2024-04-17
- **URL:** https://www.youtube.com/watch?v=DnA4xNTrrqY

---

## Overview

Introduction to NH (Nix Helper) — a CLI tool that wraps common NixOS commands with shorter syntax, colorful build output, and configuration diffing.

## Basic Usage

- Rebuild with `nh os switch` followed by flake path
- Set the `FLAKE` environment variable in `configuration.nix` to avoid typing the path every time
- Session variables require a session restart to take effect
- NH auto-detects hostname to find the correct `nixosConfigurations` entry — ensure `networking.hostName` matches your flake key

## Core Rebuild Commands

- `nh os switch` — rebuild and activate immediately
- `nh os boot` — rebuild but only activate after reboot
- `nh os test` — rebuild and activate once without adding a boot entry (for testing)

## Useful Flags

- `--dry` — print actions without performing them
- `--update` — update the flake lock before rebuilding
- `--ask` — prompt for confirmation after build completes (before service restarts)
- `-s` — select a specialization

## Specializations

- Define variants of your configuration that override specific options from the base config
- Example: base config with production NVIDIA drivers + beta and stable specialization variants
- Each specialization creates an additional boot entry
- Write specialization name to `/etc/specialisation` file so NH can detect the current running spec
- NH automatically selects the correct activation script based on current specialization

## Other NH Commands

- `nh home switch` — rebuild standalone Home Manager configuration (same flags as OS rebuild)
- `nh search` — search nixpkgs like search.nixos.org
- `nh clean` — garbage collect old generations; use `--dry` to preview which generations will be removed

## Integrated Tools (Usable Separately)

### nix-output-monitor

- Drop-in replacement for the `nix` binary
- Run `nix build`, `nix shell`, `nix develop` with colorful real-time build progress output

### nvd

- Diffs two NixOS configurations / Nix store paths
- Shows which packages were added, removed, or upgraded
- Diff any two system generations with bash expansion syntax (e.g., generations 70 vs 71)
