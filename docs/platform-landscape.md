# SDV Platform Landscape

## 1. Composable layers, not one monolithic stack
An SDV is a heterogeneous distributed system. Separate OS/runtime, hardware abstraction, ECU BSW/platform services, middleware, vehicle data APIs, applications, lifecycle and assurance.

## 2. Platform families

| Family | Examples | Typical fit | Key evaluation |
|---|---|---|---|
| Classic automotive ECU | AUTOSAR Classic, commercial BSW, vendor SDK, OpenBSW-style framework | MCU real-time control | Timing, memory, MCAL, safety, diagnostics |
| High-performance ECU | Eclipse S-CORE, AUTOSAR Adaptive, Linux + middleware | Domain controller / HPC | Isolation, IPC, scheduling, update, assurance |
| Automotive Linux | AGL, AGL SoDeV, Eclipse Leda, Yocto OEM distro | Cockpit, gateway, HPC | BSP, kernel, LTS, update and security |
| General embedded Linux | Yocto/OpenEmbedded, Buildroot, Debian-derived | Gateway, custom MPU | Footprint, reproducibility, BSP ownership |
| Open RTOS | Zephyr, FreeRTOS, Eclipse ThreadX, RTEMS | MCU and sensor nodes | Timing, MPU, drivers, safety evidence |
| Commercial RTOS | QNX, INTEGRITY, VxWorks | High-reliability compute | License, certification scope, toolchain |
| Hypervisor | Xen, KVM, Jailhouse | Mixed-OS compute | Isolation, device assignment, interrupts |
| Robotics / autonomy | ROS 2, DDS, Zenoh, Gazebo, CARLA | R&D, autonomy and simulation | Determinism, safety boundary, production adaptation |
| Industrial / edge | OPC UA, Zenoh, MQTT | Factory, fleet, edge | Data model, security, offline behaviour |

## 3. Openness and maturity categories
Classify each candidate as production product with public source; mature open-source project; automotive-focused project; research/incubating project; source-available or membership-gated project; commercial product; or standard/specification without implementation. Open source is not synonymous with vehicle qualification.

## 4. Ecosystem anchors

### Automotive Grade Linux and SoDeV
AGL is a Linux-based automotive collaboration. SoDeV combines AGL UCB with projects including Linux containers, VirtIO, Xen, Yocto and Zephyr for software-first development and integration. Supported boards and release content are version-specific.
- [AGL SoDeV release (May 2026)](https://www.linuxfoundation.org/press/automotive-grade-linux-releases-open-source-sodev-reference-platform-for-software-defined-vehicles-and-welcomes-five-new-members)
- [AGL](https://www.automotivelinux.org/)

### Eclipse SDV
Eclipse SDV hosts open projects across embedded core software, Linux distributions, vehicle data abstraction, diagnostics, middleware and tooling.
- [Eclipse SDV projects](https://eclipsesdv.org/projects/)
- [Working group](https://projects.eclipse.org/working-group/eclipse-software-defined-vehicle)

### Eclipse S-CORE
S-CORE targets an open core stack for high-performance ECUs and multi-processor interoperability. Its 1.0 announcement (15 Dec 2026) is a major milestone; adopters still need to assess release scope, platform support, assurance and integration.
- [Project](https://projects.eclipse.org/projects/automotive.score)
- [S-CORE 1.0 announcement](https://eclipsesdv.org/news/automotive-industry-delivers-landmark-open-source-software-platform-with-eclipse-s-core-1-0/)
- [Source](https://github.com/eclipse-score)

### Eclipse Leda
Leda provides Linux-based SDV distribution recipes and build/integration infrastructure. It is an integration starting point, not a universal OS for every ECU.
- [Documentation](https://eclipse-leda.github.io/leda/docs/)
- [Distro](https://github.com/eclipse-leda/leda-distro)

### Eclipse OpenBSW
OpenBSW is a code-first embedded C++ BSW-style platform. Its project scope explicitly excludes AUTOSAR BSW and RTE. It is a non-AUTOSAR MCU software foundation, not evidence of AUTOSAR CP conformance.
- [Source](https://github.com/eclipse-openbsw/openbsw)
- [Project scope](https://projects.eclipse.org/proposals/eclipse-openbsw)

### AUTOSAR CAPI
CAPI is the AUTOSAR Common Adaptive Platform Implementation. The Adaptive specification defines architecture/APIs; CAPI supplies source implementation and generators. Verify partner access/IPR terms before describing it as unrestricted public open source.
- [CAPI](https://www.autosar.org/capi)
- [Source](https://github.com/AUTOSAR/capi)
- [Adaptive Platform terms](https://www.autosar.org/standards/adaptive-platform)

## 5. Deployment nodes

| Node | Candidate environments | Main concerns |
|---|---|---|
| Sensor/actuator | Bare metal, Zephyr, FreeRTOS, ThreadX | Memory, interrupt latency, power, secure boot |
| Classic ECU | AUTOSAR CP, vendor SDK, OpenBSW-style stack, RTOS | Determinism, diagnostics, memory, safety |
| Zonal | RTOS + Linux partition, Linux, selected S-CORE components | I/O, gateway security, time sync, isolation |
| Domain | Linux, Adaptive AP, S-CORE, hypervisor | Mixed criticality, IPC, accelerators |
| Central HPC | Linux, multiple guests, Adaptive AP | Scheduling, partitioning, lifecycle |
| Cockpit | AGL, embedded Linux, Android Automotive OS, QNX options | UX, boot, update, privacy |
| Cloud/fleet | Linux, containers, data services | Identity, privacy, fleet scale |

## 6. Selection workflow
1. Identify function, safety relevance and operating environment.
2. Determine compute class and peripheral needs.
3. Set timing, memory, power, boot and availability budgets.
4. Select OS/runtime and hardware abstraction.
5. Select BSW/platform services and middleware.
6. Define data/service contracts and network paths.
7. Assess license, maintenance and supplier support.
8. Verify safety, cybersecurity and freedom from interference.
9. Prototype and measure on target hardware.
10. Freeze a versioned bill of materials and evidence baseline.

## Sources
[AGL SoDeV](https://www.linuxfoundation.org/press/automotive-grade-linux-releases-open-source-sodev-reference-platform-for-software-defined-vehicles-and-welcomes-five-new-members) · [Eclipse SDV](https://eclipsesdv.org/) · [S-CORE](https://projects.eclipse.org/projects/automotive.score) · [Leda](https://eclipse-leda.github.io/leda/docs/) · [OpenBSW](https://github.com/eclipse-openbsw/openbsw) · [AUTOSAR Adaptive](https://www.autosar.org/standards/adaptive-platform)
