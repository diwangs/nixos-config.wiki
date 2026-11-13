# Provisioning a VM
Currently, the config is set up for these hypervisors:
- Proxmox (KVM)
- AWS EC2 (nitro)
- GCP (Shielded VM)

## Proxmox
The Flake is designed as a VM template that you could instantiate multiple times

### Template Creation
1. From another machine -> build disko script then build the raw image
2. Import the raw image to Proxmox and create a VM from it (without launching)
3. Turn that VM into a template

### Instantiation
In Proxmox, do the following
1. Instantiate template
2. Rotate LUKS volume key
2. Provision vTPM + systemd-pcrlock
3. Provision LUKS2 keyslot -> add key from vTPM
4. Provision `agenix` -> TPM-backed from systemd-creds
5. Provision lanzaboote Secure Boot
