# Operating Systems, RTOS and Hypervisors

## 1. Do not treat OS choices as interchangeable
Linux, QNX, INTEGRITY, VxWorks, Zephyr and FreeRTOS differ in kernel design, license, scheduling, driver ecosystem, safety evidence and deployment assumptions. Select by workload and assurance need.

## 2. OS landscape

| OS / runtime | Openness | Typical strengths / placement | Important caveats |
|---|---|---|---|
| Linux kernel | GPL-2.0-only kernel; user space mixed | Processes, networking, containers, tools; cockpit, gateway, domain/HPC | Not automatically hard real-time or safety-certified |
| Automotive Grade Linux | Open-source Linux-based integration | Cockpit, connected vehicle, SDV reference platform | Check board support and release scope |
| Yocto/OpenEmbedded | Open-source build framework; image components mixed | Custom embedded Linux images | Build system, not an OS distribution |
| Buildroot | Open-source build system | Small embedded Linux images | Different package/update model from Yocto |
| Android / Android Automotive OS | AOSP base open source; some services proprietary/separate | Cockpit and application ecosystem | AAOS is not Android Auto; service licensing differs |
| Zephyr | Apache-2.0 | Modular RTOS, MCU and edge nodes | Automotive assurance is target/use-case-specific |
| FreeRTOS | MIT kernel; libraries/vendor components may differ | MCU and embedded controllers | Kernel alone is not full BSW or safety case |
| Eclipse ThreadX | MIT project components; inspect package notices | RTOS, TCP/IP, filesystem, USB, GUI | Verify version and certification artefacts |
| RTEMS | BSD-2-Clause | Aerospace/industrial real-time systems | Automotive integration and evidence remain programme-specific |
| QNX Neutrino | Commercial proprietary | Microkernel, automotive ecosystem, safety-oriented partitions | Not open source; free demos do not change OS license |
| INTEGRITY | Commercial proprietary | Separation kernel / safety-oriented compute | Product/version/scope-specific certification evidence |
| VxWorks | Commercial proprietary | Embedded, aerospace and industrial RTOS | Proprietary licensing and target-specific assurance |
| Bare metal | No OS | Small MCU functions | Project must provide scheduling, services and update mechanisms |

Official references: [Linux](https://www.kernel.org/) · [Yocto](https://www.yoctoproject.org/) · [Buildroot](https://buildroot.org/) · [Zephyr](https://www.zephyrproject.org/) · [FreeRTOS](https://www.freertos.org/) · [ThreadX](https://threadx.io/) · [RTEMS](https://www.rtems.org/) · [QNX](https://blackberry.qnx.com/) · [INTEGRITY](https://www.ghs.com/products/rtos/integrity.html) · [VxWorks](https://www.windriver.com/products/vxworks)

## 3. Linux architecture patterns
- Yocto/OpenEmbedded custom distro with kernel, BSP, services and image composition.
- AGL UCB for automotive cockpit/connected vehicle components.
- Eclipse Leda for SDV image recipes and integration.
- AGL SoDeV for a broader reference composition with containers, virtualization and RTOS elements.
- Android Automotive OS for cockpit use cases where ecosystem/service constraints fit.
- General embedded Debian/Ubuntu-derived systems for prototyping and selected deployments.

Linux is not automatically deterministic enough for every hard real-time loop. Keep strict control loops on appropriate MCU/RTOS or engineered real-time partition where needed. PREEMPT_RT can improve latency but does not prove worst-case timing or functional-safety suitability.

## 4. RTOS comparison dimensions
Scheduling and interrupt latency; SMP; MPU/MMU; safety evidence and edition; driver/BSP coverage; networking/diagnostics/filesystem/update; compiler/debug/trace; boot and memory footprint; power/thermal; license and maintenance.

## 5. Hypervisor and mixed-OS patterns
A compute unit may host Linux for general apps, RTOS or safety-oriented OS for selected real-time functions, cockpit OS for HMI, and separate security/diagnostic partitions. Open options include Xen, KVM and Jailhouse; commercial options include QNX Hypervisor and others.

A hypervisor alone does not prove freedom from interference. Assess CPU scheduling, memory, DMA, interrupts, devices, caches, interconnect, boot chain, reset and assurance evidence.

## 6. Quick starting shortlist

| Workload | Candidates to investigate |
|---|---|
| Small MCU | Zephyr, FreeRTOS, ThreadX, vendor SDK, bare metal |
| Real-time ECU | AUTOSAR Classic supplier stack; OpenBSW/RTOS for non-AUTOSAR design |
| Embedded Linux gateway | Yocto, Buildroot, Leda components |
| Cockpit | AGL, Android Automotive OS, embedded Linux, QNX |
| High-performance ECU | Linux + S-CORE evaluation, Adaptive AP/CAPI evaluation, commercial RTOS |
| Mixed-criticality HPC | Hypervisor and isolated guests with justified partitioning |
| Research | Linux, QEMU, Renode, ROS 2, containers |

This is an initial shortlist, not a certification recommendation.
