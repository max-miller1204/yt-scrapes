# Summary: NixOS Secrets Management | SOPS-NIX

- **Channel:** Vimjoyer
- **Published:** 2023-11-06
- **URL:** https://www.youtube.com/watch?v=G5f6GC7SnhU

---

## Overview

How to declaratively manage secrets in NixOS using sops-nix with age encryption.

## Setup Steps

### 1. Generate Age Key
- Generate new: `age-keygen -o ~/.config/sops/age/keys.txt`
- Or convert SSH key: `ssh-to-age -private-key -i ~/.ssh/id_ed25519 > ~/.config/sops/age/keys.txt`
- SSH key must have no passphrase for conversion
- Get public key: `age-keygen -y ~/.config/sops/age/keys.txt`

### 2. Create .sops.yaml
- Place near your nix configuration
- Define creation rules: secret file paths (relative) + public keys for encryption
- Supports yaml, json, env, and binary formats

### 3. Create Secrets File
- `cd` to directory, run `sops <filename>`
- Opens editor, fill with key-value secrets
- On save: all fields encrypted
- Safe to commit to public git repos

### 4. Integrate with NixOS
- Add sops-nix flake input
- Import the module
- Configure:
  - `sops.defaultSopsFile` — path to secrets file
  - `sops.age.sshKeyPaths` — path to private key file (key only, no comments)
- If key missing/wrong: build succeeds without secrets

### 5. Access Secrets
- Secrets decrypted to `/run/secrets/<path>`
- Nested keys: `my_service/my_subdir/my_secret` → `/run/secrets/my_service/my_subdir/my_secret`
- Default owner: root (use `sops.secrets.<name>.owner` to change)

## Important Rules
- **Never interpolate secrets at build time** — security risk
- Read secrets from files at runtime (e.g., `cat /run/secrets/...` in service scripts)
- Config can be shared safely — missing key just means no secrets, not a broken build
