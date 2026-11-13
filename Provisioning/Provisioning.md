The config could be deployed in five ways, sorted in least-to-most degree of control

1. Managed Linux server
2. Rootful Linux server
3. (TBA) Nix on Darwin
4. NixOS VM
5. NixOS bare metal (laptop)

# Components
- Linux server deploys `home-manager.headless.nix`
- Nix on Darwin deploys `nix-darwin.nix` (which imports `home-manager.headless.nix` and `home-manager.nix`)
- NixOS VM deploys `nixos.headless.nix` (which imports `home-manager.headless.nix`)
- NixOS bare metal deploys `nixos.nix` (which imports `nixos.headless.nix` and `home-manager.nix`)
