# Summary: Nix is Simpler Than You Think | Derivations & Packages

- **Channel:** Vimjoyer
- **Published:** 2026-03-02
- **URL:** https://www.youtube.com/watch?v=GBTTVrmqkfE

---

## Overview

Explains the fundamental building block of Nix: derivations and how packages are built, cached, and customized.

## Key Concepts

### Derivations
- A derivation is a compiled build recipe — no conditional logic, just inputs and outputs
- Pure function: same inputs always produce the same output
- Nix code orchestrates trees of derivations that depend on each other

### The Nix Store
- Located at `/nix/store`, every package lives in its own isolated directory
- Directory named by derivation hash + name + version
- Hash matching enables package reuse — no rebuilds if hash matches
- Allows unlimited NixOS generations without wasting space on duplicates

### Binary Cache
- Before building, Nix checks the official cache for a matching derivation hash
- If found, downloads pre-built package instead of compiling locally
- Overriding a package changes its hash, forcing a local build

### Writing Derivations
- **Built-in `derivation` function**: takes name, builder, args, system — very primitive
- **`stdenv.mkDerivation`**: extends it with src, buildInputs, nativeBuildInputs, build phases
- Most builder functions (`buildRustPackage`, `buildNpmPackage`) extend mkDerivation
- `nix edit` command opens any package's source code

### Customizing Packages
- **`.overrideAttrs`**: modifies the builder set (src, buildInputs, phases, etc.)
- **`.override`**: changes function arguments (dependencies, feature flags)
- **`callPackage`**: provides nixpkgs dependencies and enables both override functions
- Can mix and match both for full control

## Key Takeaways

- Everything in Nix (NixOS systems, shells, packages) ultimately produces derivations
- The hash-based store is what makes reproducibility and caching work
- `stdenv.mkDerivation` is the workhorse for most packaging
- Override functions give you full control without maintaining forks
