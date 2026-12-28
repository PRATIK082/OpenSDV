# OpenSDV Catalogue Record Schema

Use a consistent record for every OS, RTOS, BSW framework, middleware project, protocol implementation, toolchain and reference integration.

## 1. Required fields

| Field | Description | Example |
|---|---|---|
| id | Stable OpenSDV identifier | os.zephyr |
| name | Project/product name | Zephyr Project |
| category | OS, RTOS, BSW, middleware, build, simulator, standard | rtos |
| upstream_url | Official source/docs | https://www.zephyrproject.org/ |
| license_status | Open-source, community-source, commercial, mixed, unknown | open-source |
| license_expression | SPDX ID/expression or unknown | Apache-2.0 |
| implementation_type | Standard, implementation, SDK, reference integration, product | implementation |
| maturity | OpenSDV M0–M5 | M3 |
| platforms | OS, CPU, MCU/SoC, board | ARM Cortex-M; RISC-V |
| vehicle_placement | MCU, zonal, domain, HPC, cockpit, cloud | MCU |
| capabilities | Functions/modules | scheduler; drivers; networking |
| limitations | Gaps and exclusions | not AUTOSAR BSW |
| evidence | Source links, release, tests | official docs; release tag |
| last_reviewed | ISO date | 2026-12-28 |

## 2. Optional fields
upstream_repository; latest_reviewed_release; release_date; governance; maintainers; security_policy; support_lifecycle; compiler_toolchain; build_system; runtime_dependencies; safety_evidence; cybersecurity_evidence; qualification_scope; commercial_support; access_requirements; redistribution_notes; interfaces; protocols; integration_examples; resource_measurements; latency_budget; memory_footprint; related_projects; alternatives.

## 3. Controlled vocabularies
License status: open-source, source-available, community-source, free-evaluation, commercial, mixed, unknown.

Implementation type: standard, specification, implementation, sdk, framework, reference-integration, commercial-product, research-prototype.

Maturity: M0–M5 as defined in [licensing-and-maturity.md](licensing-and-maturity.md).

Placement: sensor, actuator, mcu-ecu, zonal, domain, central-hpc, cockpit, gateway, cloud, cross-platform.

## 4. Example YAML

```yaml
id: bsw.eclipse-openbsw
name: Eclipse OpenBSW
category: bsw-framework
upstream_url: https://github.com/eclipse-openbsw/openbsw
license_status: open-source
license_expression: Apache-2.0
implementation_type: implementation
maturity: M3
platforms:
  - POSIX
  - NXP S32K148 example platform
vehicle_placement:
  - mcu-ecu
capabilities:
  - lifecycle
  - CAN
  - DoCAN
  - UDS
  - OS abstraction
limitations:
  - Not an AUTOSAR BSW implementation
  - Does not provide AUTOSAR RTE
evidence:
  - https://projects.eclipse.org/proposals/eclipse-openbsw
last_reviewed: 2026-12-28
```

Illustrative only: verify current release, license files and supported hardware before production or procurement decisions.

## 5. Evidence quality
Prefer official source/license; official docs/release notes; foundation governance/security policy; vendor documentation; standards publisher; reproducible independent evidence; secondary articles as discovery only.

Every entry should distinguish fact, vendor claim, community claim, engineering inference and unknown.
