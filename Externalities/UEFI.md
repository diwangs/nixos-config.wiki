# UEFI Secure Boot
- Keys are stored in `age-secrets`. To decrypt without switching, use `nixos-rebuild test`.
- Creating keys -> see `age-secrests` README
- Enrolling keys -> `lanzaboote` will auto-enroll keys if it detects setup mode
  - Setup mode -> delete PK, KEK, and db (exlcuding dbx)
  - Delete individually, "Erase all" will also erase dbx
  - Auto-enrollment will happen next boot
  - If firmware is not on setup mode, `lanzaboote` will gracefully skip auto-enroll

# Measured Boot
- TPM2 measurement is facilitated by `lanzaboote` through `systemd-pcrlock`
- Bound to PCR 0 (firmware code), 4 (lanzastub), and 7 (Secure Boot setting)
- Protects the future FIDO2 salt while it is at rest

# Firmware Update

Updating the firmware (e.g., version, secure boot keys) needs special attention with respect to measured boot.

## `fwupd` UEFI Update
The built-in fwupd `pcrlock` plugin prepares measured-boot policy according to
the device being updated:

- A `uefi_capsule` device marked as host firmware by its ESRT
  `SYSTEM_FIRMWARE` kind (`X-System` metadata) unlocks firmware-code
  predictions for PCR 0.
- `uefi_db`, `uefi_dbx`, `uefi_kek`, and `uefi_pk` unlock both Secure Boot
  policy and authority predictions for PCR 7.
- Other devices do not change pcrlock policy.
- PCR 4 is usually not unlocked. Lanzaboote predicts normal boot-stub changes
  automatically; do not run `systemd-pcrlock unlock-pe`.
  - It will unlock if the current booted system is off the future boot entry (e.g., rebuilt more than 5 times)

For a matching device, the plugin records runtime state, unlocks the required
components, and restarts `systemd-pcrlock-make-policy.service` before fwupd
deploys the update. On success, the policy remains relaxed until reboot, when
the normal pcrlock units generate components for the new measurements.

Failure handling prioritizes boot availability:

- A failure before deployment restores the current components and policy
  immediately.
- If deployment may have started, the components remain relaxed until reboot,
  even when fwupd reports failure. A UEFI capsule may already be staged.
- If preparation rollback fails, or fwupd is interrupted, the affected
  component is also treated as deferred until reboot.
- Deferred state is stored in `/run/fwupd-pcrlock/state.ini`. Do not manually
  run a `lock-*` command while that file exists; reboot before retrying.
- Corrupt or unavailable runtime state blocks matching updates. Unrelated
  device updates remain unaffected.

## Manual UEFI Update
Changes to Secure Boot keys or settings made outside fwupd still require the
manual PCR 7 preparation described in the TPM2 salt playbook.

```bash
# 1. Ensure auth files are current 
# 2. Unlock PCR-7 components
# 3. Reboot to firmware, delete PK
#    - Unclear: whether to turn off enforcement manually
# 4. Reboot, systemd-boot will fire autoEnroll and ask for another reboot
# 5. Reboot normally to userspace
#    - Make sure this boot has enforcement on
# 6. PCR will relock after reaching userspace
```
