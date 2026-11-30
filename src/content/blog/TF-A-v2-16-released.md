---
author: bharath-subramanian
title: Trusted Firmware-A v2.16 Released – Advancing Secure Firmware, Confidential Computing and Platform Enablement
date: 2026-11-30 09:00:00

image: "../../assets/images/blog/mp1_avenger_tf_crop_1500x1500.png"
---

## Advancing Secure Firmware, Confidential Computing and Platform Enablement

The TrustedFirmware.org community is pleased to announce the release of __Trusted Firmware-A (TF-A) v2.16__, alongside new releases of __TF-A Tests v2.16__, __TF-RMM v0.10.0__ and __Hafnium v2.16__.

Building on the foundations established in previous releases, this release delivers significant advancements in Arm architectural feature enablement, Live Firmware Activation (LFA), confidential computing, trusted boot, firmware resiliency and platform support.

With continued contributions from silicon vendors, technology partners and the open-source community, this release further strengthens Trusted Firmware as an open-source foundation for secure computing across cloud, automotive, edge and embedded systems.

## Trusted Firmware-A (TF-A) v2.16

### Architectural Feature and CPU Enablement

TF-A v2.16 expands support for Arm architectural features while simplifying their integration through a centralised architectural feature detection framework.

Key additions include:

* Support for FEAT_SRMASK, TRBE exceptions, Statistical Profiling Extension (SPE) enhancements and ANERR/ADERR.
* Experimental support for EL3 branch recording.
* CPU enablement for Cortex-X1C and Cortex-A520AE.
* Automated CPU errata discovery and workaround generation, improving the maintainability of CPU-specific firmware implementations.

These enhancements establish a stronger foundation for supporting evolving Arm architectures and CPU implementations.

### Advancing Live Firmware Activation and EL3 Runtime Services

Live Firmware Activation continues to be a significant area of development across the Trusted Firmware ecosystem.

This release introduces BL31 Live Firmware Activation, extending live activation capabilities to the EL3 runtime firmware itself.

Additional EL3 enhancements include:

* Synchronous external-abort injection.
* Recoverable Granule Protection Fault handling.
* A framework for implementation-defined CPU traps.
* Integration of RMM-defined policies into Live Firmware Activation decisions.

These developments advance the foundations for in-service firmware maintenance, improved system availability and policy-aware firmware updates.

### Confidential Computing and FIRME Enhancements

TF-A v2.16 continues to advance support for Arm Confidential Compute Architecture (CCA) through enhancements to the Firmware Interface for RME (FIRME).

Key developments include:

* Platform attestation services.
* Memory Encryption Context Identifier (MECID) management.
* Synchronous and asynchronous Integrity and Data Encryption (IDE) key management.
* Policy-aware Live Firmware Activation for Realm environments.

Together with the developments in TF-RMM, these capabilities strengthen the firmware foundations for confidential computing, protected device assignment and secure memory management.

### Enhanced Security, Trusted Boot and Firmware Services

Security and firmware resiliency remain central to this release.

Notable enhancements include:

* AES-256-CCM firmware image encryption and decryption.
* PSA-based X.509 certificate parsing.
* Non-blocking attestation operations.
* SHA-384 support for TPM-based measurements.
* PFDI fault-detection services.
* Errata Management ABI v1.1.
* FF-A v1.3 version-query and notification forwarding.

Storage capabilities have also been expanded with HyperFlash, octal-DTR and storage erase operations, providing additional flexibility for platform-specific boot and firmware-update implementations.

### Third-Party Library Enhancements

Several third-party libraries integrated into TF-A have been updated:

* **Mbed TLS:** Updated to version 3.6.7, incorporating security fixes.
* **LibEventLog:** Updated library integration, with TF-A calculating event-log buffer requirements.
* **LibTL:** Added support for an FDT overlay tag.
* **LibTPM:** Extended support for SHA-384 PCR operations, TPM capability discovery and PCR allocation.

These updates strengthen the cryptographic, measured boot and firmware handoff infrastructure available to platform developers.

## Expanding Platform and Ecosystem Support

TF-A v2.16 continues to broaden its platform coverage, reflecting the growing adoption of Trusted Firmware across diverse computing segments.

### New Platform Enablement

This release introduces support for the following platforms:

| Vendor / Organisation | New platforms |
| :--- | :--- |
| Arm | BaseV2 and TC5 |
| Altera | Agilex 3 and Agilex72 |
| NXP | i.MX952 and Nodebox v3 |
| Qualcomm | Shikra EVK, Arduino UNO Q and VENTUNO Q |
| Texas Instruments | AM62L3 BeagleBadge |
| Allwinner | A133 |
| Rockchip | RV1126B |
| Engicam | MicroGEA-STM32MP257D-RMM |

### Enhancements to Existing Platforms

* **Arm:** Added BaseV2 flash-image packaging, improved FVP integration for Live Firmware Activation and FIRME, RD-Aspen fault-detection support, and architectural feature and MMU enablement for FPGA platforms.
* **Qualcomm:** Expanded native clock, power management, CPUCP, access-control and diagnostic drivers, enabling Lemans EVK and RB3 Gen 2 to boot without a dependency on QTISECLIB.
* **STMicroelectronics:** Expanded STM32MP2 trusted boot, firmware image encryption and NAND, SPI and HyperFlash boot capabilities. Additional improvements include direct Linux boot, metadata GUID selection, NVMEM-backed backup registers and firmware-update support.
* **NXP:** Introduced i.MX93 M33 lifecycle management and system-sleep support, OP-TEE enablement for i.MX94 and i.MX952, S32G SCMI clock services, and LX2160 boot and storage improvements.
* **AMD/Xilinx:** Expanded dynamic and non-secure transfer-list handoff capabilities, including Versal Premium Gen 2, alongside improvements to SoC identification, suspend/resume and handoff validation.
* **QEMU and Raspberry Pi:** Introduced QEMU FIP loading through fw_cfg, suspend support and extended RMM manifests. Raspberry Pi 4 gains staged boot support incorporating transfer lists, SPMD and measured boot.

Additional platform improvements have landed for Texas Instruments, MediaTek, Rockchip and Renesas, covering multicore enablement, power management, memory protection, security and interrupt handling.

### Platform and Legacy Feature Retirement

As part of ongoing efforts to simplify maintenance and modernise the codebase, TC3, SPM_MM and NS_TIMER_SWITCH have been removed. Broadcom Stingray and fvp_ve have been deprecated.

Platform developers are encouraged to review the detailed changelog when migrating to this release.

## TF-RMM v0.10.0 – Advancing RMM 2.0 and Confidential Computing

TF-RMM v0.10.0 represents another significant milestone in the evolution of the open-source Realm Management Monitor implementation, progressing towards the RMM 2.0 specification and expanding its capabilities for confidential computing environments.

### RMM 2.0 and Device Assignment

Device Assignment support continues to evolve in alignment with the RMM 2.0 Beta 3 interfaces.

Enhancements include:

* Updated physical and virtual device management interfaces.
* PDEV stream management operations.
* VDEV initialisation and freshness tracking.
* Device measurement and address-range validation.
* Configurable per-Realm VDEV limits.

These developments further advance the foundations for assigning devices securely to confidential workloads.

### Dynamic Granule Tracking and Scalable Memory Management

Dynamic granule tracking introduces greater flexibility in managing protected memory.

This release adds:

* Configurable 2 MiB and 1 GiB tracking regions.
* Fine-grained and coarse-grained tracking.
* Dynamic donation and reclamation of tracking metadata.
* Resumable memory delegation, undelegation, sanitisation and rollback operations.
* Range-based protected, unprotected and device memory mapping operations, including partial progress and resumable processing where applicable.

These enhancements are important building blocks for improving memory-management scalability in confidential computing environments.

### Realm Lifecycle and CPU Management

Realm and RMM lifecycle management capabilities have been extended with Realm termination, RMM state queries, deactivation and reconfiguration.

Additional improvements remove sequential REC MPIDR restrictions and enable PSCI affinity queries to be handled within RMM.

### Attestation and Live Firmware Activation

Attestation capabilities have been extended with SHA-384 support, a new Realm Instance ID token claim, and updates to token formatting and Realm Initial Measurement inputs.

Live Firmware Activation enhancements introduce Realm-specific activation policies and transparent restart of attestation operations following firmware activation.

### Architecture and Memory Management

Additional improvements include:

* Virtual-address reservation, commit and reclamation interfaces.
* Per-CPU memory regions.
* Automatic LPA2 selection.
* PAN3 support.
* Strengthened EL2 Branch Target Identification protection.
* Additional PDEV stream and PSMMU information interfaces.

Initial GPT-management and architectural-device ABI stubs have also been introduced, providing foundations for future development. These interfaces should not be interpreted as complete feature implementations.

## Hafnium v2.16 – Further Adoption of FF-A v1.3

Hafnium v2.16 continues to advance its implementation of the Arm Firmware Framework for A-profile (FF-A), with significant enhancements to notification management, version negotiation, communication buffers and memory mapping.

### Extended FF-A Notification Framework

Support for the new FF-A v1.3 notification interfaces has been introduced:

* FFA_NOTIFICATION_BIND2
* FFA_NOTIFICATION_UNBIND2
* FFA_NOTIFICATION_SET2
* FFA_NOTIFICATION_GET2

The enhanced notification framework supports up to 384 notification IDs per VM/SP category, alongside selective notification retrieval, capability discovery and per-endpoint allocation limits.

These improvements provide greater flexibility for communication between virtual machines and Secure Partitions.

### FF-A Version Negotiation

New compatible-version and current-version query capabilities improve FF-A version negotiation, supported by framework-use and outstanding-invocation tracking.

### Larger Communication Mailboxes

Configurable RX/TX buffers ranging from 4 KiB to 16 KiB are now supported, enabling memory-send fragments to be sized according to the sender's mailbox.

Existing one-page fragment limits are retained for legacy FF-A v1.0 and hypervisor-to-SPMC forwarding paths.

### Memory Mapping Enhancements

Hafnium introduces non-identity memory mappings across its page-table and virtual-machine interfaces. Support has also been added for RWX normal-memory regions in S-EL1 partitions.

## TF-A Tests v2.16 – Expanding Firmware Validation

TF-A Tests continues to evolve alongside the firmware implementations, expanding validation coverage for architectural features, confidential computing, firmware services and platform-specific functionality.

Key areas of expanded validation include:

### Live Firmware Activation

* BL31 activation testing, including multi-CPU cancellation scenarios.
* Validation that Realm policies can prevent firmware activation.

### Confidential Computing and RMM 2.0

* Updated Device Assignment tests aligned with the evolving RMM 2.0 interfaces.
* Granule tracking, metadata reclamation and stateful operations.
* Realm termination and RMM lifecycle management.
* Protected device lifecycle and stream-management validation.
* Extended Realm Plane, exception and memory-permission testing.

### FIRME and Architectural Features

* Platform attestation and Granule Protection Fault tests.
* Blocking and non-blocking IDE key management operations.
* New SRMASK, SPE and TRBE architectural feature tests.
* Expanded RAS and PSCI validation.

### FF-A and Platform Validation

* Expanded FF-A v1.3 notification and version-negotiation tests.
* RD-Aspen platform enablement and RAS fault-injection validation.
* Expanded AMD/Xilinx platform-specific power management and system restart testing.
* Improvements to common test infrastructure and platform portability.

These developments strengthen validation coverage alongside the evolving firmware implementations.

## Release Notes and Source Code

For a complete overview of the changes, new features, resolved issues and platform-specific improvements, please refer to the detailed project changelogs and corresponding release tags.

| Project | Release notes | Source code |
| :--- | :--- | :--- |
| Trusted Firmware-A v2.16 | [Changelog](https://tf-a.docs.trustedfirmware.org/en/v2.16.0/change-log.html#id1) | [Release tag](https://review.trustedfirmware.org/plugins/gitiles/TF-A/trusted-firmware-a/+/refs/tags/v2.16.0) |
| TF-A Tests v2.16 | [Changelog](https://tf-a-tftf.docs.trustedfirmware.org/en/v2.16.0/change-log.html#version-2-16) | [Release tag](https://review.trustedfirmware.org/plugins/gitiles/TF-A/tf-a-tests/+/refs/tags/v2.16.0) |
| TF-RMM v0.10.0 | [Changelog](https://tf-rmm.readthedocs.io/en/tf-rmm-v0.10.0/about/change-log.html#v0-10-0) | [Release tag](https://review.trustedfirmware.org/plugins/gitiles/TF-RMM/tf-rmm/+/refs/tags/tf-rmm-v0.10.0) |
| Hafnium v2.16 | [Changelog](https://hafnium.readthedocs.io/en/v2.16.0/change-log.html#id1) | [Release tag](https://review.trustedfirmware.org/plugins/gitiles/hafnium/hafnium/+/refs/tags/v2.16.0) |
| TF-A OpenCI Scripts v2.16 | — | [Release tag](https://review.trustedfirmware.org/plugins/gitiles/ci/tf-a-ci-scripts/+/refs/tags/v2.16.0) |

Further information about the projects, development activities and opportunities to contribute can be found at [TrustedFirmware.org](https://www.trustedfirmware.org/).

## Acknowledgements

The TF-A v2.16 release reflects the continued collaboration of the global TrustedFirmware.org community, bringing together silicon vendors, technology partners, maintainers, reviewers and individual open-source contributors.

We would like to thank everyone who contributed their expertise, engineering effort and time to making this release possible.

Through continued open collaboration, TrustedFirmware.org remains committed to advancing secure, reliable and maintainable firmware implementations that meet the evolving needs of the Arm ecosystem, from embedded and edge devices to large-scale cloud and confidential computing infrastructure.

We look forward to the community's continued contributions and collaboration as we build the next generation of secure firmware together.

## About TrustedFirmware.org

TrustedFirmware.org is an open source project implementing foundational software components for creating secure devices. Trusted Firmware provides a reference implementation of secure software for processors implementing both the A-Profile and M-Profile Arm architecture. It provides SoC developers and OEMs with a reference trusted code base complying with the relevant Arm specifications. Trusted Firmware code is the preferred implementation of Arm specifications, allowing quick and easy porting to modern chips and platforms. This forms the foundations of a Trusted Execution Environment (TEE) on application processors, or the Secure Processing Environment (SPE) of microcontrollers.

[TrustedFirmware.org](https://www.trustedfirmware.org) is member driven and member funded.

To learn more about membership and its benefits, please see the [following page](/about) or send a request for more information to enquiries@trustedfirmware.org.
