Given a system with a (non-NixOS) Linux distribution, we could provision `home-manager` into it.

# Getting Nix: Managed vs Rootful
- In a managed environment, get Nix through `nix-user-chroot` and single-user installation (no `nix-daemon`). This assumes unprivileged user namespace is available.
- In a rootful environmnet, get Nix through the multi-user installation

# Provisioning a Rootful Linux Server

Pre-req
- SSH access
- `nix`
- Info to adjust
    - Username (for hm)
    - UID (for agenix hm module)
    - Hostname (for flake.nix)

## Step
1. Generate `age` identity with temporary `nix shell`
    - By convention, generate in `~/.local/state/nix/secret/.age-identity`
2. Add its public key to `age-secrets` and adjust which secret it can decrypt
3. Adjust `os-config`
4. Clone to `~/.config/home-manager`
5. Switch

---

# Appendix: Skipjack
- JHU's HPC cluster
- Batch-oriented ephemeral compute, but long-lived WekaFS disk
