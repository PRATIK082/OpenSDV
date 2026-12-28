# Middleware, Protocols and Vehicle APIs

## 1. Separate the layers
Physical/network layers connect ECUs. Protocols move signals, messages, services and diagnostics. Middleware provides IPC, discovery, pub/sub and RPC. Vehicle abstraction maps implementation-specific signals to stable vehicle semantics. Model formats and inference runtimes are not vehicle communication protocols.

## 2. Network and application communication

| Technology | Role | Typical use | Notes |
|---|---|---|---|
| CAN / CAN FD / CAN XL | Vehicle network | ECU signals/status/commands | Select by bandwidth, latency and payload |
| LIN | Low-cost subnetwork | Body devices/actuators | Not high-bandwidth sensor backbone |
| Automotive Ethernet | Network | Cameras, HPC, gateways, diagnostics | Topology, QoS, time sync, VLAN and security matter |
| TSN | Ethernet timing/QoS family | Time-aware traffic | Exact IEEE profile and switch support matter |
| SOME/IP | Automotive service-oriented protocol/middleware | Discovery, methods, events, fields | Verify profile and implementation |
| DDS | Data-centric middleware | Pub/sub, robotics and vehicle data | QoS, discovery and resource limits |
| MQTT | Messaging | Vehicle-cloud telemetry | Broker-based; not deterministic control bus |
| gRPC / HTTP | RPC/web APIs | Backend and service communication | Not inherently hard real-time ECU communication |
| UDS | Diagnostic application protocol | ECU diagnostics/programming | Transport binding is separate |
| DoIP | Diagnostic transport over IP | Tester-to-vehicle/ECU | Not a replacement for UDS services |
| XCP | Measurement/calibration | Development/calibration | Production access is programme-specific |
| V2X | External communication | Vehicle/infrastructure/road users | Regional profiles and regulation vary |

## 3. Middleware and open projects

| Project | Provides | Candidate fit | Cautions |
|---|---|---|---|
| Eclipse uProtocol | Transport-agnostic layered communication abstractions and SDKs | Services across ECU, vehicle, mobile, cloud | Still select and validate transports |
| Eclipse Zenoh | Pub/sub, query and data-centric communication | Edge, robotics, distributed compute | Benchmark target latency/resource/security |
| Eclipse iceoryx2 | Shared-memory zero-copy IPC | High-bandwidth local process communication | Classic iceoryx is in maintenance; evaluate iceoryx2 for new work |
| DDS implementations | Data-centric pub/sub | ROS 2 and distributed data exchange | QoS, discovery, security, memory |
| vsomeip | SOME/IP implementation | Automotive Ethernet services | Verify release, license, feature and OS support |
| Eclipse LIBERSOM | Proposed standalone SOME/IP stack | Potential cross-platform implementation | Check project maturity and availability before selection |
| D-Bus | Linux IPC/service bus | Linux system services | Not usually high-rate sensor backbone |
| ROS 2 | Robotics middleware/development ecosystem, commonly DDS-based | Autonomy R&D and simulation | Production deployment needs separate assurance |
| Eclipse Open Vehicle API | Vehicle abstraction API/runtime tooling | Signal/event interfaces and vehicle-independent functions | Check project status and production maturity |
| Eclipse KUKSA | Vehicle data abstraction/orchestration; VSS integration | Vehicle signal broker and application access | Define write permissions and variant semantics |
| COVESA VSS | Hierarchical vehicle signal model | Common signal naming/semantics | Data model, not transport |
| Eclipse Velocitas | Containerised vehicle app toolchain | App templates, SDK and CI | Developer tooling, not ECU BSW |

References: [uProtocol](https://uprotocol.org/) · [Zenoh](https://zenoh.io/) · [iceoryx2](https://github.com/eclipse-iceoryx/iceoryx2) · [ROS 2 middleware](https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Different-Middleware-Vendors.html) · [KUKSA](https://projects.eclipse.org/projects/automotive.kuksa) · [COVESA VSS](https://github.com/COVESA/vehicle_signal_specification) · [Open Vehicle API](https://projects.eclipse.org/projects/automotive.openvehicle-api) · [Velocitas](https://eclipse.dev/velocitas/) · [OpenSOVD](https://projects.eclipse.org/projects/automotive.opensovd).

## 4. Example layered path
Sensor ECU → CAN FD/Ethernet → gateway → normalised signal → KUKSA/VSS-style abstraction → application service → DDS/uProtocol/SOME-IP/IPC as selected → authorised vehicle function.

A model may consume a typed feature vector derived from vehicle signals; that does not mean the model itself speaks CAN or SOME/IP.

## 5. Choosing middleware
Define data model; topology; latency/jitter/deadline; payload/rate/burst; ordering/loss/freshness/back-pressure; discovery; security; OS/hardware support; lifecycle/versioning; and safety evidence.

## 6. Interoperability rules
- Keep versioned typed interfaces independent of middleware internals.
- Define units, range, validity, timestamp, quality and stale-data semantics.
- Define ownership and access control for read/write.
- Never expose raw actuator commands to untrusted applications.
- Test mixed-version clients, discovery, network loss and restart.
- Benchmark on target hardware.
- Keep transport, middleware and data-model decisions separate.
