# Summary: Stop Guessing: Debug Nix Code Fast | Nix REPL

- **Channel:** Vimjoyer
- **Published:** 2025-12-31
- **URL:** https://www.youtube.com/watch?v=swiWnAwionc

---

## Overview

Guide to the Nix REPL — an interactive command line for experimenting with Nix, debugging configurations, and inspecting packages/functions.

## Getting Started

- Launch with `nix repl`
- Built into Nix binary, no extra install needed
- ~20 special commands prefixed with `:`

## Essential Commands

| Command | Purpose |
|---------|---------|
| `:p <expr>` | Recursively evaluate and print (deep print) |
| `x = <expr>` | Bind a mutable variable |
| `:n` | Show all variables in scope (including builtins) |
| `:a <set>` | Add all attributes from a set to scope |
| `:l <file>` | Load a .nix file's attributes into scope |
| `:lf <flake>` | Load a flake's inputs, outputs, metadata into scope |
| `:doc <attr>` | Show documentation for a function/attribute |
| `:e <attr>` | Open the definition in your editor |
| `:b <drv>` | Build a derivation |
| `:s <drv>` | Enter a shell for a derivation |
| `:r` | Reload/refresh loaded files |

## Key Workflows

### Loading Nixpkgs
- Impure: `:l <nixpkgs>`
- Flake: `:lf nixpkgs`
- Gives access to all packages, lib functions, stdenv

### Inspecting Your Config
- `:lf .` to load your local flake
- Browse packages, shells, NixOS configurations
- Cherry-pick options to evaluate without full rebuild
- Works with semi-broken/in-progress configs (lazy evaluation)

### Debugging Functions
- `:doc lib.mkIf` — see description, signature, examples
- `:e lib.strings.toCamelCase` — jump to source code

## Bonus Tools

- **`nixos-rebuild repl`** — load your full NixOS config in REPL with one command, use `:r` to refresh after changes
- **nix-inspect** — TUI tool (ranger-like) for browsing Nix expressions as nested attribute sets
