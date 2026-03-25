# Summary: Best Modular Nix Flake Framework | Break Your Flake Into Parts

- **Channel:** Vimjoyer
- **Published:** 2025-10-07
- **URL:** https://www.youtube.com/watch?v=kvprcW6QMIE

---

## Overview

Deep dive into flake-parts: what it does, why you'd use it, and how the module system works.

## The Problem
- Supporting multiple system architectures means duplicating outputs
- Flake-utils or custom logic doesn't scale
- Files with unique structures lead to hard-to-read glue code

## What Flake-Parts Does
- Provides options that represent standard flake attributes
- Establishes a way of working with system architectures
- Turns flake outputs into a module system (type-safe, mergeable)

## Key Concepts

### Boilerplate
```nix
outputs = inputs @ {flake-parts, ...}:
  flake-parts.lib.mkFlake { inherit inputs; } {
    systems = [ "x86_64-linux" "aarch64-linux" ];
    imports = [ ./module1.nix ./module2.nix ];
  };
```

### perSystem
- For system-specific outputs (packages, devShells)
- Outputs automatically generated for each system in `systems`
- `self'` parameter = self with system pre-selected

### flake
- For non-system-specific outputs (nixosConfigurations, nixosModules)
- `inputs` available via parameter set at top of module

### Options & Merging
- All standard flake outputs defined as options (type-safe)
- Automatic merging from different modules (like NixOS merges options)
- Can define custom options
- Import modules to extend flake-parts for home-manager, devenv, etc.

## Key Takeaways

- Flake-parts is to flakes what the NixOS module system is to NixOS
- `perSystem` handles the multi-architecture problem cleanly
- `self'` eliminates manual system architecture references
- Every file becomes a self-contained, readable module
