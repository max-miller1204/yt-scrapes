# Summary: Ultimate NixOS Desktop: Niri, Noctalia Shell, and the Dendritic Pattern | Full Setup

- **Channel:** Vimjoyer
- **Published:** 2026-03-22
- **URL:** https://www.youtube.com/watch?v=aNgujRXDTdE

---

## Overview

A complete walkthrough setting up NixOS from a fresh install using the dendritic pattern with flake-parts, import-tree, and wrapper-modules. Configures niri compositor and noctalia-shell bar.

## Setup Steps

### 1. Initialize Dendritic Flake
- Start from fresh NixOS graphical install (GNOME + generated config files)
- Create flake with 4 inputs: nixpkgs, flake-parts, import-tree, wrapper-modules
- Flake-parts + import-tree = dendritic pattern (consistent file structure, no manual imports)

### 2. Create Host Configuration
- `modules/hosts/my-machine/default.nix` — flake-parts module defining `nixosSystem`
- `modules/hosts/my-machine/configuration.nix` — flake-parts module exporting a nixosModule (copy generated config into it, enable flakes)
- `modules/hosts/my-machine/hardware.nix` — flake-parts module exporting hardware nixosModule
- Connect via `self.nixosModules.<name>` references

### 3. Configure Niri (Compositor)
- `modules/features/niri.nix` — uses `perSystem` for package output
- `niri.wrap` function from wrapper-modules input for typed settings
- Settings translated to niri KDL format dynamically
- `lib.getExe` for program dependencies (no need to add to systemPackages)
- Test with `nix run .#myNiri` before adding to NixOS config
- Define a nixosModule in same file to enable niri and set niri.package

### 4. Configure Noctalia Shell (Bar)
- `modules/features/noctalia.nix` — perSystem package via `noctalia-shell.wrap`
- Configure via GUI settings panel, then export to JSON with `noctalia-shell` IPC command
- Use `readFile` + `fromJSON` to load settings into nix module
- Add to niri's `spawn-at-startup` setting, reference via `self'` (system-aware self)

### 5. Extending
- Add more machines by repeating host steps
- Add more features in features/ directory
- Check wrapper-modules wiki for available modules
- Add `xwayland-satellite` for X11 program compatibility

## Key Concepts

- **self** — references flake outputs (modules, configurations)
- **self'** — like self but with system architecture pre-filled (from perSystem)
- **Every flake-parts module file** follows same boilerplate structure
- **Wrapped packages are just packages** — runnable individually with `nix run` from any machine
