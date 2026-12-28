# OpenSDV Reference Stack Patterns

These patterns show candidate compositions. They are not tested integrations or production recommendations. Pin versions, build, test on target hardware and publish evidence before claiming interoperability.

## 1. MCU / actuator ECU
- MCU vendor startup, HAL and drivers.
- Zephyr, FreeRTOS, ThreadX or bare metal.
- Optional Eclipse OpenBSW libraries for lifecycle, CAN/DoCAN/UDS/logging where scope fits.
- Local diagnostics, watchdog, bootloader and secure update.
- CAN/CAN FD or LIN.
- CMake/vendor build and unit tests.

Check MCU support, memory, interrupt latency, MCAL/HAL license, safety evidence and recovery.

## 2. AUTOSAR Classic ECU
- MCU and vendor-supported MCAL.
- Commercial Classic BSW/RTE and configuration/code-generation tools, or research implementation for learning.
- Application SWCs, RTE, BSW communication/diagnostic/memory stacks.
- OS, watchdog and safety mechanisms.
- CAN/LIN/Ethernet as required.

Check AUTOSAR release, module coverage, generator compatibility, MCAL, conformance, license and supplier support. OpenBSW is not an AUTOSAR CP BSW/RTE implementation.

## 3. Zonal controller
- MCU/MPU or heterogeneous SoC.
- RTOS for time-sensitive I/O and Linux for gateway/compute services where suitable.
- Automotive Ethernet backbone plus CAN/LIN edge networks.
- Gateway, time sync and vehicle data contracts.
- IPC between partitions/processes; selected SOME/IP, DDS or uProtocol paths.
- Secure boot, diagnostics, update and health monitoring.

Check pin-level I/O timing, gateway security, partitioning, network availability, power modes and fault containment.

## 4. Domain / high-performance ECU
**Open-source-first candidate:** Yocto/Linux base; evaluate S-CORE components; select IPC/middleware from Zenoh, DDS, iceoryx2, uProtocol; VSS/KUKSA or governed vehicle abstraction; containers for non-critical apps where justified.

**Adaptive AUTOSAR candidate:** commercial Adaptive implementation or CAPI where access/terms permit; POSIX OS per implementation requirements; ARA functional clusters; vehicle services and Classic interoperability.

Check release scope, target support, assurance, API compatibility, resource isolation and license/access conditions.

## 5. Cockpit / IVI
AGL, embedded Linux or Android Automotive OS; GPU/display/audio stack; vehicle signal abstraction; SOME/IP, gRPC, D-Bus or other service interfaces; process/container isolation; secure boot, signed updates, privacy and app lifecycle.

Check drivers, boot time, HMI latency, service dependencies and update strategy.

## 6. Central HPC / mixed-OS
Automotive SoC with virtualization; Xen/KVM or commercial hypervisor where justified; Linux for general compute; RTOS/safety-oriented OS partition for selected functions; GPU/NPU stack; controlled resource allocation; vehicle data plane; independent supervision; OTA and diagnostics.

Check CPU/memory/DMA/interrupt/cache interference, GPU scheduling, watchdog, reset containment, thermal transitions and security.

## 7. Robotics / autonomy research
Linux + ROS 2; DDS or Zenoh; Gazebo/CARLA; vehicle/robot signal abstraction; containerized perception/planning; explicit gateway to vehicle networks.

ROS 2 is not automatically a production automotive safety architecture. Do not bridge unrestricted ROS topics to actuator control.

## 8. Cloud / fleet
Vehicle gateway; TLS-protected HTTPS/MQTT/gRPC; optional uProtocol abstraction; VSS-aligned data; identity/certificates/access control/privacy; backend ingestion, observability, OTA and model registry.

Check offline behaviour, regional rules, certificate lifecycle, command authorization and audit.

## 9. Selection matrix

| Requirement | Candidate direction | Do not assume |
|---|---|---|
| Hard real-time MCU | MCU + RTOS/bare metal + verified drivers | Linux always suffices |
| AUTOSAR CP | Classic BSW/RTE/MCAL supplier stack | Any open BSW is AUTOSAR-compatible |
| Open MCU foundation | Zephyr/FreeRTOS/ThreadX + libraries | RTOS supplies full BSW |
| SDV Linux integration | AGL / SoDeV / Leda / Yocto | Every image supports every SoC |
| HPC core | S-CORE evaluation | S-CORE is drop-in OEM-ready |
| Adaptive architecture | CAPI or commercial AP | CAPI is unrestricted public source |
| Vehicle abstraction | VSS + KUKSA / Open Vehicle API | Signal model grants safe write access |
| High-bandwidth IPC | iceoryx2 / DDS / Zenoh | Zero-copy removes timing constraints |
| Robotics R&D | ROS 2 + simulator | Research middleware is production-qualified |

## 10. Evidence for a credible reference stack
Publish target hardware/board revision; OS/runtime and exact version; source repositories and commit pins; license inventory; build instructions/toolchains; configuration/deployment; interface/network contracts; unit/integration/SIL/HIL/target test results; CPU/RAM/flash/latency/power/thermal measurements; limitations and assurance scope.

A diagram without a reproducible manifest is a conceptual reference, not a validated reference platform.
