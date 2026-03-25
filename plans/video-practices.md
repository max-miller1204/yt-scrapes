# Implement Video Practices in myNixOS Config

## Context

You recently watched ~10 NixOS YouTube videos (Vimjoyer, nixhero, tony, DevOps Toolbox) covering tools and patterns not yet in your config. This plan maps actionable practices to specific implementation spots in `/home/max/myNixOS`.

---

## 1. nix-index + comma — HIGH priority

**Videos:** Vimjoyer "Locate Nix Packages Like A Pro"

**What:** Add `nix-index-database` flake input + comma so you can run `,lspci` to ephemerally use any command, and `nix-locate` to find which package provides a file.

**Files:**
- `flake.nix` — add input: `nix-index-database.url = "github:nix-community/nix-index-database"; nix-index-database.inputs.nixpkgs.follows = "nixpkgs";`
- New `modules/features/nix-index.nix` — feature module with `programs.nix-index.enable`, `programs.nix-index-database.comma.enable`, `programs.command-not-found.enable = false`
- `modules/hosts/my-machine/configuration.nix` — import + enable

---

## 2. NH (Nix Helper) — HIGH priority

**Videos:** Vimjoyer "NH The Nix Helper"

**What:** Replace `sudo nixos-rebuild switch --flake .` with `nh os switch`. Gets automatic `nvd` diffs showing added/removed packages.

**Files:**
- New `modules/features/nh.nix` — `programs.nh.enable = true; programs.nh.flake = "/home/max/myNixOS";`
- `modules/hosts/my-machine/configuration.nix` — import + enable

---

## 3. writeShellApplication for MCP launchers — MEDIUM priority

**Videos:** Vimjoyer "Scripts In Any Language With Nix Writers", nixhero "Custom Shell Script in NixOS"

**What:** Refactor inline bash strings for `run-context7.sh` and `run-youtube.sh` in `home.nix` into `writeShellApplication` derivations. Gets build-time shellcheck + explicit `runtimeInputs`.

**Files:**
- `modules/features/home.nix` — define launcher scripts as `writeShellApplication` packages in a `let` block, reference their store paths in `home.file` and `claudeMcpServers`

---

## 4. allowUnfreePredicate — MEDIUM priority

**Videos:** nixhero "Getting Started with Local LLM on NixOS"

**What:** Replace blanket `allowUnfree = true` with an explicit predicate listing allowed unfree packages (`vscode`, `claude-code`, `codex`, etc.).

**Files:**
- `modules/hosts/my-machine/configuration.nix` — replace `nixpkgs.config.allowUnfree = true` with `allowUnfreePredicate`

---

## 5. Ollama / Local LLM — MEDIUM priority

**Videos:** nixhero "Getting Started with Local LLM on NixOS"

**What:** Enable Ollama service + Open WebUI. Machine is Intel KVM (no NVIDIA), so CPU-only for now.

**Files:**
- New `modules/features/ollama.nix` — `services.ollama.enable`, optionally `services.open-webui.enable`
- `modules/hosts/my-machine/configuration.nix` — import + enable

---

## 6. devShells for config editing — LOW priority

**Videos:** Vimjoyer "Best Way To Manage Project Dependencies | Nix Shells"

**What:** Add a `devShells.default` to the flake with `nil` (Nix LSP), `nixfmt-rfc-style`, and `sops`.

**Files:**
- New `modules/dev-shells.nix` — `perSystem` block defining `devShells.default = pkgs.mkShell { ... }`

---

## 7. nix-inspect (optional) — LOW priority

**Videos:** Vimjoyer "Stop Guessing: Debug Nix Code Fast"

**What:** Add `nix-inspect` to system packages for TUI expression browsing. Could skip this entirely since comma (Area 1) lets you run `,nix-inspect` without installing.

---

## No action needed

- **Flakes 2026 Edition** — already using flakes
- **Ditching Home Manager / Stow** — current HM usage is lightweight (Claude Code config, MCP scripts), no read-only file conflicts

---

## Implementation order

1. nix-index + comma
2. NH
3. writeShellApplication refactor
4. allowUnfreePredicate
5. devShells
6. Ollama
7. nix-inspect (optional, comma covers it)

## Verification

After each feature: `sudo nixos-rebuild switch --flake /home/max/myNixOS` (or `nh os switch` once NH is in place). Test:
- `,cowsay hello` works (nix-index)
- `nh os switch --dry` works (NH)
- `nixos-rebuild switch` still succeeds after allowUnfreePredicate change
- `nix develop` in myNixOS dir gives nil/nixfmt/sops (devShells)
