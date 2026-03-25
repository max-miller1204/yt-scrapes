# Summary: Locate Nix Packages Like A Pro | nix-index

- **Channel:** Vimjoyer
- **Published:** 2026-03-11
- **URL:** https://www.youtube.com/watch?v=JvKCvDRPk5Y

---

## Overview

How to use nix-index and comma to search for files across all 120,000+ Nix packages and run executables from any package on the fly.

## The Problem

- With 120,000+ packages in nixpkgs, finding which package provides a specific file (command, library, etc.) is difficult
- Examples: `lspci` comes from `pciutils`, `libssl.so` comes from `openssl` — not always obvious

## nix-index

- Nix community project that indexes every package from nixpkgs binary caches
- Allows searching for any file across all packages at once
- Can self-host the index (takes ~10 minutes, needs periodic re-runs) but easier to use the **nix-index-database** repo

## Setting Up nix-index-database

- Comes as a NixOS/Home Manager module
- Add the flake input, pass to outputs, add the module to your configuration
- No need to enable options or install nix-index manually — it's added automatically
- Provides the `nix-locate` command

## nix-locate Usage

- Search by **file name**, **path**, **absolute path within a package**, or **file type**
- Supports **regular expressions**

## Bonus: comma

- Another Nix community project — a wrapper around nix-locate
- Run any executable from any nixpkgs package by prepending it with `,` (comma)
- If the executable exists in multiple packages, presents an FZF-like picker
- Enable with a single option in your Nix configuration
