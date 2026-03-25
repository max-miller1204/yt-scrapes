# Summary: Customize Nix Packages | Overrides & Overlays

- **Channel:** Vimjoyer
- **Published:** 2024-07-26
- **URL:** https://www.youtube.com/watch?v=jHb7Pe7x1ZY

---

## Overview

Explains the two override functions and overlays for customizing packages and extending nixpkgs.

## Key Concepts

### Package Structure in Nixpkgs
- Function with dependencies at top + builder function (usually mkDerivation)
- `callPackage` passes nixpkgs dependencies and enables override functions

### `.override` — Change Function Arguments
- Overrides the dependencies/flags in the parameter set at the top of a package
- Use case: swap dependencies, toggle feature flags (e.g., wayland/X11 support)
- Can pass a function to access original arguments

### `.overrideAttrs` — Change Builder Set
- Overrides attributes passed to the builder function (mkDerivation)
- Use case: replace source code, add build dependencies, modify build steps
- Can pass a function to access and extend original attributes (e.g., concatenate buildInputs)
- Real example: rofi-wayland overrides rofi's src and buildInputs

### Overlays — Modify Entire Nixpkgs
- Two-parameter function `(final: prev: { ... })` returning a set
- `final` = nixpkgs after all overlays applied, `prev` = nixpkgs before this overlay
- Can add new packages or override existing ones
- Apply in flakes via `import nixpkgs { overlays = [ ... ]; }`
- Apply in NixOS via `nixpkgs.overlays` option
- `overrideScope` for nested attributes (lib, nodePackages, vimPlugins)

## Key Takeaways

- `.override` changes ingredients (dependencies), `.overrideAttrs` changes the recipe (build logic)
- Overridden packages won't benefit from binary cache (must compile locally)
- Overlays modify the entire nixpkgs instance — changes visible in all modules via `pkgs`
- Use `prev` to reference unmodified packages, `final` for the result after overlay
