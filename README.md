# OpenSDV — Open Software-Defined Vehicle

### The open ecosystem map for vehicle software, from microcontroller to central compute.

<p align="center"><img src="assets/opensdv-open-ecosystem.svg" alt="OpenSDV open automotive software ecosystem" width="100%"></p>

**OpenSDV** is a vendor-neutral, evidence-led engineering reference for understanding, comparing and composing open-source and commercial software foundations of a Software-Defined Vehicle (SDV).

It covers the complete stack—not only AUTOSAR—including embedded Basic Software (BSW), Classic and Adaptive AUTOSAR ecosystems, open-source ECU frameworks, Linux distributions, real-time operating systems, hypervisors, middleware, vehicle APIs, diagnostics, build systems, simulation, cybersecurity, OTA and verification.

> **Mission:** map the best available software building blocks, explain where each fits, compare openness and maturity honestly, and show how heterogeneous stacks can work together.

OpenSDV is a research and architecture knowledge base. It is not itself an automotive OS, AUTOSAR implementation, production-ready vehicle platform, safety case or certification claim.

## Start here

| Need | Guide |
|---|---|
| Understand the ecosystem | [Platform landscape](docs/platform-landscape.md) |
| Compare Linux, QNX and RTOS | [Operating systems and runtimes](docs/os-and-runtime.md) |
| Compare Classic BSW, OpenBSW and ECU stacks | [BSW and ECU software](docs/bsw-and-ecu-stack.md) |
| Compare middleware, protocols and vehicle APIs | [Middleware and communication](docs/middleware-and-communication.md) |
| Build an integrated open stack | [Build and integration](docs/build-and-integration.md) |
| Explore candidate combinations | [Reference stacks](docs/reference-stacks.md) |
| Understand licenses and maturity | [Licensing and maturity](docs/licensing-and-maturity.md) |
| Add structured records | [Catalogue schema](docs/catalog-schema.md) |
| Navigate docs | [Documentation index](docs/README.md) |

## One vehicle, multiple software platforms

A modern vehicle is a heterogeneous distributed system:
- Small MCUs run bare-metal firmware or RTOS tasks for local sensors, actuators and power electronics.
- Real-time ECUs may use AUTOSAR Classic or vendor-specific embedded stacks.
- Domain and central computers may run Linux, an Adaptive AUTOSAR implementation, a commercial RTOS or a hypervisor with mixed OS guests.
- Cockpit systems commonly use Linux- or Android-based platforms.
- Zonal controllers combine real-time I/O, gateways, network management and compute.
- Cloud/fleet services support diagnostics, digital twins, data, software delivery and operations.

The right architecture is usually **multi-platform and multi-vendor**, connected through explicit interface, timing, security, deployment and lifecycle contracts.

<p align="center"><img src="assets/opensdv-compute-topologies.svg" alt="Distributed, domain, zonal and central compute topologies" width="100%"></p>

## Open-source and commercial ecosystem at a glance

| Layer | Open-source / community examples | Commercial or controlled alternatives | What to verify |
|---|---|---|---|
| SDV reference integration | AGL, AGL SoDeV, Eclipse Leda | OEM/Tier-1 bundles | Board support, release scope, lifecycle |
| High-performance ECU core | Eclipse S-CORE, Open Vehicle API (project maturity varies) | Adaptive AUTOSAR vendor stacks | Safety evidence, interfaces, OS/SoC support |
| AUTOSAR Adaptive | AUTOSAR CAPI community-source implementation | Commercial Adaptive implementations | Partner access, IPR, license and conformance |
| AUTOSAR Classic / MCU BSW | Arctic Core research lineage; AS (evaluation/study terms); OpenBSW as non-AUTOSAR alternative | Commercial Classic BSW and MCAL | Release/module coverage, MCAL, license, production evidence |
| Embedded OS / RTOS | Linux, Zephyr, FreeRTOS, Eclipse ThreadX, RTEMS | QNX, INTEGRITY, VxWorks | Timing, memory protection, certification scope |
| Linux build/distribution | Yocto/OpenEmbedded, Buildroot, AGL, Leda | Commercial BSP/support packages | BSP, LTS, update model, security response |
| Hypervisor | Xen, KVM, Jailhouse (fit varies) | QNX Hypervisor and commercial options | Isolation, DMA, interrupts, timing evidence |
| Vehicle data abstraction | COVESA VSS, Eclipse KUKSA, Open Vehicle API | OEM signal/service layers | Semantics, access control, variant governance |
| Middleware / IPC | uProtocol, Zenoh, iceoryx2, DDS implementations, D-Bus | Commercial middleware | Latency, QoS, discovery, security |
| SOME/IP | vsomeip ecosystem; Eclipse LIBERSOM proposal | Vendor SOME/IP stacks | Protocol coverage, license, OS support |
| Diagnostics | Open-source UDS/CAN tooling, Eclipse OpenSOVD | Commercial diagnostic stacks | Standard edition, transport, security |
| Build / test / SBOM | CMake, Meson, Bazel, QEMU, Renode, SPDX, CycloneDX | Commercial ALM, HIL and compliance tools | Reproducibility, target fidelity, tool qualification |

**Important:** open source does not imply AUTOSAR conformance, automotive qualification, safety certification, production readiness or support for a particular ECU.

## Layered SDV software architecture

<p align="center"><img src="assets/opensdv-layered-stack.svg" alt="Layered SDV software stack" width="100%"></p>

| Layer | Responsibilities | Typical technologies |
|---|---|---|
| Applications / features | Body, chassis, propulsion, EV, ADAS, cockpit, fleet | C/C++, Rust, Java, Kotlin, Python |
| Vehicle abstraction / APIs | Signals, events, commands, vehicle model | COVESA VSS, KUKSA, Open Vehicle API, uProtocol |
| Middleware / communication | IPC, RPC, pub/sub, discovery, transport | SOME/IP, DDS, Zenoh, iceoryx2, MQTT, gRPC |
| Platform services | Execution, logging, diagnostics, persistency, update | Adaptive services, S-CORE components, Linux services |
| ECU BSW / hardware abstraction | Communication, memory, I/O, drivers, watchdog, boot | AUTOSAR CP BSW/MCAL, OpenBSW, vendor SDKs |
| OS / runtime | Scheduling, memory protection, isolation | Linux, RTOS, QNX, INTEGRITY, VxWorks, hypervisors |
| Hardware | MCU, MPU, SoC, CPU/GPU/NPU, sensors, actuators | Embedded and automotive compute |
| Engineering lifecycle | Requirements, configuration, build, test, release | Open and commercial toolchains |

## AUTOSAR is a key ecosystem—not the entire architecture

### AUTOSAR Classic Platform (CP)
Designed for deeply embedded, statically configured real-time MCU ECUs. Concepts include application SWCs, RTE, BSW services, ECU abstraction, MCAL and OS integration. OpenSDV will compare commercial Classic BSW/RTE/MCAL offerings, public research implementations, and non-AUTOSAR alternatives. **Eclipse OpenBSW is an embedded C++ BSW-style alternative, not an AUTOSAR BSW/RTE implementation.**

### AUTOSAR Adaptive Platform (AP)
Targets high-performance compute and service-oriented applications through ARA APIs and functional clusters. OpenSDV tracks the Adaptive specification, CAPI source implementation and access terms, commercial implementations, and non-AUTOSAR Linux/middleware architectures. Similar functionality does not make a stack AUTOSAR Adaptive-conformant.

### Non-AUTOSAR does not mean non-automotive
Linux + middleware + vehicle API + independent safety supervision can be a valid architecture when engineered for its intended use. RTOS + vendor HAL + application framework can suit small ECUs. Evaluate timing, safety, cybersecurity, lifecycle and requirements—not labels.

## Open-source-first reference composition

<p align="center"><img src="assets/opensdv-open-reference-stack.svg" alt="Open-source-first SDV reference stack" width="100%"></p>

1. **MCU / edge ECU:** Zephyr, FreeRTOS, Eclipse ThreadX or vendor SDK; assess OpenBSW where its scope fits.
2. **Linux compute:** Yocto/OpenEmbedded; evaluate AGL, Eclipse Leda and AGL SoDeV as integration starting points.
3. **High-performance ECU:** evaluate Eclipse S-CORE, AUTOSAR Adaptive/CAPI and non-AUTOSAR Linux middleware as separate choices.
4. **Vehicle abstraction:** COVESA VSS and Eclipse KUKSA for common vehicle data modelling/brokering.
5. **Communication:** CAN/LIN/Ethernet at network level; SOME/IP, DDS, Zenoh, uProtocol or IPC at the appropriate software layer.
6. **Virtualisation:** Xen/KVM and commercial alternatives, assessed against target hardware and isolation requirements.
7. **Engineering:** reproducible builds, CI, automated tests, SBOM/license inventory, signed releases and controlled OTA.

This is a candidate toolbox—not a validated bill of materials or certified combination.

## Repository structure

```text
OpenSDV/
├── README.md
├── assets/                 # Source-controlled architecture illustrations
├── docs/                   # Research guides and engineering methods
├── architecture/           # Planned topology and deployment models
├── platforms/              # Planned OS, RTOS and hypervisor profiles
├── bsw/                    # Planned BSW, HAL, MCAL and ECU frameworks
├── middleware/             # Planned IPC, RPC, pub/sub and vehicle APIs
├── hardware/               # Planned MCU, MPU, SoC and board profiles
├── domains/                 # Planned vehicle domain and feature catalogues
├── ecus/                    # Planned ECU archetypes and deployment profiles
├── networks/                # Planned network/protocol profiles
├── toolchains/              # Planned compiler, build, CI and analysis records
├── verification/            # Planned simulation, testing, SIL/HIL evidence
├── security/                # Planned threat, hardening, update and SBOM content
├── research/                # Planned source-backed engineering research
└── templates/               # Planned machine-readable catalogue templates
```

Areas described as planned are not yet implemented datasets. They will be populated with reviewed, source-backed records.

## Research quality rules

1. Link official upstream source, documentation and exact repository.
2. Record license at component and dependency level; never infer it.
3. Separate standard/specification, implementation, SDK, reference integration and commercial product.
4. Record project status, release, maintenance, supported architectures and OSes.
5. Distinguish automotive use, automotive intent and demonstrated automotive qualification.
6. Make safety/security claims only with scope-specific evidence.
7. State limitations, proprietary dependencies and integration work.
8. Revalidate releases, links and license details periodically.
9. Do not publish confidential OEM/Tier-1 material or restricted standards text.
10. Prefer reproducible evidence and reviewable source diagrams.

## Project status
**Status: architecture knowledge base and ecosystem research foundation.** The README and documentation describe the landscape and planned catalogue. They do not claim that OpenSDV already integrates, builds, validates or certifies the listed technologies.

## License
The repository does not currently declare a single license for all content. Do not assume that third-party projects, standards, trademarks, diagrams or referenced material share one license. Each source retains its own terms. A repository-wide license decision should be made explicitly before accepting external contributions or promising reuse.

**OpenSDV — Open Software-Defined Vehicle**  
*Understand every stack. Compare every layer. Compose the open vehicle software ecosystem.*


## AI-assisted engineering team

This repository includes a governed AI engineering operating system covering role-based agent delegation, requirements, architecture, implementation, verification, risk review and release preparation.

- [Agent instructions](AGENTS.md)
- [OpenCode configuration](opencode.jsonc)
- [AI engineering team and delivery system](docs/engineering/AI-ENGINEERING-TEAM.md)
- [Agent roster](.opencode/agents/README.md)
- [Reusable skills catalogue](.agents/skills/README.md)

Agent profiles are local workflow definitions, not autonomous GitHub workers. Human review and release approval remain mandatory.
