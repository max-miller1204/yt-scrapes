# Summary: Why I'm Ditching Nix Home Manager - And What I'm Using Instead

- **Channel:** DevOps Toolbox
- **Published:** 2024-12-13
- **Duration:** 8:07
- **Views:** 110,401
- **URL:** https://www.youtube.com/watch?v=U6reJVR3FfA

---

## Overview

A macOS/Darwin user who adopted Nix Home Manager for dotfile management explains why he's going back to GNU Stow after a year of friction, covering the specific pain points that made Home Manager more trouble than it was worth for his workflow.

## Background: The Dotfile Management Journey

- Started with local directory synced to GitHub
- Progressed through symlinks → GNU Stow → Nix Home Manager
- Uses nix-darwin for macOS system configuration (packages, dock, finder, login prompt, Homebrew casks)
- Home Manager was added as an additional layer specifically for dotfile management

## Pain Points with Home Manager

### 1. Constant Resyncing
- Every dotfile change requires running `home-manager switch`
- For a power user who configures terminal tools constantly, this meant dozens of syncs per day
- The sync/wait cycle disrupted rapid iteration on config changes

### 2. File Ownership Issues
- Home Manager takes ownership of dotconfig files (read-only, symlinked to Nix store)
- Neither the user nor other programs can modify the files without sudo
- This is by design for reproducibility, but painful in practice

### 3. Conflicts with Plugin Managers (Lazy.nvim)
- Lazy.nvim couldn't update its `lazy-lock.json` because Home Manager owned the file
- Every plugin install/update would error out
- No clean upstream fix -- only hacky workarounds available

### 4. The Breaking Point
- Wanted to make a small Neovim config change (disabling Snacks dashboard)
- Had to sync Home Manager and wait, change another option, wait again
- Realized the overhead wasn't worth it

## The Alternative: GNU Stow

- One command: `stow .` from the dotfiles directory
- `.stowrc` config file sets target (`~/.config`) and ignore patterns
- Creates symlinks that are **user-owned** -- you and other programs can freely modify them
- Only needs re-running when symlink structure changes (adding new tools)
- Stow doesn't care if you edit the symlinked files directly

## On Rollbacks

- Never used Home Manager's rollback capability in an entire year
- Just commits and pushes changes to GitHub like a normal workflow
- Git history serves as the rollback mechanism

## Important Context

- The author uses nix-darwin on macOS, **not** NixOS -- so Home Manager was only managing dotfiles, not system packages
- His workflow involves extremely frequent config changes (content creator for terminal tools)
- He acknowledges this may be a personal use case -- average users may not hit these friction points as hard
- Still uses Nix (nix-darwin) for system-level configuration -- only dropped Home Manager for dotfiles

## Key Takeaways

- Home Manager's file ownership model creates friction for users who frequently edit configs
- Plugin managers (Lazy.nvim, etc.) that need to write to config dirs conflict with Home Manager's read-only symlinks
- GNU Stow is a simpler alternative for dotfile management that gives you ownership of your files
- Git + Stow provides sufficient reproducibility for most dotfile workflows
- Consider whether Home Manager's overhead is justified for your specific use case -- it excels at declarative system setup but can be overkill for dotfile management alone
