# Summary: Getting Started with Local LLM on NixOS (CUDA, Ollama, Open WebUI)

- **Channel:** nixhero
- **Published:** 2025-02-19
- **Duration:** 5:24
- **Views:** 3,815
- **URL:** https://www.youtube.com/watch?v=5T52jNXzqIU

---

## Overview

A step-by-step guide to running local LLMs on NixOS using Ollama with NVIDIA CUDA acceleration and the Open WebUI graphical interface, including how to speed up CUDA builds with the cuda-maintainers binary cache.

## Installing Ollama

- Set `services.ollama.enable = true` in your NixOS configuration
- Run `nixos-rebuild switch` to activate
- Use `ollama run <model-name>` to start chatting
- Without a GPU, this is all you need

## Enabling NVIDIA CUDA Acceleration

- Set `hardware.graphics.enable = true`
- Set `services.xserver.videoDrivers = [ "nvidia" ]`
- May need to set `hardware.nvidia.open = true` for newer GPUs
- Use `allowUnfreePredicate` to selectively allow unfree packages (recommended over blanket `allowUnfree`)
- Verify with `nvidia-smi` after rebuild
- Set `services.ollama.acceleration = "cuda"` to enable GPU acceleration for Ollama

## Speeding Up CUDA Builds with Binary Cache

- CUDA libraries are unfree and not in the default NixOS binary cache, so they build locally (very slow)
- The **cuda-maintainers** team provides a separate binary cache at `app.cachix.org/cache/cuda-maintainers`
- Add the cache URL to `nixConfig.extra-substituters` in your `flake.nix`
- Add the public key to `nixConfig.extra-trusted-public-keys`
- On first rebuild, accept the trust prompts (can be permanent)
- Trust settings are stored in `trusted-settings.json` and can be revoked later

## Installing Open WebUI

- Set `services.open-webui.enable = true` for a web GUI on port 8080
- Find additional options on `search.nixos.org` or `man configuration.nix`

## Using Unstable Packages Selectively

- The stable version of open-webui may lack features (e.g., DeepSeek-R1's `<think>` tag support)
- Add `nixos-unstable` as a flake input
- Override just the open-webui package: `services.open-webui.package = unstable-pkgs.open-webui`
- This pattern keeps the rest of your system on stable while pulling specific packages from unstable

## Key Takeaways

- Ollama on NixOS is a one-liner (`services.ollama.enable`)
- Use `allowUnfreePredicate` instead of `allowUnfree` for fine-grained control
- The cuda-maintainers binary cache saves hours of local CUDA compilation
- You can mix stable and unstable packages per-service using flake inputs
- Open WebUI provides a clean ChatGPT-like interface for local LLMs
