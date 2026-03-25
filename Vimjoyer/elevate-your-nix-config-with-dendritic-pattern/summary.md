# Summary: Elevate Your Nix Config With Dendritic Pattern

- **Channel:** Vimjoyer
- **Published:** 2026-01-27
- **URL:** https://www.youtube.com/watch?v=-TRbzkw6Hjs

---

## Overview

Explains the dendritic pattern concept — wrapping every Nix file as a flake-parts module for consistent structure, no glue code, and easy cross-referencing.

## The Problem
- Traditional flakes grow into files with unique structures and custom glue logic
- Juggling relative imports, passing self/inputs around, monolithic flake.nix

## The Dendritic Pattern
- Originated from a NixOS Discourse thread by MightyIAM
- Core idea: wrap each file with a flake-parts module
- All files follow consistent, predictable structure
- Package files export packages under a name to flake outputs
- Module files export NixOS modules to flake outputs
- Each file is top-level and self-sufficient

## Key Benefits
- **No manual imports** — import-tree auto-imports everything recursively
- **Reference by name** — files reference each other by output name via `self`, no relative paths
- **Multiple outputs per module** — clump related stuff together (system + config module + package)
- **External access** — all packages/modules accessible externally (nix run, share modules)
- **Movable files** — directory structure is arbitrary, move files with no consequences

## Implementation
1. Start with basic flake-parts flake
2. Add import-tree input to auto-import modules/ directory
3. Create flake-parts modules (consistent boilerplate)
4. Export nixosModules, packages, etc. by name
5. Reference via `self.nixosModules.<name>`, `self.packages.<system>.<name>`

## Pitfalls
- Don't nest flake-parts modules incorrectly (merging will fail)
- Import correct flake-parts modules for external projects (home-manager, etc.)
- Learn flake-parts options properly
