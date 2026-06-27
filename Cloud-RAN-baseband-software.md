# Ericsson Korea Cloud RAN C/C++ Software Engineer - 200 Interview Questions & Suggested Answers

> Candidate: Tuan Le Anh  
> Target role: C/C++ Software Engineer, Cloud RAN baseband software, Ericsson Korea, Seoul  
> Focus areas: modern C/C++, Cloud RAN, 5G NR baseband, L2/MAC scheduler, O-RAN, traces/KPIs/logs, real-time performance, AI/ML for RAN, global R&D collaboration.

## How To Use

- Practice answering in English. Most answers should be 60-120 seconds.
- Use your real project examples: GigaLane AI-ready Private 5G/O-RAN platform, Picocom PC805 O-RU, OpenAirInterface, Open5GS, PTP/SyncE, eCPRI, Keysight/QXDM, AI-RAN telemetry, HanWool POTN/PTP, Kyung Hee resource allocation research.
- If you do not know Ericsson internal implementation details, answer with sound engineering principles and explain how you would investigate.
- For C/C++ questions, emphasize what you have implemented, debugged, integrated, or optimized, and be honest where your experience is stronger in integration/system analysis than pure product code ownership.

---

## 1. Motivation, Role Fit, And Career Story

### 1. Tell us about yourself.

**Suggested answer:**  
I am a senior telecom R&D engineer with experience across 5G NR, O-RAN, RF/PHY validation, Linux system software, and AI-RAN research. Recently at GigaLane, I worked on private 5G and O-RAN platforms integrating NR-UE, CU/DU, 5G Core, commercial O-RU, PTP timing, eCPRI fronthaul, and AI telemetry. Before that, I worked on POTN/OTN control plane, PTP synchronization, NETCONF/YANG, and transport network software. My PhD and postdoctoral research focused on wireless resource allocation and LTE/5G systems. This background matches Cloud RAN because the role needs both software engineering and deep radio system understanding.

### 2. Why are you interested in Ericsson Korea?

**Suggested answer:**  
Ericsson is one of the leading global RAN vendors, and its Cloud RAN work has direct impact on large operator networks. I am interested because the role combines modern C/C++ baseband software, 5G system performance, L2/scheduler features, and global R&D collaboration. My current experience in O-RAN, PHY/MAC analysis, PTP/eCPRI, and AI-RAN telemetry is closely aligned, and I want to contribute to production-grade Cloud RAN software at global scale.

### 3. Why do you want this Cloud RAN role specifically?

**Suggested answer:**  
Cloud RAN is a natural next step for me because it combines radio knowledge, Linux/COTS performance tuning, software architecture, and system-level optimization. My recent work involved OAI CU/DU, O-RU integration, deterministic execution, CPU isolation, NUMA, hugepages, DPDK, and cross-layer KPI debugging. I want to move deeper into product-level baseband software and L2/scheduler feature development.

### 4. What makes you a strong candidate for this position?

**Suggested answer:**  
I bring a combination of 5G/O-RAN domain knowledge, C/C++/Linux software experience, system integration, and performance debugging. I understand PHY/MAC behavior, O-RAN Split 7.2x, eCPRI, PTP/SyncE, OpenAirInterface, Open5GS, RF measurement, and AI-based telemetry analysis. This allows me to investigate issues across software, radio, timing, and network layers, which is important for Cloud RAN.

### 5. Which part of the job description matches your experience best?

**Suggested answer:**  
The strongest matches are Cloud RAN system performance, 5G/O-RAN integration, PHY/MAC analysis, traces/KPI debugging, and AI/ML for operational efficiency. My work at GigaLane involved end-to-end private 5G integration, O-RU validation, OAI/Open5GS customization, scheduler metric exposure, and AI-RAN telemetry using E2 KPM and O1 interfaces.

### 6. Which part of the role is the biggest growth area for you?

**Suggested answer:**  
The biggest growth area is deeper ownership of product-level C/C++ baseband feature development inside Ericsson's Cloud RAN architecture. I have strong system integration, PHY/MAC analysis, and C/C++ telecom software experience, but Ericsson's internal architecture and coding practices will be new. I would close that gap by reading the design and code carefully, starting with well-scoped tasks, and learning from senior engineers through code review.

### 7. Why should Ericsson hire you instead of a pure C++ software engineer?

**Suggested answer:**  
A pure C++ engineer may be strong in implementation, but Cloud RAN also requires radio system understanding. I can combine C/C++/Linux skills with 5G NR PHY/MAC, O-RAN fronthaul, timing, RF validation, and KPI analysis. That helps during design and debugging because many Cloud RAN issues are cross-layer, not only software bugs.

### 8. Why should Ericsson hire you instead of a pure telecom researcher?

**Suggested answer:**  
I have a research background, but I also have practical experience with real systems: OAI, Open5GS, commercial O-RUs, Picocom PC805, PTP/SyncE, eCPRI, Linux daemons, NETCONF/YANG, and test automation. I can read specifications and design algorithms, but I can also bring up systems, debug logs, analyze KPIs, and work with code.

### 9. What are your top three technical strengths?

**Suggested answer:**  
My top three strengths are cross-layer RAN debugging, 5G/O-RAN system integration, and performance-oriented Linux telecom software. I can analyze problems from RF and PHY to MAC scheduling, fronthaul timing, core signaling, and Linux execution behavior. I also bring AI/ML experience for telemetry and anomaly detection.

### 10. What would you contribute in your first three months?

**Suggested answer:**  
First, I would learn Ericsson's Cloud RAN architecture, coding standards, build system, test environment, and KPI framework. Second, I would contribute to well-scoped bug fixes or feature gaps, especially around logs, KPIs, integration, or L2 behavior. Third, I would help improve debugging and automation based on my O-RAN, OAI/Open5GS, PTP, and telemetry experience.

---

## 2. C/C++ Programming And Software Engineering

### 11. Describe your C/C++ experience.

**Suggested answer:**  
I have used C and C++ in telecom and Linux-based systems, including O-RAN/O-RU integration, OpenAirInterface code study and customization, POTN/OTN protocol software, Linux daemons, IPC, sockets, and PTP-related modules. My strongest C/C++ experience is in telecom system software, protocol behavior, debugging, integration, and performance-sensitive environments.

### 12. How much of your recent work was C/C++ versus Python?

**Suggested answer:**  
Python was used heavily for automation, telemetry processing, ML pipelines, and test scripts. C/C++ was used or analyzed in system software areas such as OAI PHY/MAC, O-RU vendor stacks, Linux daemons, protocol modules, and transport/PTP software. For this role, I would position myself as a telecom software engineer with both C/C++ system experience and strong Python automation capability.

### 13. What C/C++ modules have you worked on?

**Suggested answer:**  
Examples include Linux daemon utilities, OAM/CLI tools, protocol-related modules, PTP/timing-related components, socket/IPC modules, and customization or analysis of OAI NR-UE, PHY, MAC, CU/DU behavior. In O-RU projects, I also worked around vendor stack integration for CU-plane, Low-PHY, and OAM components.

### 14. What modern C++ features are you comfortable with?

**Suggested answer:**  
I am comfortable with C++11/14 concepts such as RAII, smart pointers, move semantics, lambda functions, standard containers, threads, atomics, and chrono. In telecom systems, I still use these carefully because deterministic behavior, memory allocation, and performance are important. I prefer simple, maintainable C++ rather than over-engineered abstractions.

### 15. When would you choose C instead of C++?

**Suggested answer:**  
I choose C when working close to hardware, drivers, vendor SDKs, protocol stacks with C APIs, or environments where ABI stability and deterministic control are important. I choose C++ when stronger type safety, RAII, containers, and modular design improve maintainability without hurting performance.

### 16. How do you prevent memory leaks in C/C++?

**Suggested answer:**  
In C++, I prefer RAII and smart pointers where possible. In C, I use clear ownership rules, single cleanup paths, error-handling labels, and careful review of allocation/free pairs. I also use tools such as valgrind, sanitizers, static analysis, and long-run stress tests when available.

### 17. How would you debug a segmentation fault?

**Suggested answer:**  
I would reproduce the issue, collect core dumps and logs, inspect the backtrace with gdb, check recent code changes, and identify invalid pointers, buffer overruns, use-after-free, or race conditions. If the issue is intermittent, I would enable sanitizers, add targeted logging, check thread interactions, and run stress tests.

### 18. What tools have you used for C/C++ debugging?

**Suggested answer:**  
I have used gdb, core dump analysis, logging, Wireshark for protocol behavior, Linux performance tools, and vendor trace tools. I have also used Python scripts to parse large logs and correlate events. I am familiar with the value of valgrind, address sanitizer, thread sanitizer, perf, and ftrace for deeper analysis.

### 19. Explain RAII.

**Suggested answer:**  
RAII means Resource Acquisition Is Initialization. A resource such as memory, file descriptor, mutex, or socket is tied to an object's lifetime. The constructor acquires the resource and the destructor releases it. This reduces leaks and makes error handling safer, especially when exceptions or early returns occur.

### 20. What is a smart pointer?

**Suggested answer:**  
A smart pointer is a C++ object that manages pointer ownership automatically. `std::unique_ptr` represents exclusive ownership, while `std::shared_ptr` represents shared ownership with reference counting. In performance-critical software, I prefer `unique_ptr` unless shared ownership is really needed, because it is simpler and cheaper.

### 21. How do you handle buffer ownership in high-performance code?

**Suggested answer:**  
I define clear ownership between producer and consumer, avoid unnecessary copies, and use pre-allocated buffers or memory pools when latency matters. For packet or IQ data paths, ownership transfer must be explicit and thread-safe. I also ensure alignment and cache locality where possible.

### 22. What is the difference between stack and heap allocation?

**Suggested answer:**  
Stack allocation is fast and automatically released when the function exits, but size is limited. Heap allocation is more flexible but has allocation overhead and fragmentation risk. In real-time telecom software, dynamic heap allocation in hot paths should be minimized or replaced with pre-allocation.

### 23. How do you handle errors in C and C++?

**Suggested answer:**  
In C, I use return codes, clear error enums, and structured cleanup. In C++, I may use exceptions in non-real-time control paths, but in real-time or embedded-style paths I prefer explicit error codes for predictability. The key is consistent error propagation and actionable logging.

### 24. How do you design a C/C++ interface between modules?

**Suggested answer:**  
I keep interfaces small, typed, and stable. I separate configuration, control, and data paths, document ownership and threading rules, and avoid leaking internal implementation details. For telecom systems, I also include versioning or compatibility handling when the interface is used across components.

### 25. What is your approach to code review?

**Suggested answer:**  
I review correctness, boundary conditions, memory ownership, thread safety, logging quality, performance impact, and test coverage. For telecom features, I also check whether the code matches the relevant 3GPP/O-RAN behavior and whether failure cases are observable through logs or KPIs.

### 26. How do you write testable C/C++ code?

**Suggested answer:**  
I separate pure logic from hardware or runtime dependencies, define clear interfaces, use dependency injection where useful, and add unit tests for decision logic. For telecom systems, I combine unit tests with integration tests, trace replay, and KPI-based validation because many issues only appear at system level.

### 27. What is a race condition?

**Suggested answer:**  
A race condition occurs when two or more threads access shared data concurrently and the final result depends on timing. In RAN software, this can happen between control-plane updates and data-path processing. I prevent it with clear ownership, locks, atomics, lock-free queues when appropriate, and careful state machine design.

### 28. When would you use a mutex versus an atomic?

**Suggested answer:**  
I use an atomic for simple independent variables such as flags, counters, or state values. I use a mutex when multiple fields must be updated consistently or when operations are not atomic. In hot paths, I minimize locking and consider per-thread data, ring buffers, or lock-free patterns.

### 29. What is false sharing?

**Suggested answer:**  
False sharing happens when different threads update independent variables that sit on the same cache line. The cache line bounces between cores, causing performance degradation. In high-throughput RAN software, padding, alignment, and per-core data structures can help avoid it.

### 30. How do you reduce latency in C/C++ code?

**Suggested answer:**  
I reduce dynamic allocation, avoid unnecessary copies, improve cache locality, minimize locks, use pre-allocated buffers, reduce logging in hot paths, and pin threads where appropriate. I also measure before and after with profiling tools and KPIs, because optimization should be evidence-based.

### 31. What is your experience with build systems?

**Suggested answer:**  
I have worked with Linux build environments, Make/CMake-style builds, Yocto/Buildroot concepts, vendor SDKs, and open-source stacks such as OAI and Open5GS. In telecom projects, build reproducibility, dependency control, and cross-compilation are important.

### 32. How do you debug a build failure in a large C/C++ project?

**Suggested answer:**  
I first identify whether it is a compiler error, linker error, dependency issue, environment mismatch, or generated-code problem. Then I check recent changes, include paths, library versions, build flags, and platform-specific macros. In a large codebase, I try to isolate the smallest target that reproduces the failure.

### 33. What is ABI compatibility and why does it matter?

**Suggested answer:**  
ABI compatibility means binary compatibility between compiled components. It matters when modules or libraries are built separately. Changing class layouts, function signatures, alignment, or compiler settings can break runtime behavior even if source code looks compatible.

### 34. How do you handle logging in performance-critical software?

**Suggested answer:**  
I use log levels, rate limiting, structured log IDs, and asynchronous logging where possible. In hot paths, I avoid expensive formatting and excessive logs. For RAN debugging, logs must include useful context such as UE ID, cell ID, frame/slot, HARQ process, and timestamps.

### 35. How would you improve your C++ depth for Ericsson?

**Suggested answer:**  
I would study Ericsson's coding standards and existing architecture, strengthen modern C++ patterns used in the project, and take ownership of small feature or bug-fix tasks first. I would also use code reviews actively to align with product-level quality expectations.

---

## 3. Linux, Real-Time Behavior, And Performance

### 36. What Linux experience is relevant to Cloud RAN?

**Suggested answer:**  
Cloud RAN depends heavily on Linux system behavior: CPU scheduling, thread pinning, IRQ affinity, NUMA, hugepages, DPDK, networking, timing, and observability. In my work, I used CPU isolation, NUMA tuning, hugepages, PTP/SyncE, and DPDK-related acceleration concepts to support deterministic RAN execution.

### 37. What is CPU isolation?

**Suggested answer:**  
CPU isolation reserves specific cores for real-time or latency-sensitive workloads by reducing interference from general OS tasks. For Cloud RAN, this helps keep baseband processing predictable and reduces scheduling jitter.

### 38. Why does NUMA matter?

**Suggested answer:**  
NUMA matters because memory access latency depends on whether a thread accesses local or remote memory. If a baseband thread runs on one CPU socket but uses memory allocated on another socket, latency and throughput can degrade. NUMA-aware allocation and thread placement are important.

### 39. Why are hugepages useful?

**Suggested answer:**  
Hugepages reduce TLB misses and memory management overhead by using larger page sizes. This is useful in high-throughput packet processing or baseband workloads, especially with DPDK or large shared buffers.

### 40. What is DPDK used for?

**Suggested answer:**  
DPDK provides user-space packet processing with polling, hugepages, and direct NIC access. In telecom systems, it can reduce kernel networking overhead and improve throughput and latency for data-plane or fronthaul-related workloads.

### 41. How would you debug a latency spike?

**Suggested answer:**  
I would correlate the spike with CPU usage, scheduling events, IRQ activity, memory allocation, logs, KPI timestamps, network traffic, and timing status. Tools such as perf, ftrace, top, mpstat, and application traces can identify whether the cause is OS scheduling, lock contention, packet burst, GC-like behavior, or external timing/network issues.

### 42. What is IRQ affinity?

**Suggested answer:**  
IRQ affinity controls which CPU cores handle interrupts from devices such as NICs. In real-time systems, proper IRQ placement avoids interrupting baseband processing cores and improves determinism.

### 43. How do you measure system performance?

**Suggested answer:**  
I define clear KPIs such as throughput, latency, BLER, CPU load, packet loss, missed deadlines, jitter, and memory usage. Then I run repeatable test scenarios, collect traces and logs, and compare before/after results statistically rather than relying on one measurement.

### 44. What is the difference between throughput and latency optimization?

**Suggested answer:**  
Throughput optimization maximizes total data processed per time. Latency optimization minimizes delay and jitter for each processing deadline. In RAN, both matter, but missing a slot deadline can be more serious than average throughput loss.

### 45. What is real-time performance in Cloud RAN?

**Suggested answer:**  
It means baseband and L2 processing complete within strict radio timing deadlines. The software must process each TTI/slot predictably, handle bursts, maintain synchronization, and avoid OS or resource interference that causes missed deadlines.

### 46. How do you handle dynamic memory in real-time paths?

**Suggested answer:**  
I avoid dynamic allocation in hot paths when possible. I prefer pre-allocated pools, ring buffers, fixed-size objects, and clear ownership. If allocation is unavoidable, I measure its impact and keep it outside strict timing paths.

### 47. How do containers affect Cloud RAN performance?

**Suggested answer:**  
Containers improve deployment and lifecycle management, but they can introduce complexity around CPU isolation, hugepages, device access, networking, and real-time scheduling. Cloud RAN containers must be configured carefully to preserve deterministic performance.

### 48. What is thread pinning?

**Suggested answer:**  
Thread pinning binds a thread to specific CPU cores. It improves cache locality and reduces scheduling unpredictability. For Cloud RAN, thread pinning is useful for baseband worker threads, packet processing threads, and timing-sensitive tasks.

### 49. How do you distinguish software performance issues from RF issues?

**Suggested answer:**  
I correlate software KPIs with RF measurements and protocol traces. If CPU load, missed deadlines, or queue buildup increase while RF metrics are stable, software may be the cause. If EVM, SINR, RSRP, or BLER degrade without software overload, RF or channel conditions are more likely.

### 50. What performance tools would you use first?

**Suggested answer:**  
I would start with application KPIs and logs, then Linux tools such as top, mpstat, perf, ftrace, ethtool, and NIC statistics. For RAN-specific issues, I would add PHY/MAC traces, packet captures, PTP status, and RF tools like Keysight or QXDM.

### 51. What is cache locality?

**Suggested answer:**  
Cache locality means accessing data that is close in memory and reused frequently, so the CPU cache is effective. In baseband software, data layout and per-core buffers can significantly affect performance.

### 52. What is a lock contention problem?

**Suggested answer:**  
Lock contention occurs when multiple threads wait for the same lock, reducing parallelism and increasing latency. In RAN software, lock contention in a hot scheduling or data path can cause missed deadlines. I would profile lock wait time and redesign ownership or data partitioning.

### 53. How would you tune a server for Cloud RAN?

**Suggested answer:**  
I would check BIOS settings, CPU frequency governor, hyper-threading policy, NUMA placement, CPU isolation, IRQ affinity, hugepages, NIC configuration, PTP timing, and container resource limits. Then I would validate with repeatable RAN workload KPIs.

### 54. What is your approach to performance optimization?

**Suggested answer:**  
First measure, then identify the bottleneck, make a targeted change, and measure again. I avoid optimizing based only on assumptions. In Cloud RAN, optimization must also preserve correctness, observability, and maintainability.

### 55. How do you handle a performance regression?

**Suggested answer:**  
I compare KPI baselines, identify the first bad build or configuration, inspect relevant code changes, and reproduce with a controlled scenario. Then I use profiling and traces to find the root cause and add regression tests or KPI checks if possible.

---

## 4. 5G NR And Baseband Fundamentals

### 56. Explain the 5G NR architecture end to end.

**Suggested answer:**  
At a high level, UE connects to gNB over NR radio. The gNB can be split into CU, DU, and RU. The RU handles RF and lower PHY functions, the DU handles high PHY, MAC, and RLC, and the CU handles PDCP, SDAP, and RRC. The gNB connects to 5GC through NG interfaces, mainly N2 to AMF and N3 to UPF.

### 57. What are CU, DU, and RU?

**Suggested answer:**  
The RU handles RF, ADC/DAC, and low-PHY functions. The DU handles time-critical processing such as high-PHY, MAC scheduling, and RLC. The CU handles higher-layer control and user-plane functions such as RRC, PDCP, and SDAP. This split improves scalability and deployment flexibility.

### 58. What does PHY do?

**Suggested answer:**  
PHY performs physical-layer processing such as modulation, coding, rate matching, scrambling, MIMO processing, channel estimation, synchronization, and mapping to radio resources. It must meet strict timing requirements.

### 59. What does MAC do?

**Suggested answer:**  
MAC handles scheduling, multiplexing logical channels, HARQ, random access, buffer status, and interaction with PHY. In Cloud RAN, MAC scheduler performance is critical for throughput, latency, fairness, and QoS.

### 60. What is RLC?

**Suggested answer:**  
RLC provides segmentation, reassembly, retransmission in AM mode, and in-sequence delivery depending on the mode. It sits between MAC and PDCP and helps adapt higher-layer packets to radio transmission units.

### 61. What is PDCP?

**Suggested answer:**  
PDCP handles header compression, ciphering, integrity protection for control plane, sequence numbering, duplication in some cases, and delivery between RLC and upper layers. In split architecture, PDCP is typically in the CU.

### 62. What is RRC?

**Suggested answer:**  
RRC controls radio connection setup, configuration, mobility, security activation, measurement configuration, and bearer setup. It is central to UE state management and signaling.

### 63. What is SSB?

**Suggested answer:**  
SSB stands for Synchronization Signal Block. It contains PSS, SSS, and PBCH, allowing the UE to detect the cell, synchronize, and read initial system information. I worked with SSB validation and configuration in OAI-based NR systems.

### 64. What is PDCCH?

**Suggested answer:**  
PDCCH carries downlink control information, including scheduling grants for downlink and uplink transmissions. If PDCCH configuration or decoding fails, the UE may not receive scheduling information even when data is available.

### 65. What is PDSCH?

**Suggested answer:**  
PDSCH is the physical downlink shared channel used for user data and some signaling. Its performance depends on scheduling, MCS, coding, HARQ, channel quality, and MIMO configuration.

### 66. What is PUSCH?

**Suggested answer:**  
PUSCH is the physical uplink shared channel used for uplink user data and control information. Uplink performance depends on power control, timing advance, scheduling grants, channel quality, and UE capability.

### 67. What is PRACH?

**Suggested answer:**  
PRACH is used for random access. It allows the UE to initiate access, obtain timing alignment, and start connection setup. PRACH failures often relate to configuration mismatch, timing, RF coverage, or detection thresholds.

### 68. What is HARQ?

**Suggested answer:**  
HARQ combines error correction and retransmission. If a transport block fails decoding, retransmission can be combined with previous attempts to improve reliability. HARQ affects latency, scheduler priority, and throughput.

### 69. What is MCS?

**Suggested answer:**  
MCS defines modulation and coding rate. Higher MCS gives higher throughput but requires better channel quality. The scheduler selects MCS based on CQI, BLER target, link adaptation, and system policy.

### 70. What is BLER?

**Suggested answer:**  
BLER is block error rate, the ratio of failed transport blocks to transmitted blocks. A common target for link adaptation is around 10% depending on configuration. Too high BLER wastes retransmissions; too low BLER may mean the MCS is too conservative.

### 71. What is CQI?

**Suggested answer:**  
CQI is Channel Quality Indicator reported by the UE to help the scheduler choose MCS and resources. CQI reflects radio channel quality but must be interpreted with delay, measurement accuracy, and implementation behavior.

### 72. What is timing advance?

**Suggested answer:**  
Timing advance adjusts UE uplink transmission timing so signals arrive at the gNB aligned in time. Without correct timing advance, uplink demodulation and scheduling can fail.

### 73. What is numerology in 5G NR?

**Suggested answer:**  
Numerology defines subcarrier spacing and slot duration. Higher subcarrier spacing gives shorter slot duration and can support lower latency, but it changes coverage, bandwidth, and timing behavior.

### 74. What are n77, n78, and n79?

**Suggested answer:**  
They are FR1 TDD bands widely used for 5G. n78 is common globally, n77 and n79 are also used in various markets. In my work, I handled multi-band support and validation for FR1 bands including n77, n78, and n79.

### 75. What does 256-QAM require?

**Suggested answer:**  
256-QAM requires good SINR, low EVM, stable RF performance, and accurate channel estimation. It increases throughput but is more sensitive to noise, distortion, and interference.

---

## 5. Cloud RAN, O-RAN, And Split 7.2x

### 76. What is Cloud RAN?

**Suggested answer:**  
Cloud RAN virtualizes and centralizes RAN functions on cloud infrastructure or COTS servers. It separates software from dedicated hardware, enabling scalability, automation, and flexible deployment, but it must still meet strict real-time radio deadlines.

### 77. What is O-RAN?

**Suggested answer:**  
O-RAN is an open RAN architecture that defines open interfaces, disaggregated components, and intelligent control through RIC, SMO, and standardized management. It enables multi-vendor interoperability but also increases integration and validation complexity.

### 78. What is O-RAN Split 7.2x?

**Suggested answer:**  
Split 7.2x divides PHY functions between DU and RU. The RU handles lower PHY and RF-related processing, while the DU handles higher PHY and MAC. This split requires high-performance fronthaul, accurate timing, and careful interoperability validation.

### 79. What is eCPRI?

**Suggested answer:**  
eCPRI is an Ethernet-based fronthaul protocol used between DU and RU. It carries user-plane IQ-related data and control information more flexibly than traditional CPRI. It is important in O-RAN Open Fronthaul.

### 80. What are O-RAN C-plane and U-plane?

**Suggested answer:**  
The C-plane carries control information for radio data transmission, such as section descriptions and scheduling-related parameters. The U-plane carries user-plane IQ data. Both must be synchronized and correctly interpreted between DU and RU.

### 81. What is O-RAN M-Plane?

**Suggested answer:**  
M-Plane is the management plane, typically using NETCONF/YANG, for configuring and monitoring the O-RU. It handles parameters such as carriers, endpoints, synchronization, alarms, and operational state.

### 82. What is O-RAN S-Plane?

**Suggested answer:**  
S-Plane is the synchronization plane. It uses mechanisms such as PTP and SyncE to provide accurate frequency and time synchronization between network elements.

### 83. What is Near-RT RIC?

**Suggested answer:**  
Near-RT RIC provides near-real-time control, typically in the 10 ms to 1 second range, using xApps and E2 interface. It can optimize mobility, load balancing, interference, or scheduler policy, depending on implementation.

### 84. What is Non-RT RIC?

**Suggested answer:**  
Non-RT RIC operates on longer timescales, usually above one second, and supports policy, analytics, model training, and rApps. It can guide Near-RT RIC behavior through policies and AI models.

### 85. What is SMO?

**Suggested answer:**  
SMO stands for Service Management and Orchestration. It manages O-RAN components, lifecycle, configuration, assurance, and automation. It often interacts through O1 and O2 interfaces.

### 86. What O-RAN interfaces have you worked with?

**Suggested answer:**  
I have worked with or integrated systems involving eCPRI, F1, E1, E2, NG, O1, and O2 concepts. My strongest hands-on areas are eCPRI/fronthaul validation, F1/NG integration through OAI/Open5GS, E2 KPM telemetry, and O1/M-Plane management concepts using NETCONF/YANG.

### 87. How did you use OpenAirInterface?

**Suggested answer:**  
I used OAI for NR-UE, PHY/MAC, CU/DU study, customization, and integration with Open5GS and commercial O-RUs. I analyzed scheduling, HARQ, MCS adaptation, resource allocation, and PHY/MAC processing flows to understand system behavior and debug issues.

### 88. How did you use Open5GS?

**Suggested answer:**  
I used Open5GS as a 5G core with AMF, SMF, UPF, NRF, UDM, AUSF, and PCF. I customized and configured it to support UE registration, PDU session establishment, and integration with OAI-based RAN components.

### 89. What did you do on Picocom PC805?

**Suggested answer:**  
I worked on O-RU platform integration using the Picocom PC805, including vendor software stack customization, Low-PHY/OAM/CU-plane integration, RF/PHY tuning, synchronization, eCPRI validation, and system bring-up support.

### 90. What are common O-RAN integration issues?

**Suggested answer:**  
Common issues include timing mismatch, eCPRI endpoint configuration, VLAN/network setup, C/U-plane interpretation mismatch, M-Plane configuration errors, RF calibration issues, and DU-RU vendor interoperability differences.

### 91. How would you debug DU-RU interoperability?

**Suggested answer:**  
I would verify timing lock, M-Plane configuration, eCPRI connectivity, C-plane section messages, U-plane packet flow, VLAN/QoS, compression settings, carrier configuration, and RF output. I would correlate DU logs, RU logs, packet captures, PTP status, and RF measurement.

### 92. What is the difference between O1 and E2 telemetry?

**Suggested answer:**  
O1 is mainly management and assurance telemetry used by SMO, often on slower timescales. E2 telemetry, such as KPM, supports near-real-time RIC control and analytics. O1 is more operations-focused, while E2 is more control-loop-focused.

### 93. How does O-RAN relate to Cloud RAN?

**Suggested answer:**  
Cloud RAN focuses on virtualized/cloud-based RAN functions, while O-RAN focuses on open interfaces and intelligent disaggregated architecture. They overlap strongly: Cloud RAN can use O-RAN interfaces, and O-RAN components can run on cloud infrastructure.

### 94. What is the biggest challenge in Cloud RAN?

**Suggested answer:**  
The biggest challenge is meeting strict real-time radio performance on general-purpose cloud infrastructure while preserving scalability, maintainability, and automation. CPU isolation, timing, network latency, acceleration, and efficient C/C++ implementation are critical.

### 95. How is Ericsson Cloud RAN different from an OAI prototype?

**Suggested answer:**  
An OAI prototype is valuable for research, learning, and integration experiments. Ericsson Cloud RAN must meet production requirements: scale, reliability, performance, operator features, lifecycle management, security, testing, and supportability. My OAI experience gives strong understanding, but I would expect Ericsson's implementation to be much more mature and optimized.

---

## 6. L2, MAC Scheduler, And Resource Allocation

### 96. What is the role of the MAC scheduler?

**Suggested answer:**  
The MAC scheduler decides which UE gets radio resources, when, with what MCS, HARQ process, and transmission parameters. It balances throughput, fairness, latency, QoS, BLER, and resource utilization.

### 97. What makes scheduler development difficult?

**Suggested answer:**  
Scheduler decisions depend on many dynamic inputs: CQI, buffer status, HARQ state, QoS, UE capability, channel conditions, PRB availability, TDD pattern, and timing constraints. Small changes can affect many KPIs, so careful design and validation are needed.

### 98. What scheduler experience do you have?

**Suggested answer:**  
I studied and analyzed OAI MAC scheduler behavior, including HARQ, MCS adaptation, radio resource allocation, and KPI impact such as throughput, BLER, latency, and scheduler performance. My PhD research also focused on resource allocation algorithms, which helps me understand scheduling trade-offs.

### 99. Did you directly implement a production 5G scheduler?

**Suggested answer:**  
I should be precise: I have analyzed and customized PHY/MAC behavior in OAI-based systems and researched resource allocation algorithms, but I have not owned a full commercial production 5G scheduler feature end to end. However, my background gives me a strong foundation to contribute to scheduler feature development after learning Ericsson's architecture.

### 100. Explain downlink scheduling.

**Suggested answer:**  
Downlink scheduling considers data in buffers, UE channel quality, QoS priority, HARQ retransmissions, available PRBs, MCS selection, and DCI generation. The scheduler decides the allocation, then PHY transmits PDSCH and PDCCH control information.

### 101. Explain uplink scheduling.

**Suggested answer:**  
Uplink scheduling starts from UE requests such as SR and BSR, plus channel quality and timing information. The scheduler grants uplink resources through DCI, and the UE transmits on PUSCH. It must also manage HARQ, power constraints, and QoS.

### 102. What is BSR?

**Suggested answer:**  
BSR means Buffer Status Report. The UE sends it to inform the network how much uplink data is waiting. The scheduler uses BSR to allocate uplink grants.

### 103. What is SR?

**Suggested answer:**  
SR means Scheduling Request. The UE sends SR when it needs uplink resources but does not yet have a grant. It is an important trigger for uplink scheduling.

### 104. What is PHR?

**Suggested answer:**  
PHR means Power Headroom Report. It tells the network how much additional transmit power the UE has available. The scheduler can use it to avoid assigning uplink transmissions the UE cannot support.

### 105. How does HARQ affect scheduling?

**Suggested answer:**  
HARQ retransmissions usually have high priority because they are tied to reliability and timing. The scheduler must manage HARQ process states, retransmission resources, and interaction with new transmissions.

### 106. What is proportional fair scheduling?

**Suggested answer:**  
Proportional fair scheduling balances throughput and fairness by considering both instantaneous channel quality and average throughput history. It tends to give resources to users when their channel is good relative to their own average.

### 107. When is round-robin scheduling insufficient?

**Suggested answer:**  
Round-robin is simple and fair in time, but it does not adapt well to channel quality, QoS, latency, or cell-edge conditions. It can reduce spectral efficiency and fail to meet service requirements.

### 108. How does QoS affect scheduling?

**Suggested answer:**  
QoS affects priority, packet delay budget, guaranteed bit rate, and reliability requirements. The scheduler must map QoS flows and radio bearers into resource decisions so that latency-sensitive or GBR traffic gets appropriate treatment.

### 109. What is 5QI?

**Suggested answer:**  
5QI is a 5G QoS Identifier that defines QoS characteristics such as packet delay budget, packet error rate, and priority. It helps the network handle different traffic types consistently.

### 110. What is a QoS flow?

**Suggested answer:**  
A QoS flow is the finest granularity of QoS treatment in 5G. It is identified by QFI and mapped to radio bearers for air-interface delivery.

### 111. What is network slicing from a scheduler perspective?

**Suggested answer:**  
From a scheduler perspective, slicing means allocating radio resources while respecting slice-specific policies such as minimum resources, priority, latency, isolation, and fairness. The scheduler must prevent one slice from harming another.

### 112. How could AI/ML help scheduling?

**Suggested answer:**  
AI/ML can predict traffic, channel trends, congestion, or anomaly patterns and support policy decisions. However, direct ML control of scheduling must be carefully guarded because scheduler errors can immediately affect service quality.

### 113. What are risks of reinforcement learning for scheduling?

**Suggested answer:**  
Risks include unstable decisions, poor generalization, unsafe exploration, difficult explainability, and violation of QoS constraints. In production, RL should be constrained by policy guardrails, offline validation, simulation, and fallback mechanisms.

### 114. How would you debug low throughput with good CQI?

**Suggested answer:**  
I would check PRB allocation, MCS selection, HARQ retransmissions, BLER, rank/layer configuration, buffer availability, QoS limitations, core/user-plane bottlenecks, CPU load, and missed processing deadlines. Good CQI alone does not guarantee high throughput.

### 115. How would you debug high BLER?

**Suggested answer:**  
I would check RF conditions, EVM, SINR, interference, MCS selection, HARQ behavior, timing, power control, channel estimation, and PHY logs. I would also compare downlink and uplink separately to narrow the issue.

### 116. What is MCS adaptation?

**Suggested answer:**  
MCS adaptation adjusts modulation and coding based on channel quality and BLER target. It should be aggressive enough for throughput but conservative enough to avoid excessive retransmissions.

### 117. What is a cell-edge user problem?

**Suggested answer:**  
Cell-edge users have weaker signal and more interference, so they may need more robust MCS and more resources for the same data rate. Scheduler design must balance helping cell-edge users with overall cell throughput.

### 118. How would you validate a new scheduler feature?

**Suggested answer:**  
I would define expected behavior and KPIs, create unit tests for decision logic, run controlled single-UE and multi-UE tests, test different channel conditions, compare baseline versus new behavior, and check regressions in throughput, BLER, latency, and fairness.

### 119. Which 3GPP spec is relevant to MAC?

**Suggested answer:**  
TS 38.321 is the main NR MAC specification. It defines MAC procedures such as random access, BSR, PHR, HARQ interaction, logical channel prioritization, and MAC control elements.

### 120. How would you approach a scheduler feature gap?

**Suggested answer:**  
I would start from the product requirement and relevant 3GPP behavior, then inspect current architecture, identify missing logic or KPI evidence, implement incrementally, and validate with traces and test scenarios. I would keep observability strong so integration issues can be diagnosed quickly.

---

## 7. Debugging With Traces, KPIs, And Logs

### 121. How do you start debugging a RAN issue?

**Suggested answer:**  
I start by clarifying the symptom, scenario, expected behavior, and recent changes. Then I collect relevant KPIs, protocol traces, system logs, timing status, RF measurements, and configuration. I try to narrow the issue by layer: RF, PHY, MAC, RLC/PDCP/RRC, core, transport, or Linux performance.

### 122. What KPIs are important for Cloud RAN?

**Suggested answer:**  
Important KPIs include throughput, BLER, latency, PRB utilization, MCS distribution, CQI, HARQ retransmission rate, PDCCH/PDSCH/PUSCH performance, UE attach success, PDU session success, CPU load, missed deadlines, packet loss, and timing lock status.

### 123. How did you use traces in your projects?

**Suggested answer:**  
I used protocol traces, RF measurements, QXDM, Keysight tools, OAI logs, Open5GS logs, DU/RU logs, and packet captures to debug cross-layer issues. I often correlated events by timestamp and call flow to find the real root cause.

### 124. How do you debug UE registration failure?

**Suggested answer:**  
I check RRC setup, NAS registration request/accept, NGAP signaling between gNB and AMF, authentication/security procedures, PLMN/TAC/NSSAI configuration, subscriber data, and AMF logs. If RRC fails first, I focus on radio and gNB configuration.

### 125. How do you debug PDU session failure?

**Suggested answer:**  
I check NAS PDU session messages, SMF selection, DNN/S-NSSAI configuration, UPF connectivity, PFCP session establishment, GTP-U tunnel setup, and UE IP assignment. If signaling succeeds but traffic fails, I focus on N3/GTP-U and routing.

### 126. How do you debug low throughput?

**Suggested answer:**  
I check RF quality, CQI, MCS, BLER, HARQ, PRB utilization, scheduler allocation, UE capability, MIMO/rank, core bottlenecks, transport bottlenecks, CPU load, and missed deadlines. I compare each layer to identify where the throughput is limited.

### 127. How do you debug PRACH failure?

**Suggested answer:**  
I check PRACH configuration, frequency/time resources, preamble format, power ramping, timing, cell synchronization, RF path, detection threshold, and RU/DU logs. I also compare with known-good configuration if available.

### 128. How do you debug PTP sync problems?

**Suggested answer:**  
I check grandmaster status, PTP profile, offset from master, packet delay variation, SyncE status, network path, VLAN/QoS, boundary/transparent clock behavior, and logs from both ends. Timing issues often require correlating network and device-level evidence.

### 129. What does EVM indicate?

**Suggested answer:**  
EVM, or Error Vector Magnitude, measures modulation quality. Low EVM means transmitted symbols are close to ideal constellation points. In my O-RU validation, achieving below 1.7% EVM indicated strong RF/PHY performance under the tested conditions.

### 130. How do you correlate RF measurement and protocol trace?

**Suggested answer:**  
I align timestamps and test steps, then compare RF metrics such as EVM, power, spectrum, SINR, and BLER with protocol events such as scheduling, HARQ retransmissions, MCS changes, and RRC events. This helps identify whether the root cause is RF or protocol/software.

### 131. What is cross-layer debugging?

**Suggested answer:**  
Cross-layer debugging means analyzing a problem across multiple layers instead of assuming one component is responsible. For example, low throughput may involve RF quality, MAC scheduling, PHY deadlines, fronthaul packet loss, and core user-plane routing.

### 132. How do you handle very large logs?

**Suggested answer:**  
I filter by time window, UE ID, cell ID, error code, frame/slot, and transaction ID. I also use scripts to extract sequences and correlate events. For repeated issues, I create parsers or dashboards to speed up analysis.

### 133. What information should a good RAN log include?

**Suggested answer:**  
It should include timestamp, severity, module, cell ID, UE ID/RNTI, frame/slot, message type, error code, key parameters, and correlation IDs. Without context, logs are hard to use in multi-layer debugging.

### 134. How do you make a bug reproducible?

**Suggested answer:**  
I document exact software version, configuration, hardware, UE type, RF setup, timing source, traffic profile, steps, expected result, actual result, and collected logs. Then I reduce variables until the smallest reproducible scenario remains.

### 135. What if a bug appears only with commercial UE?

**Suggested answer:**  
I compare commercial UE behavior with OAI UE or another UE, capture QXDM and network logs, check UE capability, band/MIMO support, RRC configuration, and NAS behavior. Commercial UE may expose interoperability or capability-handling issues.

### 136. What if a bug appears only with one O-RU vendor?

**Suggested answer:**  
I compare M-Plane configuration, C/U-plane messages, timing status, compression settings, endpoint setup, RF calibration, and supported O-RAN features. I would also check whether the behavior is spec-compliant or vendor-specific.

### 137. How do you present debug findings to a global team?

**Suggested answer:**  
I summarize the symptom, environment, reproduction steps, evidence, timeline, suspected root cause, impact, and proposed next action. I include key logs or trace snippets, not huge raw files, and make it easy for another team to reproduce.

### 138. How do you distinguish root cause from symptom?

**Suggested answer:**  
I trace the first abnormal event in time and verify causality with controlled tests. For example, low throughput may be a symptom of high BLER, and high BLER may be caused by RF distortion or wrong MCS adaptation. I avoid stopping at the first visible error.

### 139. How do KPIs help feature development?

**Suggested answer:**  
KPIs show whether a feature improves the intended behavior and whether it causes regressions. For scheduler or performance features, KPIs are essential because subjective observation is not enough.

### 140. What is your strongest debugging example?

**Suggested answer:**  
One strong example is O-RU PHY/RF validation where I correlated RF measurement, PRACH behavior, timing, DU/RU logs, and Keysight IQ analysis to validate performance and resolve integration issues. This experience is relevant to Cloud RAN because it required cross-layer analysis and careful evidence collection.

---

## 8. AI/ML For RAN And Operational Efficiency

### 141. What AI/ML experience do you have for RAN?

**Suggested answer:**  
I built AI-RAN telemetry and anomaly detection concepts using PHY/MAC KPIs, RF metrics, and system telemetry. I worked on ingestion, preprocessing, feature engineering, model training, INT8 quantization, TensorFlow Lite edge deployment, MQTT streaming, and NETCONF/YANG integration.

### 142. What was your most practical AI-RAN use case?

**Suggested answer:**  
The most practical use case was anomaly detection and predictive maintenance for O-RU/RAN behavior using RF, PHY, system, and network KPI streams. The goal was to detect abnormal behavior early and support data-driven troubleshooting.

### 143. Why use 1D-CNN for time-series KPIs?

**Suggested answer:**  
1D-CNN can learn local temporal patterns efficiently from sliding windows of KPI data. It is often lighter than recurrent models and suitable for edge inference when latency and compute resources are limited.

### 144. When would you use GRU?

**Suggested answer:**  
GRU is useful when sequence dependency over time is important, such as traffic prediction, KPI trend forecasting, or anomaly patterns that depend on longer temporal context. It is simpler and lighter than LSTM.

### 145. Why use XGBoost?

**Suggested answer:**  
XGBoost is strong for structured tabular features, handles nonlinear relationships, and is relatively explainable through feature importance. It can be useful for root-cause classification or anomaly scoring based on engineered RAN features.

### 146. What is federated learning?

**Suggested answer:**  
Federated learning trains models across multiple sites without centralizing raw data. Each site trains locally and shares model updates. This is useful for multi-site RAN because it can reduce data transfer and improve privacy.

### 147. What are the risks of AI in closed-loop RAN control?

**Suggested answer:**  
Risks include false alarms, unstable control actions, poor generalization, data drift, lack of explainability, and violation of QoS or safety constraints. Closed-loop control needs guardrails, policy limits, fallback behavior, and strong offline validation.

### 148. How do you evaluate an anomaly detection model?

**Suggested answer:**  
I evaluate precision, recall, F1 score, false alarm rate, detection delay, robustness to noise, and operational usefulness. In telecom, false alarms are very costly, so threshold tuning and explainability are important.

### 149. How do you handle noisy RAN data?

**Suggested answer:**  
I use filtering, normalization, missing-data handling, timestamp alignment, outlier checks, and domain-aware feature engineering. I also separate real anomalies from expected changes caused by traffic load, mobility, or configuration.

### 150. What is INT8 quantization?

**Suggested answer:**  
INT8 quantization converts model weights and activations to 8-bit integers to reduce memory and inference latency. It is useful for edge deployment, but accuracy must be validated after quantization.

### 151. How does AI/ML relate to Ericsson's Cloud RAN role?

**Suggested answer:**  
The role mentions AI/ML techniques for system performance and operational efficiency. My AI-RAN experience can help with KPI analysis, anomaly detection, performance prediction, log analysis, and intelligent optimization support, while the core feature implementation still needs reliable C/C++ engineering.

### 152. How would you avoid overclaiming AI experience?

**Suggested answer:**  
I would clearly distinguish between production deployment, prototype, and research. My experience includes prototype and system integration work for AI-RAN telemetry and edge inference. I would not claim that I deployed a commercial closed-loop AI scheduler unless that was true.

### 153. What features would you collect for RAN anomaly detection?

**Suggested answer:**  
I would collect RF metrics, BLER, CQI, MCS, HARQ retransmissions, PRB utilization, throughput, latency, CPU load, memory, packet loss, PTP offset, temperature, alarms, and configuration changes. Feature selection depends on the target anomaly.

### 154. How would you deploy an ML model at the edge?

**Suggested answer:**  
I would choose a lightweight model, quantize if needed, package it with clear input/output interfaces, monitor inference latency, validate accuracy, and add fallback behavior. I would also version the model and log inference decisions for debugging.

### 155. What is data drift?

**Suggested answer:**  
Data drift occurs when real operating data changes from the data used to train the model. In RAN, drift can come from new traffic patterns, new UE types, software updates, seasonal changes, or different RF environments.

### 156. How can AI help log analysis?

**Suggested answer:**  
AI can cluster similar failures, detect unusual log sequences, summarize large logs, and suggest likely root causes. However, final decisions should still be verified with engineering evidence.

### 157. How would you prove an AI feature improves performance?

**Suggested answer:**  
I would define a baseline, run controlled A/B or before/after tests, measure relevant KPIs, check statistical significance, and verify no regressions. For operational features, I would also measure reduced troubleshooting time or fewer false alarms.

### 158. What is an xApp?

**Suggested answer:**  
An xApp runs on Near-RT RIC and supports near-real-time RAN control or optimization using the E2 interface. Examples include mobility optimization, interference control, load balancing, or KPI monitoring.

### 159. What is an rApp?

**Suggested answer:**  
An rApp runs in the Non-RT RIC or SMO domain and works on longer timescales. It can perform analytics, policy generation, model training, and optimization guidance for xApps.

### 160. What is your vision for AI-native RAN?

**Suggested answer:**  
AI-native RAN should combine reliable telemetry, explainable models, safe control loops, and strong engineering guardrails. AI should not replace deterministic RAN logic blindly; it should improve prediction, automation, optimization, and troubleshooting while preserving service reliability.

---

## 9. 3GPP Standards And Call Flows

### 161. Which 3GPP specs are relevant to this role?

**Suggested answer:**  
For NR PHY/MAC and scheduler work, TS 38.211, 38.212, 38.213, 38.214, and 38.321 are important. For RRC and system behavior, TS 38.331 is important. For NG and 5GC procedures, 23.501, 23.502, 24.501, and 38.413 can be relevant.

### 162. How do you use 3GPP specs in development?

**Suggested answer:**  
I use specs to understand required behavior, message fields, timers, state machines, and corner cases. Then I compare implementation behavior against the spec and create test cases or debug checks based on the relevant procedures.

### 163. What if implementation and spec seem different?

**Suggested answer:**  
I first check whether I am reading the correct release and option. Then I check product requirements, feature flags, vendor-specific behavior, and interoperability constraints. If it still looks wrong, I document the evidence and discuss with system architects.

### 164. Explain UE registration call flow.

**Suggested answer:**  
The UE first performs cell search, random access, and RRC connection setup. Then NAS registration is sent through gNB to AMF using NGAP. Authentication, security mode, registration accept, and context setup follow, depending on configuration.

### 165. Explain PDU session establishment.

**Suggested answer:**  
After registration, the UE requests a PDU session. AMF coordinates with SMF, SMF selects or configures UPF using PFCP, and user-plane tunnel information is exchanged. The gNB sets up radio bearers and GTP-U tunnel so user traffic can flow.

### 166. What is AMF?

**Suggested answer:**  
AMF handles access and mobility management, NAS signaling, registration, connection management, and interaction with RAN through NGAP.

### 167. What is SMF?

**Suggested answer:**  
SMF manages PDU sessions, IP address allocation, policy interaction, and UPF control through PFCP.

### 168. What is UPF?

**Suggested answer:**  
UPF is the user-plane function. It forwards user traffic, handles GTP-U tunnels, and connects the mobile network to data networks.

### 169. What is NGAP?

**Suggested answer:**  
NGAP is the control-plane protocol between gNB and AMF over the N2 interface. It carries UE context setup, registration-related signaling, handover signaling, and other control messages.

### 170. What is GTP-U?

**Suggested answer:**  
GTP-U is a tunneling protocol used for user-plane traffic, such as between gNB and UPF over N3. If PDU session signaling succeeds but traffic fails, GTP-U and routing are key areas to inspect.

### 171. What is PFCP?

**Suggested answer:**  
PFCP is used between SMF and UPF to establish, modify, and delete user-plane forwarding rules. It controls how the UPF handles user traffic.

### 172. What is RRC setup?

**Suggested answer:**  
RRC setup establishes the signaling radio bearer and allows the UE and gNB to exchange control messages. It is an early step after random access.

### 173. What is RRC reconfiguration?

**Suggested answer:**  
RRC reconfiguration changes radio configuration, including bearers, measurements, security, mobility, and PHY/MAC parameters. Many interoperability issues appear during reconfiguration.

### 174. What is NSA versus SA?

**Suggested answer:**  
NSA uses LTE anchor with NR added for capacity, while SA uses 5G Core and NR as the primary access. My recent private 5G work is closer to SA architecture with Open5GS.

### 175. How do you convert a standard requirement into a test?

**Suggested answer:**  
I identify the procedure, preconditions, expected messages, timers, state transitions, and success/failure criteria. Then I create a test scenario, capture traces, and verify both external behavior and internal logs/KPIs.

---

## 10. Transport, Synchronization, And Networking

### 176. How does your transport network experience help Cloud RAN?

**Suggested answer:**  
Cloud RAN depends on reliable transport, synchronization, QoS, and low latency. My POTN/OTN/IP/MPLS background helps me understand fronthaul/backhaul behavior, PTP/SyncE timing, packet loss, QoS, and management protocols such as NETCONF/YANG.

### 177. What is PTP?

**Suggested answer:**  
PTP, IEEE 1588, provides precise time synchronization over packet networks. In RAN, accurate timing is essential for TDD, fronthaul, and coordinated radio operation.

### 178. What is SyncE?

**Suggested answer:**  
SyncE provides frequency synchronization over Ethernet physical layer. It is often used together with PTP: SyncE provides stable frequency, and PTP provides phase/time alignment.

### 179. What are BC, OC, and TC in PTP?

**Suggested answer:**  
OC is Ordinary Clock, an endpoint clock. BC is Boundary Clock, which terminates and regenerates PTP timing between network segments. TC is Transparent Clock, which updates correction information to account for residence time through a device.

### 180. Why is synchronization critical for TDD?

**Suggested answer:**  
TDD uses the same frequency for downlink and uplink at different times. If cells are not synchronized, downlink and uplink transmissions can interfere with each other, causing severe performance degradation.

### 181. What is fronthaul latency?

**Suggested answer:**  
Fronthaul latency is the delay between DU and RU across the fronthaul network. In Split 7.2x, fronthaul latency and jitter must stay within strict limits so radio processing deadlines are met.

### 182. How do VLAN and QoS matter in fronthaul?

**Suggested answer:**  
VLANs separate traffic, and QoS prioritizes time-sensitive fronthaul packets. Incorrect VLAN/QoS settings can cause packet loss, jitter, or timing instability.

### 183. What is NETCONF/YANG?

**Suggested answer:**  
YANG defines data models, and NETCONF is a protocol to configure and retrieve state from network devices. I used these concepts in transport systems and O-RAN management, especially M-Plane and OAM.

### 184. How do you debug packet loss?

**Suggested answer:**  
I check interface counters, NIC drops, switch counters, MTU mismatch, VLAN/QoS, CPU overload, queue overflow, packet captures, and application logs. I also compare loss location hop by hop if possible.

### 185. How does security relate to RAN management?

**Suggested answer:**  
Management interfaces need authentication, authorization, encryption, and auditability. My experience with TLS, AES-256, OpenSSL, and secure transport systems is relevant to protecting OAM, NETCONF, and management-plane communication.

---

## 11. Testing, Validation, And System Integration

### 186. How do you bring up a private 5G system?

**Suggested answer:**  
I start with hardware, timing, RF path, network connectivity, and configuration. Then I bring up 5GC, CU/DU, RU, and UE step by step. I validate cell broadcast, random access, RRC setup, registration, PDU session, user-plane traffic, throughput, and KPIs.

### 187. What is your integration strategy?

**Suggested answer:**  
I integrate incrementally and verify each layer before moving to the next. For example, confirm timing and fronthaul before debugging MAC behavior, and confirm registration before PDU session traffic. This avoids chasing symptoms caused by lower-layer problems.

### 188. What test tools have you used?

**Suggested answer:**  
I have used Keysight RF tools, QXDM, USRP B210, OAI UE, commercial UE, Open5GS logs, Wireshark, Linux tools, custom Python automation, and vendor platform tools. The exact tool depends on whether the issue is RF, protocol, system, or performance.

### 189. What is OTA validation?

**Suggested answer:**  
OTA validation tests the system over the air, including antenna, RF environment, propagation, and UE behavior. It is more realistic than conducted testing but less controlled, so both types are useful.

### 190. What is conducted RF testing?

**Suggested answer:**  
Conducted testing connects RF equipment directly by cable, reducing environmental variation. It is useful for controlled measurement of EVM, power, spectrum, sensitivity, and repeatable PHY/RF behavior.

### 191. How do you validate multi-vendor interoperability?

**Suggested answer:**  
I verify standards-based configuration, supported feature sets, interface messages, timing, packet format, and operational state. I compare traces from both vendors and identify whether an issue is configuration, optional feature mismatch, or implementation behavior.

### 192. What is a good regression test for Cloud RAN?

**Suggested answer:**  
A good regression test is repeatable, automated where possible, and tied to important KPIs. Examples include UE attach, PDU session, throughput, BLER, handover if applicable, scheduler behavior, timing stability, and CPU performance under load.

### 193. How do you test feature maturity?

**Suggested answer:**  
I test normal cases, boundary cases, error handling, long-run stability, multi-UE behavior, configuration changes, interoperability, and performance under stress. Maturity means the feature works reliably beyond a happy-path demo.

### 194. How do you automate validation?

**Suggested answer:**  
I use scripts to configure systems, start/stop components, generate traffic, collect logs/KPIs, parse results, and produce reports. Python is useful for orchestration, while C/C++ changes should expose clear logs and counters for automation.

### 195. What is your approach when system test fails but unit test passes?

**Suggested answer:**  
I check integration assumptions: configuration, timing, data format, state transitions, concurrency, real traffic conditions, and dependencies. Unit tests validate isolated logic, but system failures often come from interactions between modules.

---

## 12. Collaboration, Communication, And Seniority

### 196. How do you work with global R&D teams?

**Suggested answer:**  
I communicate clearly in English, document assumptions and findings, and use structured updates because time zones can slow feedback. I try to provide reproducible evidence: logs, traces, configuration, software version, and clear next actions.

### 197. How do you handle disagreement between teams?

**Suggested answer:**  
I focus on evidence and shared goals. For example, if RF, PHY, and MAC teams disagree, I propose controlled tests and data collection to isolate the issue. I avoid blaming and try to make the problem reproducible.

### 198. How do you mentor junior engineers?

**Suggested answer:**  
I help them understand system architecture, debugging methodology, and how to read logs and traces. I also review their design and code with practical feedback, especially around observability, error handling, and testability.

### 199. How do you learn a new codebase quickly?

**Suggested answer:**  
I start from architecture documents, build/run instructions, key interfaces, and one or two important call flows. Then I trace the code path for a real scenario, reproduce a simple test, and gradually take ownership of small changes.

### 200. If we ask why you are the right person for Ericsson Cloud RAN, what is your final answer?

**Suggested answer:**  
I am a strong fit because I combine telecom depth with practical software and system integration experience. I understand 5G NR, O-RAN, PHY/MAC, scheduler behavior, PTP/eCPRI, RF validation, Linux performance, and AI-RAN telemetry. I can contribute not only by writing C/C++ code, but also by debugging complex Cloud RAN issues, improving KPIs, closing feature gaps, and collaborating effectively with global R&D teams.

# 200 câu hỏi phỏng vấn Ericsson Korea - C/C++ Cloud RAN Software Engineer

Tài liệu này được xây dựng từ JD Ericsson Korea cho vị trí C/C++ Software Engineer, Cloud RAN baseband software tại Seoul và CV của Tuan Le Anh. Các câu hỏi dưới đây mô phỏng góc nhìn của nhà tuyển dụng khi đọc CV: họ sẽ muốn kiểm chứng mức độ hands-on C/C++, hiểu biết 5G/O-RAN, L2/Scheduler, debugging bằng trace/KPI/log, tối ưu hiệu năng hệ thống, AI/ML cho RAN và khả năng làm việc trong R&D toàn cầu.

## A. Câu hỏi mở đầu và fit với vị trí

1. Anh có thể giới thiệu ngắn gọn kinh nghiệm của mình và vì sao anh phù hợp với vị trí C/C++ Cloud RAN Software Engineer tại Ericsson Korea?
2. Trong CV của anh có nhiều kinh nghiệm O-RAN, RF, PHY/MAC và AI-RAN; phần nào liên quan trực tiếp nhất đến Cloud RAN baseband software?
3. Vì sao anh muốn chuyển hoặc phát triển sâu hơn sang Cloud RAN software tại Ericsson?
4. Anh hiểu Cloud RAN khác gì so với RAN truyền thống về kiến trúc, triển khai và yêu cầu phần mềm?
5. Nếu phải tóm tắt 3 năng lực mạnh nhất của anh cho vị trí này, anh sẽ chọn gì?
6. CV của anh nhấn mạnh system integration khá nhiều; anh đánh giá năng lực software development thuần C/C++ của mình ở mức nào?
7. Trong các dự án gần đây, phần nào anh trực tiếp code, phần nào anh tích hợp, và phần nào anh phân tích hệ thống?
8. Anh từng làm việc trong môi trường R&D toàn cầu hoặc phối hợp với đội nước ngoài như thế nào?
9. Ericsson cần người đóng feature gap cho sản phẩm Cloud RAN; anh từng xử lý feature gap hoặc maturity gap trong sản phẩm như thế nào?
10. Anh kỳ vọng đóng góp gì trong 3 tháng đầu nếu gia nhập đội Cloud RAN của Ericsson?

## B. C/C++ và software engineering

11. Anh có thể mô tả kinh nghiệm C và C++ thực tế trong các dự án telecom của mình?
12. Trong CV anh ghi C, C/C++, Python, Bash; tỷ lệ sử dụng C/C++ so với Python trong công việc gần đây là bao nhiêu?
13. Anh từng viết module C/C++ nào cho O-RU, OAI, POTN hoặc hệ thống Linux daemon?
14. Anh có kinh nghiệm với modern C++ ở mức nào, ví dụ C++11/14/17, RAII, smart pointer, move semantics?
15. Khi nào anh chọn C thay vì C++ trong hệ thống telecom real-time?
16. Anh quản lý memory trong C/C++ như thế nào để tránh leak, use-after-free hoặc buffer overflow?
17. Anh từng debug segmentation fault hoặc memory corruption trong hệ thống production chưa? Quy trình của anh là gì?
18. Anh đã dùng công cụ nào như gdb, valgrind, perf, sanitizers, addr2line hoặc core dump analysis?
19. Anh có kinh nghiệm multithreading trong C/C++ không? Hãy mô tả một vấn đề race condition anh từng gặp.
20. Anh xử lý synchronization giữa thread bằng mutex, spinlock, atomic hay lock-free queue trong trường hợp nào?
21. Anh có kinh nghiệm với real-time scheduling policy trên Linux như SCHED_FIFO hoặc CPU affinity không?
22. Trong hệ thống latency-sensitive, anh tối ưu allocation, copy buffer và cache locality như thế nào?
23. Anh hiểu false sharing là gì và nó ảnh hưởng thế nào đến performance của baseband software?
24. Anh từng thiết kế IPC giữa các daemon hoặc process bằng socket, shared memory, message queue hay gRPC chưa?
25. Trong CV có nhắc modular daemon-based architecture; kiến trúc đó gồm những daemon nào và chúng giao tiếp ra sao?
26. Anh từng viết hoặc chỉnh sửa driver-level, PCIe hoặc DPDK-related code chưa?
27. Anh xử lý endian, alignment và packed structure thế nào khi làm việc với protocol message?
28. Anh có kinh nghiệm viết parser hoặc encoder/decoder cho telecom protocol bằng C/C++ không?
29. Anh tổ chức logging trong hệ thống C/C++ real-time như thế nào để không làm ảnh hưởng latency?
30. Anh dùng coding standard nào trong C/C++? MISRA, Google style, internal guideline hay style riêng?
31. Anh review C/C++ code như thế nào để phát hiện lỗi concurrency hoặc performance?
32. Anh từng dùng unit test framework cho C/C++ như GoogleTest, CppUTest hoặc custom test harness chưa?
33. Anh xử lý backward compatibility khi thay đổi interface giữa các module C/C++ như thế nào?
34. Anh có kinh nghiệm build system như Make, CMake, Yocto, Buildroot hoặc cross-compilation không?
35. Nếu một C++ module chạy ổn trong lab nhưng crash ngẫu nhiên trong field, anh sẽ điều tra theo hướng nào?

## C. Linux, performance-critical systems và real-time behavior

36. Anh từng cấu hình CPU isolation, NUMA tuning, hugepages và DPDK acceleration như CV đề cập trong bối cảnh nào?
37. CPU isolation giúp gì cho RAN real-time workload?
38. NUMA ảnh hưởng thế nào đến throughput và latency của baseband processing?
39. Hugepages giúp giảm overhead nào trong packet processing hoặc baseband workload?
40. Anh từng đo latency jitter trên Linux như thế nào?
41. Anh hiểu sự khác nhau giữa throughput optimization và latency optimization trong RAN software như thế nào?
42. Nếu một DU process bị latency spike định kỳ, anh sẽ kiểm tra những thành phần nào?
43. Anh từng sử dụng perf, ftrace, eBPF, top, htop, mpstat, sar hoặc flame graph để phân tích hiệu năng chưa?
44. Anh xử lý thread pinning và IRQ affinity trong hệ thống real-time như thế nào?
45. Anh từng gặp vấn đề packet loss do CPU overload hoặc NIC queue overflow chưa?
46. DPDK phù hợp với phần nào của RAN hoặc fronthaul processing?
47. Anh có kinh nghiệm tuning kernel parameter cho workload telecom không?
48. Anh từng làm việc với containerized RAN hoặc Kubernetes cho workload latency-sensitive chưa?
49. Theo anh Cloud RAN chạy trên COTS server cần quan tâm những yếu tố hardware nào?
50. Anh đánh đổi giữa portability và hardware-specific optimization như thế nào?
51. Khi một optimization cải thiện throughput nhưng làm code phức tạp hơn, anh quyết định thế nào?
52. Anh từng phân tích cache miss hoặc branch misprediction trong C/C++ chưa?
53. Anh có kinh nghiệm vectorization, SIMD hoặc compiler optimization flags không?
54. Anh sẽ đo lường hiệu quả của một thay đổi performance bằng phương pháp nào?
55. Trong môi trường R&D, làm sao anh phân biệt performance issue do software, RF, timing hay configuration?

## D. 5G NR, LTE và wireless fundamentals

56. Anh có thể giải thích kiến trúc 5G NR từ UE đến 5GC ở mức end-to-end không?
57. Anh phân biệt CU, DU và RU như thế nào về chức năng và giao diện?
58. Trong 5G NR, PHY, MAC, RLC, PDCP và RRC đảm nhiệm vai trò gì?
59. Anh giải thích SSB, PDCCH, PDSCH, PUSCH, PUCCH và PRACH như thế nào?
60. Trong CV anh đề cập phát triển hoặc validate SSB, PDCCH, rate matching và IQ injection; anh đã làm cụ thể những gì?
61. Anh hiểu numerology, subcarrier spacing và slot format trong NR như thế nào?
62. MCS adaptation hoạt động dựa trên thông tin nào?
63. HARQ trong 5G NR có vai trò gì và ảnh hưởng thế nào đến throughput/latency?
64. BLER mục tiêu thường được dùng như thế nào trong link adaptation?
65. Anh giải thích CQI, PMI, RI và CSI report trong scheduling như thế nào?
66. PRACH procedure gồm những bước chính nào?
67. UE registration và PDU session establishment diễn ra qua những network function nào trong 5GC?
68. Anh từng debug RRC, NGAP, PFCP hoặc GTP-U message như thế nào?
69. Anh phân biệt FR1 n77, n78, n79 về triển khai thực tế như thế nào?
70. 256-QAM yêu cầu điều kiện RF và channel quality như thế nào?
71. MIMO ảnh hưởng đến scheduler và throughput ra sao?
72. Anh giải thích timing advance và uplink synchronization trong 5G như thế nào?
73. Trong private 5G, yêu cầu khác gì so với public operator network?
74. Anh có kinh nghiệm với COTS UE, OAI UE và USRP B210; khi test, ưu nhược điểm của từng loại là gì?
75. Nếu UE attach được nhưng throughput thấp, anh sẽ kiểm tra những lớp nào?

## E. O-RAN, Cloud RAN và Split 7.2x

76. Anh có thể mô tả O-RAN architecture gồm SMO, Non-RT RIC, Near-RT RIC, CU, DU và RU?
77. O-RAN Split 7.2x chia chức năng PHY giữa DU và RU như thế nào?
78. Vì sao Split 7.2x yêu cầu fronthaul và synchronization rất nghiêm ngặt?
79. Anh từng làm gì trên Picocom PC805 trong O-RU software và Low-PHY integration?
80. Anh có thể mô tả C/U/S/M-Plane trong O-RAN Open Fronthaul?
81. eCPRI khác gì so với CPRI truyền thống?
82. Anh từng debug DU-RU interoperability issue như thế nào?
83. M-Plane dùng NETCONF/YANG để cấu hình những gì cho O-RU?
84. S-Plane liên quan đến PTP/SyncE như thế nào?
85. Trong CV anh đề cập full O-RAN interfaces eCPRI, F1, E1, E2, NG, O1, O2; interface nào anh hiểu sâu nhất?
86. Anh giải thích F1-C, F1-U, E1, E2, NG và O1 ở mức call flow được không?
87. Near-RT RIC và xApp có thể tác động đến scheduler hoặc RAN optimization như thế nào?
88. Non-RT RIC và rApp khác Near-RT RIC ở latency và control loop như thế nào?
89. O1 telemetry và E2 KPM khác nhau ở mục đích và thời gian phản hồi như thế nào?
90. Anh từng tích hợp commercial O-RU với OAI DU/CU như thế nào?
91. Các lỗi phổ biến khi bring-up O-RAN system là gì?
92. Anh kiểm tra O-RU compliance hoặc conformance theo tiêu chí nào?
93. Anh từng làm việc với YANG model trong O-RAN hoặc transport network ra sao?
94. Nếu O-RU báo sync locked nhưng IQ data không ổn định, anh sẽ kiểm tra gì?
95. Theo anh Cloud RAN của Ericsson có điểm khác biệt gì so với open-source OAI-based RAN?

## F. L2, MAC scheduler và resource allocation

96. Anh có thể mô tả vai trò của MAC scheduler trong 5G NR?
97. Scheduler cần cân bằng những mục tiêu nào: throughput, fairness, latency, BLER, QoS hay slice isolation?
98. Anh từng phân tích scheduler trong OpenAirInterface ở mức code như thế nào?
99. Trong CV anh ghi scheduling, HARQ, MCS adaptation và resource allocation; phần nào anh trực tiếp implement?
100. Anh giải thích downlink scheduling flow từ buffer status đến DCI generation như thế nào?
101. Anh giải thích uplink scheduling flow từ BSR/SR đến UL grant như thế nào?
102. QoS flow, DRB và 5QI ảnh hưởng thế nào đến scheduling decision?
103. Scheduler xử lý GBR và non-GBR traffic khác nhau như thế nào?
104. Anh hiểu proportional fair scheduling như thế nào?
105. Khi nào round-robin scheduler không đủ tốt trong 5G?
106. Anh đánh giá cell-edge user trong scheduler như thế nào?
107. BLER cao ảnh hưởng đến scheduler decision và MCS adaptation ra sao?
108. HARQ retransmission có priority thế nào so với new transmission?
109. Anh hiểu resource block allocation type trong NR như thế nào?
110. Scheduler cần tương tác với beam management hoặc MIMO layer selection như thế nào?
111. Trong multi-slice RAN, scheduler cần đảm bảo isolation ra sao?
112. Anh từng dùng reinforcement learning hoặc optimization cho resource allocation; làm sao đưa ý tưởng đó vào scheduler thực tế?
113. Nếu scheduler KPI cho thấy high latency nhưng PRB utilization thấp, nguyên nhân có thể là gì?
114. Nếu throughput thấp nhưng CQI tốt và BLER thấp, anh sẽ nghi ngờ phần nào trong L2/L1?
115. Anh sẽ thiết kế test case nào để validate scheduler feature mới?
116. Anh từng đọc hoặc áp dụng 3GPP TS 38.321 cho MAC chưa?
117. Anh giải thích BSR, SR, PHR và RACH interaction với MAC scheduler như thế nào?
118. Anh có kinh nghiệm với MAC CE không? Hãy nêu ví dụ.
119. Anh sẽ debug một lỗi UE không nhận được DL grant như thế nào?
120. Nếu phải đóng feature gap trong scheduler của Cloud RAN, anh sẽ bắt đầu từ requirement, spec hay code trace?

## G. Debugging bằng traces, KPIs và system logs

121. Anh thường bắt đầu debug một issue RAN từ KPI, trace hay log?
122. Anh từng sử dụng QXDM, Keysight, Wireshark hoặc internal trace tool như thế nào?
123. Anh định nghĩa một bộ KPI tối thiểu để đánh giá RAN performance gồm những gì?
124. Khi throughput giảm đột ngột, anh phân tách nguyên nhân do RF, scheduler, core network hay transport bằng cách nào?
125. Anh từng correlation RF measurement với protocol trace như CV đề cập ra sao?
126. EVM dưới 1.7% trong O-RU validation có ý nghĩa gì?
127. Nếu PRACH fail, anh sẽ kiểm tra các tham số và log nào?
128. Nếu UE registration fail tại NAS hoặc NGAP, anh sẽ đọc call flow như thế nào?
129. Nếu PDU session establishment thành công nhưng user-plane không có traffic, anh kiểm tra những interface nào?
130. Nếu BLER cao ở uplink nhưng downlink tốt, anh sẽ điều tra gì?
131. Nếu PTP lock mất ngẫu nhiên, anh sẽ thu thập bằng chứng nào?
132. Anh xử lý log quá lớn trong hệ thống real-time như thế nào?
133. Anh từng xây dựng telemetry framework qua E2 KPM và O1; anh chọn KPI nào để expose?
134. Anh làm sao đảm bảo KPI có timestamp chính xác khi phân tích cross-layer?
135. Anh từng phát hiện root cause bằng cách kết hợp PHY log, MAC log và RF measurement chưa? Hãy kể một ví dụ.
136. Anh sẽ viết automation để reproduce một bug RAN khó như thế nào?
137. Khi bug chỉ xuất hiện với commercial UE mà không xuất hiện với OAI UE, anh sẽ xử lý ra sao?
138. Khi bug chỉ xuất hiện với một vendor O-RU, anh sẽ phân biệt lỗi implementation và lỗi interoperability thế nào?
139. Anh từng làm post-mortem hoặc RCA cho performance issue chưa?
140. Trong đội global R&D, anh trình bày debug finding như thế nào để đội khác có thể reproduce?

## H. AI/ML cho RAN và operational efficiency

141. CV của anh có nhiều AI/ML cho RAN; anh có thể mô tả một use case có giá trị thực tế nhất?
142. Anh đã xây dựng ML pipeline telemetry ingestion, preprocessing, feature engineering, training và edge deployment như thế nào?
143. Vì sao anh chọn 1D-CNN cho anomaly detection trên KPI/time-series?
144. Khi nào GRU phù hợp hơn CNN cho RAN KPI prediction?
145. XGBoost có ưu điểm gì trong anomaly detection hoặc root-cause analysis?
146. Anh đánh giá mô hình anomaly detection bằng metric nào trong môi trường RAN?
147. Làm sao tránh false alarm quá nhiều trong hệ thống vận hành mạng?
148. Anh xử lý missing data, noisy KPI hoặc timestamp drift trong telemetry như thế nào?
149. TensorFlow Lite INT8 quantization ảnh hưởng gì đến accuracy và latency?
150. Edge inference trên O-RU hoặc near-edge node có giới hạn tài nguyên nào?
151. Federated Learning phù hợp với multi-site O-RAN deployment ở điểm nào?
152. Anh xử lý data privacy và bandwidth khi upload telemetry cho cloud retraining như thế nào?
153. Reinforcement Learning cho scheduler có rủi ro gì khi đưa vào production?
154. Anh sẽ thiết kế guardrail nào cho AI-assisted closed-loop RAN control?
155. Near-RT RIC xApp có thể dùng ML để tối ưu KPI nào?
156. Non-RT RIC rApp có thể hỗ trợ policy hoặc model training như thế nào?
157. Anh từng dùng GNN cho network modeling ở mức nghiên cứu hay prototype? Use case là gì?
158. Làm sao anh chứng minh một AI/ML feature thật sự cải thiện system performance chứ không chỉ là demo?
159. Nếu Ericsson hỏi AI/ML chỉ là nice-to-have, anh sẽ kết nối kinh nghiệm này với Cloud RAN software như thế nào?
160. Anh có thể mô tả một kiến trúc AI-native orchestration framework cho private 5G mà vẫn an toàn cho production?

## I. 3GPP, standards và call flow

161. Anh thường tra cứu 3GPP spec nào khi làm PHY/MAC hoặc call flow?
162. Anh đã dùng TS 38.211, 38.212, 38.213, 38.214, 38.321, 38.331 ở mức nào?
163. Khi spec và implementation khác nhau, anh xử lý thế nào?
164. Anh có thể mô tả UE registration call flow từ RRC setup đến NAS registration accept?
165. Anh có thể mô tả PDU session establishment từ UE đến UPF?
166. Anh giải thích vai trò của AMF, SMF, UPF, NRF, UDM, AUSF và PCF trong Open5GS?
167. Anh từng custom Open5GS ở module nào và vì mục đích gì?
168. Anh từng custom OAI NR-UE, PHY, MAC, CU/DU ở module nào?
169. Anh hiểu sự khác nhau giữa NSA và SA trong 5G như thế nào?
170. Trong private 5G, PLMN, TAC, NSSAI, DNN và APN/DNN configuration thường gây lỗi gì?
171. Anh có thể giải thích RRC state và transition chính trong NR không?
172. Anh từng phân tích security procedure như authentication, NAS security mode hoặc AS security chưa?
173. Anh hiểu QoS architecture của 5G gồm QoS flow, QFI, 5QI và DRB như thế nào?
174. Anh giải thích mapping giữa QoS flow và radio bearer như thế nào?
175. Khi cần validate compliance với 3GPP, anh chuyển requirement thành test case như thế nào?

## J. Transport, synchronization và networking background

176. Kinh nghiệm POTN/OTN/IP/MPLS của anh giúp gì cho Cloud RAN?
177. Anh giải thích PTP BC, OC và TC khác nhau thế nào?
178. SyncE và PTP bổ sung cho nhau như thế nào trong RAN?
179. Anh từng debug IEEE 1588 timing issue trong network thực tế ra sao?
180. Fronthaul latency và jitter ảnh hưởng thế nào đến DU-RU communication?
181. Anh hiểu VLAN, QoS, DSCP hoặc traffic class trong fronthaul/transport network như thế nào?
182. Anh có kinh nghiệm với OSPF-TE, RSVP-TE, GMPLS; những kiến thức này liên quan gì đến network slicing hoặc transport SLA?
183. Anh từng làm NETCONF/RESTCONF/YANG trong transport network; có thể áp dụng thế nào vào O-RAN OAM?
184. Khi packet loss xảy ra trên fronthaul, anh dùng cách nào để xác định lỗi ở network hay application?
185. Anh từng làm bảo mật TLS, AES-256, PQC hoặc QKD; phần nào có thể liên quan đến RAN management plane?

## K. System integration, testing và validation

186. Anh mô tả quy trình bring-up một private 5G/O-RAN platform từ zero đến UE data session thành công?
187. Trong integration, anh ưu tiên kiểm tra thứ tự nào: timing, RF, fronthaul, DU/CU, core hay UE?
188. Anh thiết kế test automation cho system validation như thế nào?
189. Anh từng dùng Keysight VSA/VSG để phân tích IQ và RF performance như thế nào?
190. TM3.1a và TM1.1 traffic model dùng trong bối cảnh test nào?
191. Anh đo throughput benchmarking và KPI analysis theo kịch bản nào?
192. Anh sẽ validate multi-vendor interoperability giữa DU, RU, UE và core như thế nào?
193. Anh xử lý cấu hình phức tạp bằng YANG/CLI/automation script ra sao?
194. Anh từng làm OTA validation; khác gì so với conducted RF test?
195. Khi system test fail nhưng unit test pass, anh sẽ narrowing down issue như thế nào?

## L. Làm việc trong Ericsson, giao tiếp và seniority

196. Anh làm việc bằng tiếng Anh với đội global R&D như thế nào khi có khác biệt múi giờ?
197. Khi có disagreement kỹ thuật giữa đội RF, PHY, MAC và core network, anh điều phối phân tích ra sao?
198. Anh có thể kể một lần anh học nhanh một stack mới như OAI, Open5GS hoặc Picocom SDK để giải quyết vấn đề?
199. Với vai trò senior, anh mentor kỹ sư khác hoặc review technical design như thế nào?
200. Nếu được hỏi "vì sao Ericsson nên chọn anh thay vì một C++ engineer thuần software", anh sẽ trả lời thế nào?

