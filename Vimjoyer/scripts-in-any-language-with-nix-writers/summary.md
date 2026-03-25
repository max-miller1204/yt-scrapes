# Summary: Scripts In Any Language With Nix Writers

- **Channel:** Vimjoyer
- **Published:** 2024-06-24
- **URL:** https://www.youtube.com/watch?v=qRE6kf30u4g

---

## Overview

How to use Nix writers and builders to write inline scripts in any programming language (Bash, Python, Rust, Lua, Fish, etc.) with automatic dependency management, syntax checking, and embedded LSP support.

## writeShellScriptBin (Recap)

- Takes a name string and a script string, returns a derivation
- Can be used in system packages, key bindings, etc.
- Use Nix string interpolation to embed package paths directly — keeps dependencies isolated from user environment
- Tree-sitter compatible editors (Neovim, Helix) auto-highlight the bash content

## Tree-sitter Language Injection

- Nix tree-sitter grammar embeds languages into certain builders by default
- Force-embed any language by adding a comment with the language name before a Nix string
- Useful for highlighting JSON, YAML, or other languages inline
- Requires both Nix and target language tree-sitter grammars installed

## Nix Writers

- Like `writeShellScriptBin` but for many languages:
  - `writeBashBin` — Bash
  - `writeFishBin` — Fish
  - `writePython3Bin` — Python
  - `writeRustBin` — Rust
- Each writer accepts an additional attribute set between the name and script content for language-specific options (libraries, PATH executables, etc.)
- Each writer has unique options — check the [nixpkgs source file](https://github.com/NixOS/nixpkgs/blob/master/pkgs/build-support/writers/scripts.nix) for all writers and their options

## writeShellApplication (Advanced Bash Builder)

- More powerful than `writeShellScriptBin` / `writeBashBin`
- Takes code as an option in an attribute set (not a positional parameter)
- **Checks scripts for syntax errors** at build time — build fails with error location if syntax is invalid
- Can also take runtime dependencies

## Embedded LSP with otter.nvim (Neovim)

- The `otter.nvim` plugin detects tree-sitter injections and launches embedded LSP servers
- Provides real error checking and completion for any language embedded inside Nix strings
- Configure with a single line specifying which languages to support
- Exposes Lua functions for interacting with embedded LSPs — recommended to keybind them
