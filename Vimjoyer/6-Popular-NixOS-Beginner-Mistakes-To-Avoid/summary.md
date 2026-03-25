# Summary: 6 Popular NixOS Beginner Mistakes To Avoid

- **Channel:** Vimjoyer
- **Published:** 2025-01-21
- **Duration:** 8:32
- **Views:** 68,831
- **URL:** https://www.youtube.com/watch?v=jQzPRYgJw04

---

## Overview

Vimjoyer covers six common mistakes NixOS beginners make, ordered from basic to less obvious, with practical advice on how to avoid each one.

## The 6 Mistakes

### 1. Not Backing Up Your Configuration
- Always keep your NixOS config under version control (git)
- Push it to GitHub so you can share it when asking for help
- Protects against accidental corruption or deletion

### 2. Not Understanding Rebuilds vs Updates vs Rollbacks
- `nixos-rebuild` does **not** update packages -- it rebuilds using the current nixpkgs version
- To actually update, use the `--upgrade` flag, which downloads fresh nixpkgs first
- New package versions only exist in the new generation

### 3. Not Garbage Collecting the Nix Store
- Old generations and package versions accumulate over time and can fill your disk
- Regularly run garbage collection to clean up old generations
- Can be automated with NixOS options (`nix.gc`)

### 4. Neglecting Declarative Features
- Avoid making imperative changes (GPU settings, passwords, DE preferences) that NixOS won't track
- Rollbacks won't revert imperative changes
- **Avoid `nix-env` and `nix profile`** -- they imperatively install packages outside your config, polluting your system
- Use **Nix shells** (`nix shell`) instead for temporary package access

### Bonus: Keeping Everything in One File
- Don't cram everything into a single massive flake.nix
- Use the module system -- split into multiple files for readability and maintainability

### 5. Trying to Learn Everything at Once / Overthinking
- The Nix ecosystem is massive -- don't try to absorb it all immediately
- Learn incrementally as you encounter real problems
- **Do adopt flakes early** -- they improve reproducibility, rollbacks, and use the modern Nix CLI
- But don't let learning new tools block your productivity

### 6. Assuming Non-FHS Compliance is a Dealbreaker
- NixOS is not FHS-compliant, but this is rarely a real problem
- nixpkgs has 120,000+ packages, more than any other Linux repo
- `buildFHSEnv` creates lightweight FHS sandboxes for programs that need it (Steam, Android Studio, etc.)
- Docker and Distrobox also work fine as alternatives

## Key Takeaways

- Use git and GitHub for your config from day one
- Understand the rebuild/update/rollback distinction
- Garbage collect regularly
- Stay declarative -- avoid `nix-env`, use `nix shell` for temporary packages
- Split your config into modules
- Learn at your own pace, but adopt flakes early
- Non-FHS compliance is a solvable non-issue
