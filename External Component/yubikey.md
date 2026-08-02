Policy: enforce both User Presence (UP) and User Verification (UV)
- User Presence -> touch, prevents unlock action to be automated
  - For automated secret, use a TPM2
- User Verification -> PIN, prevents unauthorized access even if stolen


# FIDO2
Protocol access enrollment from a fresh key
```bash
# Last verified with `ykman` v5.9.2
ykman fido access change-pin
ykman fido access verify-pin
```

## PAM
FIDO2 for login (GDM), CLI (`sudo`), and GUI (Polkit)

### Test
- GDM -> lock, logout, or reboot
- CLI -> `sudo` with FIDO2 key

### Enroll
```bash
nix shell nixpkgs#pam_u2f
pamu2fcfg -N -t=eddsa # -N for PIN verification
# Add output to `aspect/user.nix` then switch
```

## LUKS2 FDE
TODO


# PIV
- Protocol enrollment -> run SSH then `age-plugin-yubikey` enrollment
  - Don't run `age-plugin-yubikey` first since `yubikey-agent` require fresh keys

## SSH
Default: 
- UP policy -> always
- UV policy -> once

### Test
```bash
# Authentication: add it to GitHub and test
ssh git@github.com

# Signing? TODO
```

### Enroll
```bash
systemctl --user stop yubikey-agent.service
yubikey-agent -setup # Will print new public key
systemctl --user start yubikey-agent.service
```

## age
- Uses secp256r1, since it's the only "tagged" key type supported by `age` as of 260729 (`p256tag`)
- Default: 
  - UP policy -> always 
  - UV policy -> once

### Test
```bash
# Given an encrypted file `ciphertext.age`...
age-plugin-yubikey -i | rage -d -i - ciphertext.age
```

### Enroll
```bash
age-plugin-yubikey # Will generate p256tag age key
```
