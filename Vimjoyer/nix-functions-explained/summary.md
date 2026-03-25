# Summary: Nix Functions Explained

- **Channel:** Vimjoyer
- **Published:** 2025-07-14
- **URL:** https://www.youtube.com/watch?v=HiTgbsFlPzs

---

## Overview

Comprehensive guide to Nix functions — syntax, currying, destructuring, built-ins, and nixpkgs library functions.

## Function Basics

- Every Nix function is a **lambda** (anonymous function)
- Syntax: `parameter: body` — exactly one parameter, one colon, one expression
- Wrap in parentheses when applying inline: `(x: x + 2) 5`
- Test in `nix repl` to experiment safely

## Currying (Multi-Parameter Functions)

- Every Nix function has exactly **one parameter**
- `x: y: x * y` is a function returning a function
- Can fully apply (`multiply 3 4`) or partially apply (`multiplyByTwo = multiply 2`)
- Partial application enables piping and function composition

## Attribute Set Parameters (Destructuring)

- Pass an attribute set: `{x, y}: x * y`
- Destructuring lists expected attributes explicitly — self-documenting
- `...` (ellipsis) accepts extra attributes without error
- `?` sets default values: `{x ? 1, y ? 2}: x * y`

### The @ Syntax
- `args @ {x, y, ...}:` — access both the full set (`args`) and destructured attributes
- Common in flake outputs: destructure for quick access, pass full set via `specialArgs`

## Why This Matters for NixOS

- `configuration.nix` is just a function
- NixOS passes `{config, pkgs, lib, ...}` during rebuild
- Adding names to the parameter set = requesting those attributes

## Where Functions Live

### Built-in Functions
- Implemented in C++, part of the language
- Access via `builtins.*` (e.g., `builtins.toString`, `builtins.map`)
- Common ones available directly in scope

### Nixpkgs Library Functions
- `stdenv.mkDerivation` — build packages
- `mkShell` — create dev shells
- `lib.mkOption` — declare NixOS options
- `lib.mkIf`, `lib.mkEnableOption`, `lib.mkDefault`, etc.

### Discovering Functions
- **Noogle** (noogle.dev) — search engine for Nix functions
- Search by name, description, or input/output types
- Like search.nixos.org but for functions
