# Summary: Custom NIX Home-Manager Modules For Personalized Setup

- **Channel:** Vimjoyer
- **Published:** 2023-10-15
- **URL:** https://www.youtube.com/watch?v=EUiXzX7nthY

---

## Overview

Shows how to create custom Home Manager modules with typed options for per-system configuration differences.

## Key Concepts

### Basic Module Structure
- A function returning a set with Home Manager options declared
- Import from home.nix or any other module

### Adding Custom Options
- Separate module into `options` field (define options) and `config` field (declare values)
- Use `lib.mkOption` for option definitions with type, default, and description
- Types come from Home Manager's `lib` (passed via parameter set)
- Reference option values in config with `config.optionName`

### Simple Example: Wallpaper
- Define a wallpaper option with `types.path` type and a default value
- Use the option value in a shell script that sets wallpaper with swaybg
- Changing wallpaper = editing one line in the entry module

### Advanced Example: Monitor Submodules
- `types.listOf (types.submodule { ... })` for structured lists
- Submodule has its own `options` field with width, height, refreshRate, x, y, enabled
- Use `builtins.map` to generate hyprland monitor config strings from option values
- `builtins.toString` for int-to-string conversion in string interpolation
- Conditional logic: check `enabled` to output "disabled" or resolution string

## Key Takeaways

- Custom HM modules use the same option/config pattern as NixOS modules
- `types.submodule` enables structured, typed configuration objects
- `builtins.map` is the standard way to transform lists of config into formatted output
- Modules can be shared between users/systems for reusable configuration
