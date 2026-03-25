# Summary: Best Way To Manage Project Dependencies | Nix Shells

- **Channel:** Vimjoyer
- **Published:** 2024-09-04
- **URL:** https://www.youtube.com/watch?v=0YBWhSNTgV8

---

## Overview

Comprehensive guide to Nix shells — temporary package access, declarative dev shells with `mkShell`, interactive build shells, and flake integration with `nix develop`.

## Quick Temporary Shells

- `nix-shell -p <package>` (non-flake) or `nix shell nixpkgs#<package>` (flakes)
- Downloads package to Nix store, drops you into your regular shell with the package added
- On exit, package is no longer accessible but remains in `/nix/store` until garbage collected
- Re-entering a shell with the same package reuses the cached version — no re-download

## How Nix Store Handles Shell Packages

- Packages stay in `/nix/store` after shell exit but are not exposed to the user environment
- Shell packages become **orphaned** on exit — deleted on next `nix-collect-garbage`
- Shells are **not isolated containers** — they only affect packages and environment variables; filesystem changes persist

## Declarative Shells with shell.nix

- Create a `shell.nix` file as a blueprint (like a Dockerfile for dev environments)
- Recommended structure: a function taking `{ pkgs ? import <nixpkgs> {} }` that returns `pkgs.mkShell { ... }`
- **Key mkShell options:**
  - `packages` — list of packages to include (Node.js, Python, linters, LSPs, etc.)
  - `inputsFrom` — inherit dependencies from other packages (e.g., get Rust toolchain from `bat`)
  - `shellHook` — bash code to run automatically on shell entry
  - Any unrecognized attribute becomes an **environment variable**
- Enter with `nix-shell` in the shell.nix directory

## IDE Integration

- Opening graphical editors (VS Code, JetBrains) from within a Nix shell exposes the shell's packages to them

## Flake Integration

- Assign dev shell in `flake.nix`: `devShells.<system>.default = import ./shell.nix { inherit pkgs; }`
- Or define `mkShell` inline in the flake — same options apply
- Enter with `nix develop`
- Flake lock file ensures **100% consistent** package versions across machines

## Interactive Build Shells

- `nix-shell` can also enter package build environments for step-by-step debugging
- Evaluates a derivation with `callPackage`, gives you an isolated shell with all build dependencies
- Run individual build phases as commands: `unpackPhase`, `configurePhase`, `buildPhase`, `checkPhase`
- Stop between phases to inspect or modify — extremely useful for package development
- With flakes: assign package to `packages.<system>.default`, then use `nix develop`

## mkShell is Just mkDerivation

- Shells are derivations — `mkShell` is a wrapper around `mkDerivation`
- You can define build phases and other mkDerivation options in your shells
- `nix develop` auto-detects: activates dev shell if available, otherwise activates the package's build shell

## Flake URL Syntax

- All flake commands support URL syntax — enter shells hosted anywhere on the internet
