# Moto G Power 2026 (XT2617V / vegas26) — Firmware 4_9 Compatibility Notes

> **Status:** Self-reported test on one device. Not an official Motorola procedure.
>
> The firmware package is my own mirror of a previously-downloaded 4_9 build, not pulled fresh from Motorola.

 > For the QR Code enrollment, on the setup splash screen, tap it 7 times until you get a QR Code scanner screen and scan the QR code at [Sanrax's TestDPC QR](https://sanrax.github.io/testdpc-qr/) and follow the steps. 

## Disclaimer

I am not responsible for bricked devices, soft-bricked devices,
boot loops, lost data, voided warranties, revoked warranties,
failed flashes, corrupted partitions, dead eFuses, activation
locks you can't get back out of, you zeroing the
IMEI, thermonuclear war, or you missing a call because your phone
was stuck on the Motorola logo. Flash at your own risk.
> *If it breaks, you get to keep both pieces. If you point the finger at me for messing up your device, I will laugh at you. Maybe.*



## Device and firmware identification

- **Device:** Moto G Power 2026
- **Model:** XT2617V
- **Codename:** `vegas26`
- **Firmware family identifier:** `cid51`
- **Reported package family:** TracFone prepaid
- **Tested firmware:** `4_9`
- **Later firmware involved in the report:** `4_9_2`

Full reported 4_9 package identifier:

```text
VEGAS_OG_SYS_W1WEOS36.48_22_3_3_4_9_subsidy_TRAC_VALUE_SUPER_RSU_regulatory_DEFAULT_cid51_CFC
```

## Reported observation

The author reports the following behavior on one XT2617V:

| Firmware | Reported behavior |
|---|---|
| `4_9_2` | Setup reached a Motorola Phone Activation error during the author's TestDPC QR workflow. |
| `4_9` | The author's QR workflow completed; the device displayed “Work profile deleted” and “Admin relinquished device for personal use.” after de-enrolling from Test DPC. OTA is broken (Package verification failed) |

This is an individual report. It does not establish that every XT2617V, Straight Talk device, or TracFone prepaid device will behave the same way. The precise cause of the difference has not been independently established.

## Files reported in the firmware package

These are the included firmware files in the Google Drive:

- `vbmeta.img`
- `vbmeta_system.img`
- `boot.img`
- `init_boot.img`
- `vendor_boot.img`
- `dtbo.img`
- `super.img_sparsechunk.0` through `super.img_sparsechunk.25`

You need platform-tools r33.0.3 since newer versions could break flashing. Other versions are not confirmed. You'll also need Motorola USB Drivers, or any driver that can properly detect it in Fastboot and use ADB. I'll include this version of platform-tools as a release.
The firmware archive can be found [here](https://drive.google.com/drive/folders/10I3aswQjzucI4wsNynUE8DIyyKKRrU_N?usp=drive_link). 


## Verify your downloaded archive

Before using any firmware package:

1. Confirm the package is specifically intended for the exact model and variant.
2. Check that all expected files are present and that their sizes are nonzero.
3. Do not treat a successful file check as proof that a firmware package is safe or compatible.


## Important cautions

- Firmware flashing can erase data or leave a device unable to boot.
- A matching model number alone does not prove that a package is compatible with a carrier variant or bootloader state.
- Fastboot accepting a command is not proof that the complete firmware operation is safe.
- Do **NOT**, at all costs, interrupt a firmware operation.
- Keep a verified copy of the device's original firmware and important personal data.
- Use Motorola's official support and recovery resources for device recovery.
