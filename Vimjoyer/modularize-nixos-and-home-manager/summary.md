# Summary: Modularize NixOS and Home Manager

- **Channel:** Vimjoyer
- **Published:** 2024-03-18
- **URL:** https://www.youtube.com/watch?v=vYc6IzKvAJQ

---

## Overview

Patterns for structuring NixOS and Home Manager configurations to be scalable and modular across multiple machines.

## Key Patterns

### 1. Basic Module Structure
- Split config into files in a modules directory
- Import via relative paths in `configuration.nix`
- Works for single-machine setups

### 2. Multi-Machine Shared Modules
- Place shared modules in a parent directory (e.g., `nixos-modules/`)
- Use `../` relative paths to reach shared modules
- Group modules by purpose (e.g., `desktop-apps.nix`)

### 3. Toggleable Modules (The Key Pattern)
- Separate module into `options` and `config` attributes
- Add `lib` and `config` to parameter set
- Use `lib.mkEnableOption` to create a boolean toggle
- Use `lib.mkIf` to conditionally apply the config
- Result: `myModule.enable = true;` in configuration.nix

### 4. Priority System
- `lib.mkDefault` — sets a low-priority default (priority 1000)
- `lib.mkOverride <priority> <value>` — explicit priority control
- `lib.mkForce` — high priority override (priority 50)
- Lower number = higher priority
- Caution: mkForce on system options can break rollback

## Recommended Structure

```
flake.nix
hosts/
  machine-a/configuration.nix
  machine-b/configuration.nix
nixos-modules/
  default.nix          # imports all other modules
  desktop-apps.nix     # grouped, toggleable
  development.nix
  ...
```

- `default.nix` in nixos-modules imports everything
- Pass default module to all hosts
- Each host's `configuration.nix` enables what it needs

## Home Manager Integration
- Same patterns apply (options/config, mkEnableOption, mkIf)
- **Standalone**: pass HM default module directly
- **As NixOS module**: expose in flake outputs, pass via specialArgs + imports
