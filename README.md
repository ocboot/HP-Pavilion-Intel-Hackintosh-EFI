# HP Pavilion Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP Pavilion Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP Pavilion 14 cs3xxx ce3xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Pavilion-Intel-Hackintosh-EFI/releases/download/latest/HP-Pavilion-14-cs3xxx-ce3xxx-EFI.7z) · [Details](https://ocboot.com/hp-pavilion-14-cs3xxx-ce3xxx-efi/) |
| **HP Pavilion g4** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Pavilion-Intel-Hackintosh-EFI/releases/download/latest/HP-Pavilion-g4-EFI.7z) · [Details](https://ocboot.com/hp-pavilion-g4-efi/) |
| **HP Pavilion Gaming 15-cx0xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Pavilion-Intel-Hackintosh-EFI/releases/download/latest/HP-Pavilion-Gaming-15-cx0xxx-EFI.7z) · [Details](https://ocboot.com/hp-4-pavilion-gaming-15-cx0xxx-efi/) |
| **HP Pavilion Gaming 15-dk0xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Pavilion-Intel-Hackintosh-EFI/releases/download/latest/HP-Pavilion-Gaming-15-dk0xxx-EFI.7z) · [Details](https://ocboot.com/hp-5-pavilion-gaming-15-dk0xxx-efi/) |
| **HP Pavilion Power 15-cb0xx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Pavilion-Intel-Hackintosh-EFI/releases/download/latest/HP-Pavilion-Power-15-cb0xx-EFI.7z) · [Details](https://ocboot.com/hp-3-pavilion-power-15-cb0xx-efi/) |

## Model Notes & BIOS Settings

### HP Pavilion 14 cs3xxx ce3xxx

For HP Pavilion 14-ce3xxx, cs3xxx, and similar models with 10th-gen Intel Ice Lake processors.

Important Storage Mode Note: Some factory-installed NVMe SSDs operate in RST (Optane) mode by default, and HP BIOS often hides the option to switch to AHCI. If it cannot be switched to AHCI, the macOS installer will not detect the drive.

### HP Pavilion g4

For the classic 3rd-gen Ivy Bridge HP Pavilion g4 (i3-3110M processor).

OS & Configuration Notes:
1. Recommended OS: The HD 4000 iGPU is officially supported up to macOS Catalina; Catalina 10.15.7 is recommended for the smoothest experience.
2. BIOS Settings: Ensure UEFI mode (if supported) and AHCI mode are enabled.

### HP Pavilion Gaming 15-cx0xxx

For HP Pavilion Gaming 15-cx0xxx laptops (8th-gen Intel Coffee Lake H-series platform).

Installation Tips: Be sure to disable Secure Boot and enable AHCI mode in BIOS; the dGPU cannot be driven and is disabled in the EFI to reduce overall power draw.

### HP Pavilion Gaming 15-dk0xxx

For HP Pavilion Gaming 15-dk series and the architecturally similar 17-cd series (9th-gen Intel platform).

Installation Notes (Must Read):
1. Storage Mode Lock: Some factory batches lock the storage controller to RST RAID in BIOS with the AHCI option hidden, preventing drive detection. If AHCI cannot be enabled in BIOS, consider installing to an external drive.
2. SSD Note: Some batches come with a Samsung PM981/PM981a SSD, which has compatibility conflicts with macOS and needs to be replaced.
3. dGPU-Only Batches: Very few batches are dGPU-only (iGPU disabled); such units cannot run Hackintosh.

### HP Pavilion Power 15-cb0xx

For HP Pavilion Power 15-cb0xx series 7th-gen H-series laptops. Tested working on macOS Monterey 12.6, and theoretically supports Ventura 13. Essential features for daily use work well.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-Pavilion-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
