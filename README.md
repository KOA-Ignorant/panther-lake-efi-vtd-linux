Linux EFI Boot Handover Failure on Intel Panther Lake with VT-d Enabled

Overview

This repository documents my findings regarding a Linux EFI boot failure encountered on an Intel Panther Lake laptop with VT-d enabled.

The objective was to establish a functional Linux virtualization host without sacrificing hardware-assisted DMA isolation or Secure Boot.

Tested Environment

- Lenovo LOQ 15IPH11E (83Y8)
- Intel Panther Lake
- Red Hat Enterprise Linux 10.3
- Linux kernel 6.12.0-264.22.1.el10_3.x86_64
- UEFI and Secure Boot enabled
- Intel VT-d enabled
- SELinux enforcing
- KVM/QEMU virtualization

Verified Workaround

The following kernel parameter resolved the observed boot failure:

"efi=disable_early_pci_dma"

This parameter enables an early-boot DMA mitigation by disabling PCI bridge bus mastering during the EFI handover process.

Validation Results

- Successful Linux boot
- Operational Intel VT-d and IOMMU
- Interrupt remapping
- Independent IOMMU groups
- Successful VFIO PCI passthrough
- Automatic PCI device release and reassignment
- Native Ethernet driver initialization inside OpenBSD
- Enforcing SELinux/sVirt confinement

Technical Report

"Download the complete technical report (PDF)" (Panther_Lake_EFI_VTd_Technical_Report.pdf)

Limitations

These findings are based on a single tested hardware platform. The underlying cause of the EFI boot failure has not been conclusively established.

This workaround is not presented as a universal solution for all Panther Lake systems.

Community Contributions

Independent reproduction results, technical corrections, hardware compatibility reports and additional findings are welcome through GitHub Issues.

The purpose of this publication is to assist other Linux users experiencing similar boot failures while preserving hardware-assisted virtualization security.

References

- "Linux kernel parameters" (https://docs.kernel.org/admin-guide/kernel-parameters.html)
- "Linux EFI configuration source" (https://github.com/torvalds/linux/blob/v6.12/drivers/firmware/efi/Kconfig)
- "Linux VFIO documentation" (https://docs.kernel.org/driver-api/vfio.html)

---

Independent technical investigation — December 2026.
