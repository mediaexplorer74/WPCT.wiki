# Everything about Windows Phone devices

## [Firmware](https://osg.wiki/books/all-about-deados/chapter/firmware)
Qualcomm [Bootloader](https://osg.wiki/books/all-about-deados/chapter/bootloader)s

Windows Phones has had two different major bootloader revisions across its life span. Various changes have been made to the entire bootchain and emergency download 9008 technologies. For easier understanding, we will have to differentiate both bootloaders in this article.

### Terminology
Starting with the Qualcomm Snapdragon 800, Qualcomm Snapdragon 610, Qualcomm Snapdragon 400 (msm8x26) and the Qualcomm Snapdragon 210 respectively, Windows Phones used a new type of bootloader we will call in this section Bootloader Spec B.

For the rest of the supported Qualcomm Snapdragon Processors on Windows Phone, we will call these in this section Bootloader Spec A.

### Differences

Bootloader Spec A

Devices with a Bootloader Spec A typically include 3 Secondary bootloaders, SBL1, SBL2 and SBL3 respectively. On Bootloader Spec A devices, SBL3 can contain code for Mass Storage mode. The UEFI non volatile storage partitions are composed of:

- UEFI_NV
- UEFI_BS_NV
- UEFI_RT_NV
- UEFI_NV_RPMB

The format for these partitions differ with Bootloader Spec B.

These bootloaders do not implement the necessary UEFI interfaces for UEFI Mass Storage mode functionality to work (typically via Mobile Startup or Developer Menu) and thus can only use SBL3 mass storage implementations. They also do not implement the necessary UEFI interfaces for Secure WIM loading via FFU Loader.

Bootloader Spec B
Devices with a Bootloader Spec A typically include 1 Secondary bootloader: SBL1. No SBL3 is present, removing the ability to have a SBL3 with code for Mass Storage mode. The UEFI non volatile storage partitions are composed of:

- UEFI_BS_NV
- UEFI_RT_NV
- UEFI_NV_RPMB (hidden from the user portion of the eMMC)

The format for these partitions differ with Bootloader Spec B.

These bootloaders do implement the necessary UEFI interfaces for UEFI Mass Storage mode functionality to work (typically via Mobile Startup or Developer Menu) and can't use SBL3 mass storage implementations. They also do implement the necessary UEFI interfaces for Secure WIM loading via FFU Loader.

### Exploits

Bootloader Spec A

UEFI non volatile storage variable duplication (by gus33000, based on HealthCliff Spec B work)

SBL1 signature check bypass (by HealthCliff)

Arbitrary data flashing via streaming 9008 protocol (by HealthCliff)

Bootloader Spec B

UEFI non volatile storage variable duplication (by HealthCliff)

## Bootloader


### Configuring a Lumia for Flight Signing

In this part we will discuss how to configure a Lumia for Flight Signing.

As of 2017, the old Windows Insider application has been shut down, and thus hacks are required to enable Flight Signing on devices.

### Preparations

WPinternals must be installed on the target computer with the resources to unlock the phone bootloader prepared.

OSFMount must be downloaded in order to modify a partition.

A copy of the SbcpFlightToken.p7b must be downloaded.

Bootloader Spec A

Primary method (Easiest)

Unlock the device using WPinternals.

Go to mass storage mode

Paste the token file into EFIESP\efi\Microsoft\Boot\policies\

Reboot the phone

Alternative method to not cause issues with delta packages (CBSU/SPKU)

If you do not want interferences with updates caused by a patched mobilestartup.efi file, you can proceed to the following:

- Unlock the device using WPinternals.
- Go to the dump section of WPinternals, select the path to your device FFU file.
- Select a destination path for the EFIESP partition.
- Dump
- Mount the EFIESP.bin file you just dumped via WPinternals via OSFMount (make sure you disable read only and use Direct writing mode)
- Paste the token file into EFIESP\efi\Microsoft\Boot\policies\
- Unmount EFIESP.bin via OSFMount
- Go to the flash section of WPinternals
- Scroll down to the flash partition manually area
- Select your modified EFIESP.bin file
- Flash
- Reboot the phone

Bootloader Spec B

- Go to the dump section of WPinternals, select the path to your device FFU file.
- Select a destination path for the EFIESP partition.
- Dump
- Mount the EFIESP.bin file you just dumped via WPinternals via OSFMount (make sure you disable read only and use Direct writing mode)
- Paste the token file into EFIESP\efi\Microsoft\Boot\policies\
- Unmount EFIESP.bin via OSFMount
- Go to the flash section of WPinternals
- Scroll down to the flash partition manually area
- Select your modified EFIESP.bin file
- Flash
- Reboot the phone

## [OS](https://osg.wiki/books/all-about-deados/chapter/os)
[File formats](https://osg.wiki/books/all-about-deados/chapter/file-formats)
CBS/CBSU/CBSR
CBS - Canonical package CBSU - Delta package CBSR - Recall package

## SPKG/SPKU/SPKR
SPKG - Canonical package SPKU - Delta package SPKR - Recall package