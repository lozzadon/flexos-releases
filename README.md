# flexOS — Releases

Public releases, signed A/B OTA update payloads, and bootable x86_64 USB images for **flexOS** (*flexOS Consumer*).

## Release Assets

Each release tag on [GitHub Releases](https://github.com/lozzadon/flexos-releases/releases) includes:

- Bootable x86_64 disk image (`flexos-<version>-image.bin.zst`, split into `.part00`, `.part01`, ... when larger than 1900 MiB)
- Signed A/B OTA payload (`flexos-<version>-full.payload`, split into parts if needed)
- `manifest.json` and detached Ed25519 signature `manifest.json.sig`
- `SHA256SUMS.txt`
- `flexos-mok.cer` (public UEFI Secure Boot Machine Owner Key certificate)
- `install.sh` (download, verify, reassemble, and flash helper)

## Quick Install (USB Drive)

Download `install.sh` from the latest release alongside the release assets (or let it fetch them), then verify checksums before flashing:

```bash
chmod +x install.sh
./install.sh --device /dev/sdX
```

To verify manually without flashing:

```bash
sha256sum -c SHA256SUMS.txt
```

If the bootable image is split into parts:

```bash
cat flexos-<version>-image.bin.zst.part* > flexos-<version>-image.bin.zst
zstd -d flexos-<version>-image.bin.zst
```

## UEFI Secure Boot (First Boot MOK Enrollment)

flexOS keeps **UEFI Secure Boot enabled**. On first boot on a new PC:

1. `MokManager` will appear automatically because the boot image is signed with the flexOS MOK.
2. Select **Enroll MOK** (or **Enroll key from disk** using `flexos-mok.cer` on the EFI partition).
3. Verify the key fingerprint matches the release notes, confirm enrollment, and reboot.

Subsequent flexOS A/B OTA updates verify automatically against the embedded keys without re-enrolling.
