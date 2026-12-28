# Licensing, Openness and Project Maturity

## 1. Access categories

| Category | Meaning | Record |
|---|---|---|
| Open source | Public license grants source-use rights | SPDX ID, license file, notices |
| Source available / restricted | Source inspectable but use/redistribution restricted | Contract and permitted uses |
| Community-source / membership-gated | Source for defined partner/member class | Eligibility, access and contribution terms |
| Free evaluation | Free trial/study under conditions | Scope, duration, commercial restriction |
| Commercial proprietary | Contract-controlled product | License metric, runtime/development rights, support |
| Standard/specification | Defines interfaces/requirements, not executable software | IPR, edition, implementation rights |
| Mixed-license ecosystem | Different components/dependencies have different terms | Per-component/transitive inventory |

## 2. Examples requiring careful wording
- Linux kernel: GPL-2.0-only; user-space packages have varied licenses.
- Yocto/OpenEmbedded: build framework and metadata; images contain components with varied licenses.
- Zephyr: Apache-2.0.
- FreeRTOS kernel: MIT; libraries/vendor integrations may differ.
- Eclipse ThreadX: MIT project components; inspect exact package notices.
- Eclipse OpenBSW: Apache-2.0; explicitly not AUTOSAR BSW/RTE.
- Eclipse S-CORE: announced under Apache-2.0; inspect exact release repositories/notices.
- AUTOSAR specifications: protected by AUTOSAR IPR/terms; downloads are not a blanket commercial exploitation grant.
- AUTOSAR CAPI: community-source; check partner access and current terms before calling unrestricted public open source.
- QNX, INTEGRITY, VxWorks: commercial proprietary OSes even if vendors publish open demos/tools.
- Android Automotive OS: AOSP base open source; services/integrations may be proprietary or separately licensed.

Always inspect the exact version and files before distribution or commercial use.

## 3. OpenSDV maturity rubric

| Level | Description | Evidence |
|---|---|---|
| M0 | Concept/proposal | Scope and design notes |
| M1 | Prototype | Build/demo, limited support and known gaps |
| M2 | Active project | Releases, tests, issue/PR activity, contributor process |
| M3 | Reusable component | Stable APIs, versioning, docs and integration examples |
| M4 | Production adoption evidence | Public evidence, support policy and incident process |
| M5 | Assured product for defined scope | Reports/certificates, safety manual, assumptions and target scope |

This is an OpenSDV comparison rubric, not an industry certification scale.

## 4. Project health checklist
Latest release/cadence; governance/maintainers; contributor diversity; issue/PR response; security policy; CI/tests; supported OS/CPU/boards/compiler; API/ABI compatibility; documentation; license clarity; LTS/EOL; public adoption evidence.

## 5. Safety/certification wording
Never use “automotive grade”, “ASIL ready”, “safety certified” or “production ready” without exact evidence and scope. Record component/version, standard/edition, assessment source, certified lifecycle/component scope, supported hardware/toolchain, safety manual, integration assumptions and exclusions.

A certified RTOS does not certify an application, ECU, SoC, hypervisor or vehicle system.

## 6. Repository policy
Do not copy third-party source unless provenance/license verified. Link upstream and preserve trademarks. Track per-component license metadata. Use SBOMs for future executable integrations. Mark membership-gated implementations. Re-check license/status before recommendations. Do not publish standards text or confidential OEM material.

## 7. References
[OSI licenses](https://opensource.org/licenses) · [SPDX](https://spdx.dev/) · [CycloneDX](https://cyclonedx.org/) · [AUTOSAR Adaptive terms](https://www.autosar.org/standards/adaptive-platform) · [Eclipse governance](https://www.eclipse.org/projects/)
