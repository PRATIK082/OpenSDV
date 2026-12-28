# BSW and ECU Software Stack Landscape

## 1. ECU software layers
A typical ECU may include application functions; application framework; runtime/IPC/middleware; BSW services; ECU and hardware abstraction; MCAL/HAL/device drivers; OS/RTOS/bare metal; bootloader/update/recovery; configuration, code generation and test tooling. Exact layering differs between AUTOSAR CP/AP, Linux, RTOS and vendor-specific platforms.

## 2. AUTOSAR Classic Platform
Classic targets deeply embedded, statically configured real-time ECUs. Core concepts include SWCs, RTE/VFB, BSW, ECU abstraction, MCAL, OS tasks/alarms/events and ARXML configuration.

| BSW area | Example responsibilities/modules |
|---|---|
| System services | EcuM, BswM, SchM, WdgM, OS integration |
| Communication | CanIf, CanTp, PduR, Com, CanSM, CanNm, LinIf, EthIf |
| Diagnostics | Dcm, Dem, FiM, diagnostic event/session handling |
| Memory | NvM, MemIf, Fee, Ea and drivers |
| ECU abstraction | I/O, communication and peripheral abstraction |
| MCAL | MCU, Port, Dio, Adc, Pwm, Spi, Can, Lin, Eth, Wdg, Icu |
| Boot/update | Boot manager, flash programming, download and recovery |
| Safety/security | Watchdogs, E2E protection, crypto and programme-specific mechanisms |

Names/scope depend on AUTOSAR release and vendor implementation. This list is not a substitute for the applicable specification.

## 3. AUTOSAR Adaptive
Adaptive targets high-performance compute and service-oriented applications. ARA APIs and functional clusters include execution management, communication, diagnostics, persistency, logging and update-related services.

Distinguish the specification from implementation. AUTOSAR CAPI supplies source implementation and generators, but its access/IPR conditions need checking. Commercial AP implementations may provide tools and support. Linux plus non-AUTOSAR middleware can implement similar patterns but must not be labelled AUTOSAR Adaptive unless conformant.

References: [Adaptive](https://www.autosar.org/standards/adaptive-platform) · [CAPI](https://www.autosar.org/capi) · [CAPI source](https://github.com/AUTOSAR/capi).

## 4. Open-source and non-AUTOSAR ECU frameworks

| Project | Scope | License/access | Fit and limitation |
|---|---|---|---|
| Eclipse OpenBSW | Embedded C++ lifecycle, CAN/DoCAN/UDS, OS abstraction, I/O and tooling | Apache-2.0 | Non-AUTOSAR BSW-style MCU foundation; explicitly excludes AUTOSAR BSW/RTE |
| Arctic Core | Historical AUTOSAR-oriented implementation | Public repository uses GPL-family terms; inspect exact files/branch | Research/learning reference; do not assume maintained production conformance |
| AS / Automotive Software | AUTOSAR 4.4-oriented BSW, tools and libraries | Free evaluation/study; commercial use requires commercial license per project site | Not unrestricted open source; verify terms |
| Zephyr subsystems | RTOS, drivers, networking, services | Apache-2.0 | Embedded foundation, not AUTOSAR BSW replacement |
| FreeRTOS ecosystem | Kernel and vendor/device libraries | Kernel MIT; components can differ | RTOS foundation; project assembles additional BSW |
| Eclipse ThreadX | RTOS, TCP/IP, filesystem, USB, GUI | MIT project components; check notices | RTOS suite, not AUTOSAR BSW |
| Vendor MCU SDKs | HAL, drivers, startup, boot, examples | Varies | Often strongest hardware support; license and assurance vary |
| Linux | Kernel, driver model, networking, processes | Kernel GPL-2.0-only; user-space mixed | MPU/SoC platform, not MCU BSW stack |

Sources: [OpenBSW](https://github.com/eclipse-openbsw/openbsw) · [OpenBSW scope](https://projects.eclipse.org/proposals/eclipse-openbsw) · [Arctic Core](https://github.com/inniyah/arctic-core) · [AS Automotive Software](https://autoas.github.io/as/) · [Zephyr](https://www.zephyrproject.org/) · [FreeRTOS](https://www.freertos.org/) · [ThreadX](https://threadx.io/).

## 5. MCAL, HAL and driver reality
MCAL is tightly coupled to MCU peripherals, silicon revision, compiler, memory map and safety/security assumptions. For each target record MCU/SoC and revision; vendor package/license; compiler/linker; startup/clock/pinmux; DMA/cache/interrupt/multicore behaviour; safety manual/errata; boot/secure boot; debug/trace/manufacturing tools.

An open RTOS does not imply the silicon vendor's MCAL is open source. A free SDK does not necessarily grant unrestricted redistribution or production use.

## 6. Bootloader and update architecture
Capture Boot ROM and first-stage boot; secure boot/signature verification; A/B or recovery strategy; flash layout and power-fail behaviour; diagnostic programming transport; version compatibility and anti-rollback; ECU dependency ordering; recovery/watchdog; OTA campaign and audit.

## 7. Diagnostics and network stacks
Document CAN/CAN FD/LIN/Ethernet drivers; UDS services, sessions, DTC/event memory and security access; DoCAN/DoIP; XCP; network management and sleep/wake; E2E protection, CRC, counters and timeout supervision. Eclipse OpenSOVD provides a service-oriented diagnostics implementation and complements rather than replaces every ECU UDS/DoIP need: [OpenSOVD](https://projects.eclipse.org/projects/automotive.opensovd).

## 8. Selection checklist
- Is it AUTOSAR implementation or BSW-style alternative?
- Which release/modules are implemented? Is RTE included?
- Which MCUs/MCAL/compiler are supported?
- Is the license compatible with intended use and distribution?
- What are release cadence, maintainers and support signals?
- What timing, memory, safety and cybersecurity evidence exists?
- Are diagnostics, boot, OTA and manufacturing covered?
- Can it coexist through stable interfaces?
