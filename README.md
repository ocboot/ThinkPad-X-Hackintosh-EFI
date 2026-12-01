# ThinkPad X — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-9-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ThinkPad X** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ThinkPad X Yoga 370** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases/download/latest/ThinkPad-X-Yoga-370-EFI.7z) · [Details](https://ocboot.com/thinkpad-x-yoga-370-efi/) |
| **ThinkPad X13** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases/download/latest/ThinkPad-X13-EFI.7z) · [Details](https://ocboot.com/thinkpad-x13-efi/) |
| **ThinkPad X230** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases/download/latest/ThinkPad-X230-EFI.7z) · [Details](https://ocboot.com/thinkpad-x230-efi/) |
| **ThinkPad X240** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases/download/latest/ThinkPad-X240-EFI.7z) · [Details](https://ocboot.com/thinkpad-x240-efi/) |
| **ThinkPad X260** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases/download/latest/ThinkPad-X260-EFI.7z) · [Details](https://ocboot.com/thinkpad-x260-efi/) |
| **ThinkPad X270** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases/download/latest/ThinkPad-X270-EFI.7z) · [Details](https://ocboot.com/thinkpad-x270-efi/) |
| **ThinkPad X280** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases/download/latest/ThinkPad-X280-EFI.7z) · [Details](https://ocboot.com/thinkpad-x280-efi/) |
| **ThinkPad X380 Yoga** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases/download/latest/ThinkPad-X380-Yoga-EFI.7z) · [Details](https://ocboot.com/thinkpad-x380-yoga-efi/) |
| **ThinkPad X390 T490 T490s** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases/download/latest/ThinkPad-X390-T490-T490s-EFI.7z) · [Details](https://ocboot.com/thinkpad-x390-t490-t490s-efi/) |

## Model Notes & BIOS Settings

### ThinkPad X Yoga 370

Lenovo ThinkPad Yoga 370 (7th Gen Kaby Lake platform) Hackintosh, 2-in-1 convertible laptop.

### ThinkPad X13

BIOS version 1.29; make sure to disable Secure Boot. Installation is straightforward.

If the laptop originally has an Intel Optane SSD, this EFI may not work and the SSD will need to be replaced. Built for 1080p panels; other resolutions may not work properly.

Speakers work (though volume is relatively low); microphone does not work; external display does not work.

### ThinkPad X230

Classic ThinkPad X230 (3rd Gen Ivy Bridge platform, QM77 chipset). Big Sur 11.1 is not supported; maximum supported version is Catalina.

### ThinkPad X240

ThinkPad X240 (4th Gen Haswell platform) Hackintosh. Recommended maximum for 4th Gen is Big Sur; overall stability is good.

Classic model. The panel was upgraded to 1080p, and the Wi-Fi card was swapped to an Intel AC card with working Wi-Fi and Bluetooth.

### ThinkPad X260

Currently running Mojave 10.14.6; compatible with Catalina 10.15.7 and Big Sur 11.1.

ThinkPad X260 (6th Gen Skylake platform) Hackintosh, a fairly standard setup. Stock 1366x768 panel; upgraded 1080p panels should theoretically work (test yourself).

Monterey 12 is recommended. To install Ventura 13, rename `config-13.plist` to `config.plist`. Sonoma 14 is also theoretically supported.

### ThinkPad X270

Classic ThinkPad X270 (6th Gen platform), straightforward hardware configuration, verified via a remote installation case.

Compatible with X270 6th and 7th Gen CPU models: the default `config.plist` targets 7th Gen; for 6th Gen, use `config-6th.plist`.

Audio codec is ALC298: if you reboot from Windows into macOS, there will be no sound—shut down completely and cold-boot directly into macOS to restore audio.

### ThinkPad X280

The i7-8550U shares the same CPU architecture as the i3-8130U, so they are broadly interchangeable and share this EFI (verified on Ventura 13).

### ThinkPad X380 Yoga

Notes: The stock SSD is a Samsung PM981, which is incompatible with macOS and should be replaced. Adding a second SSD via the WWAN slot is possible but slow, so directly replacing the main SSD is recommended.

### ThinkPad X390 T490 T490s

ThinkPad T490s (8th Gen Whiskey Lake-ULT platform, i5-8365U) Hackintosh, verified on Sonoma 14.7.1.

Universal EFI for T490, T490s, and X390 (8th Gen Whiskey Lake and 10th Gen models).

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ThinkPad-X-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
