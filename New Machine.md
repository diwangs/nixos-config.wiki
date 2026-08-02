# New Devbox Protocol

Pre-req
- SSH access
- `nix`
- Info to adjust
  - Username (for hm)
  - UID (for agenix hm module)
  - Hostname (for flake.nix)

# Step
1. Generate `age` identity with temporary `nix shell`
  - By convention, generate in `~/.local/state/nix/secret/.age-identity`
2. Add its public key to `age-secrets` and adjust which secret it can decrypt
3. Adjust `os-config`
4. Clone to `~/.config/home-manager`
5. Switch

# New
TODO
