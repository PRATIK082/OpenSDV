# Build, Integration and Engineering Toolchain

## 1. Reproducible platform engineering
A stack is useful only when it can be built, tested, versioned, integrated and updated reproducibly. Treat the engineering toolchain as an architecture layer.

## 2. Build systems and distribution assembly

| Tool | Role | Typical fit | Notes |
|---|---|---|---|
| Yocto / OpenEmbedded | Build custom Linux distributions | Automotive Linux, gateways, domain/HPC | Image recipes, BSP and package integration |
| Eclipse Leda | SDV Linux image recipes/integration | SDV component integration and quickstarts | Yocto/OpenEmbedded ecosystem |
| AGL UCB / SoDeV | Automotive Linux and reference integration | Cockpit and broader SDV platform exploration | Check release/board support |
| Buildroot | Small embedded Linux image builder | Constrained gateway and custom MPU | Simpler workflow; package/update trade-offs |
| CMake | Cross-platform build generation | C/C++ applications/libraries | Toolchain files and cross-compilation profiles |
| Meson / Ninja | Build system | C/C++ middleware/libraries | Dependency and cross-file configuration |
| Bazel | Hermetic/reproducible build patterns | Large multi-language codebases | Platform/toolchain integration needed |
| Cargo | Rust build/package manager | Rust middleware and embedded apps | Target toolchain/dependency governance |
| west | Zephyr workspace/project tooling | Zephyr MCU projects | Pin manifests and modules |

References: [Yocto](https://www.yoctoproject.org/) · [Leda](https://eclipse-leda.github.io/leda/docs/) · [AGL](https://www.automotivelinux.org/) · [Buildroot](https://buildroot.org/) · [CMake](https://cmake.org/) · [Bazel](https://bazel.build/) · [west](https://docs.zephyrproject.org/latest/develop/west/index.html).

## 3. Virtualisation and developer environments
QEMU for CPU/system emulation; Renode for MCU/SoC simulation; Docker/Podman for development/service packaging; Dev Containers for reproducible environments; Xen/KVM for virtualization experiments and selected deployments; GitHub Actions/Jenkins/GitLab CI for automation.

A container is not a safety partition. A VM is not automatically freedom-from-interference evidence. Emulation does not replace target-hardware timing/electrical validation.

## 4. Simulation and test ecosystem

| Tool | Potential use | Limitation |
|---|---|---|
| QEMU | CPU/system emulation, Linux integration tests | Device model/timing fidelity varies |
| Renode | MCU/SoC simulation and automated tests | Peripheral models need validation |
| CARLA | Autonomous-driving scenario simulation | Vehicle/sensor fidelity assumptions |
| Gazebo | Robotics and sensor/actuator simulation | Vehicle model and production integration are separate |
| ROS 2 | Robotics nodes and integration | Not itself an automotive safety case |
| pytest / GoogleTest | Unit/component tests | Target coverage depends on configuration |
| Ceedling / Unity / CMock | Embedded C unit testing | Toolchain and target integration required |
| gcov / lcov / LLVM coverage | Code coverage | Coverage does not prove correctness/safety |
| clang-tidy / Cppcheck | Static analysis | Rules and false positives require review |

## 5. CI/CD and software supply chain
Record source revision and dependency manifests; compiler/linker/build tools/container digest; build flags/generated config/target profile; SPDX or CycloneDX SBOM; license/vulnerability scan; test and coverage reports; binary/image hashes; signing and release provenance; reproducibility results and exceptions.

## 6. Security and update lifecycle
Secure boot and verified startup; signed images/packages/models; key provisioning and rotation; OTA campaign planning; compatibility checks; A/B/recovery where appropriate; power-loss and partial-update tests; anti-rollback; diagnostics authorization; vulnerability response; privacy and retention.

## 7. Open-source-first baseline
Git and reviewable releases; Yocto for embedded Linux; Zephyr/FreeRTOS for selected MCU targets; CMake/Ninja and language-native tools; QEMU/Renode for early virtual tests; unit/integration frameworks; CI and reproducible build containers; SBOM/license inventory; static analysis and security review; HIL before vehicle deployment claims.

This is a candidate baseline, not a universal mandate.
