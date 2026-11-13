# FIDO2 Full-disk Encryption Salt
TPM2 is used as part of the secret used to unlock the root disk. In particular,
it is used to seal the salt necessary for the HMAC-Secret algorithm.
- Since systemd-cryptsetup idiomatic use is to unlock a disk, we store the FDE salt as a loop device image.
- The image has a single source of truth in `agenix` (doubly encrypted), but will be copied to each initrd image at generation time.
- Possible to be consumed by different FIDO2 keys
  - Also means that it is rotated independently of the FIDO2 keys
- Encryption-only (no AEAD) since its part of initrd, which have its own secure boot integrity mechanism. In other words, this is encrypt-then-sign mechanism.
- WARN: the decrypted salt could be read by entering emergency initrd shell.

## Test
Use the script below to check whether the current state of the TPM can decrypt the salt

```bash
# Assuming IMAGE_PATH is the path to the `fido2-fde-salt.luks` file...

# Step 1: Attach as loop device
LOOP_DEV=$(sudo losetup --find --show "$IMAGE_PATH") 

# Step 2: decrypt the loop device with TPM through dm-crypt
sudo systemd-cryptsetup attach "fido2-fde-salt" "$LOOP_DEV" - "tpm2-device=auto,headless=true"

# Step 3: check the length of the salt
test "$(sudo dd if="/dev/mapper/fido2-fde-salt" bs=32 count=1 status=none | wc -c)" -eq 32

# Cleanup
sudo systemd-cryptsetup detach "fido2-fde-salt"
sudo losetup --detach $LOOP_DEV
```

# systemd-creds
## Machine ID
- Not part of agenix, since it is needed in stage 1
- Assumes that `/boot/loader/credentials` is not part of impermanence

### Test
Test if it is equal to `/etc/machine-id`
```bash
base64 -w0 /boot/loader/credentials/system.machine_id.cred |
    sudo systemd-creds decrypt --name=system.machine_id - -
```

### Enroll
- On a normal boot, systemd will generate random `/etc/machine-id`
- Persist it with the following command:
```bash
systemd-creds encrypt -T \
    --name=system.machine_id \
    /etc/machine-id - |
    base64 -d |
    sudo tee /boot/loader/credentials/system.machine_id.cred >/dev/null
```

## age Identity
