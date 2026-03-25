# Summary: Custom Shell Script in NixOS ??

- **Channel:** nixhero
- **Published:** 2024-07-13
- **Duration:** 3:38
- **Views:** 1,907
- **URL:** https://www.youtube.com/watch?v=SsGMGLKsbpM

---

## Overview

How to package custom shell scripts as Nix packages using `writeShellScriptBin` and `writeShellApplication`, handle dependencies, and distribute them via flakes.

## `writeShellScriptBin` — The Basics

- Takes two parameters: program name and shell script content
- Supports multiline strings
- The resulting package can be added to `environment.systemPackages`

## Handling Dependencies via String Interpolation

- Use Nix string interpolation to reference dependency executables: `${pkgs.cowsay}/bin/cowsay`
- Find executable names by running `nix build nixpkgs#package-name` and inspecting the `result/bin/` directory
- The `result` symlink points to the package's Nix store path

## `writeShellApplication` — The Recommended Approach

- Same `name` and `script` parameters as `writeShellScriptBin`
- Adds a `runtimeInputs` parameter for dependencies -- automatically adds them to `$PATH`
- No need for string interpolation; just write the script as if dependencies are installed
- Includes additional features (e.g., `set -euo pipefail` by default)
- Generally recommended over `writeShellScriptBin`

## Alternative: Manual PATH Manipulation

- You can manually prepend dependency bin dirs to `$PATH` in the script
- Less clean than `writeShellApplication` but works

## Keeping Scripts in Separate Files

- Use `builtins.readFile ./script.sh` to read an external file as a string
- Pass the result to either `writeShellScriptBin` or `writeShellApplication`

## Distributing Packages via Flakes

- Add the package to the `packages` output in your `flake.nix`
- Push to a git repository
- Users can add your flake as an input and access the package
- Or run directly without installing: `nix run github:user/repo#package-name`
- Test builds locally: `nix build .#package-name`

## The Nix Store Mystery (Teaser)

- Built executables have dependency paths rewritten to `/nix/store/...` paths
- String interpolation is resolved at build time to absolute store paths
- Why `nix build` is fast on second run (content-addressed caching) -- teased for a future video

## Key Takeaways

- `writeShellApplication` is the preferred way to package shell scripts in Nix
- Dependencies are handled cleanly via `runtimeInputs` (no manual PATH hacking)
- `builtins.readFile` lets you keep scripts in separate `.sh` files
- Flakes make it trivial to distribute custom packages via git repos
- `nix run github:...` lets users try your script without installing anything
