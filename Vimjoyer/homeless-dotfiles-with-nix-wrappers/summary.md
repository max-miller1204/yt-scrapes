# Summary: Homeless Dotfiles With Nix Wrappers

- **Channel:** Vimjoyer
- **Published:** 2025-11-17
- **URL:** https://www.youtube.com/watch?v=Zzvn9uYjQJY

---

## Overview

How to eliminate dotfiles by wrapping programs with their configuration using Nix, creating portable self-contained packages.

## The Concept

- **Wrapping** = creating a shell script that sets environment variables and runs a program with extra arguments
- Many nixpkgs packages already do this (Neovim, Firefox wrappers)
- Most programs accept `--config`, `-c`, or env vars to specify config location
- Bundle config + program = self-contained package, no home directory needed

## DIY Wrapping (Bare Bones)

1. Use `symlinkJoin` to copy package directory structure
2. Add `makeWrapper` to build inputs
3. In `postBuild`, use `wrapProgram` to add flags/env vars
4. Pass `--config` pointing to a Nix-generated config file
5. Result is a normal package — add to `systemPackages` or expose in flake

### Limitations
- Verbose/unappealing code for simple configs
- New package can't be overridden like the original

## Wrapper-Modules (by Lassilus)

- Add `wrapper-modules` flake input for cleaner approach
- `wrapPackage` function — quick declarative wrapping
- **Wrapper modules** — NixOS-style type-safe options for wrapping
  - Same syntax as Home Manager modules
  - Result is a self-contained portable package
- `wrapModule` function — create your own wrapper modules
  - Declare options (like NixOS module)
  - Map options to flags/env vars/config files
  - Special `file` type for generating config files via `wip` parameter

## Key Takeaway

- Wrapped packages are just packages — runnable anywhere with `nix run`
- No home directory pollution, no dotfile management
- Projects like nixvim and NVF use this approach under the hood
