# OpenSDV Documentation

This is a curated guide to the software ecosystem around Software-Defined Vehicles, including automotive-specific standards/projects and reusable technologies from embedded, Linux, industrial, robotics and cloud ecosystems.

## Reading order
1. [Platform landscape](platform-landscape.md) — project families and comparison method.
2. [Operating systems and runtimes](os-and-runtime.md) — Linux, QNX, RTOS, hypervisors.
3. [BSW and ECU software](bsw-and-ecu-stack.md) — Classic AUTOSAR, Adaptive, OpenBSW, drivers and boot.
4. [Middleware and communication](middleware-and-communication.md) — buses, SOME/IP, DDS, Zenoh, uProtocol, IPC, diagnostics and APIs.
5. [Build and integration](build-and-integration.md) — Yocto, Buildroot, containers, CI, simulation, SBOM, OTA.
6. [Reference stack patterns](reference-stacks.md) — candidate MCU, zonal, domain, HPC and cockpit combinations.
7. [Licensing and maturity](licensing-and-maturity.md) — openness, access, maturity and project health.
8. [Catalogue schema](catalog-schema.md) — consistent future machine-readable records.

## Repository areas

| Directory | Intended scope |
|---|---|
| architecture/ | Vehicle compute, deployment and topology |
| platforms/ | OS, RTOS, hypervisor and integrated platform profiles |
| bsw/ | BSW, MCAL, HAL, drivers, bootloaders and ECU frameworks |
| middleware/ | IPC, service communication, pub/sub, vehicle APIs |
| hardware/ | MCU, MPU, SoC, board and accelerator profiles |
| domains/ | Vehicle domains and feature decomposition |
| ecus/ | ECU archetypes, interfaces and deployment |
| networks/ | CAN, LIN, Ethernet and protocol profiles |
| toolchains/ | Compilers, build systems, CI and static analysis |
| verification/ | Simulation, testing, SIL/HIL and evidence |
| security/ | Threat modelling, hardening, secure update and SBOM |
| research/ | Engineering problem patterns and evidence-backed research |
| templates/ | Reusable catalogue templates |

Roadmap directories are not complete datasets until reviewed records are added.

## Comparison vocabulary
- **Open source:** public license grants source-use rights under stated terms.
- **Source available:** source can be inspected but rights may be restricted.
- **Community-source:** source available to a defined partner/member class.
- **Free evaluation:** access may be free but not open source.
- **Commercial:** product access/support is contractually controlled.
- **Standard:** a specification, not an implementation.
- **Reference integration:** a curated combination, not automatically a production vehicle release.

Always verify exact version, license, supported hardware and status upstream.
