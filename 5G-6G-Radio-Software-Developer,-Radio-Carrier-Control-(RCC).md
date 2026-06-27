# Ericsson RCC 5G/6G Radio Software Developer - 200 Interview Questions & Suggested Answers

> Candidate: Tuan Le Anh  
> Target role: 5G/6G Radio Software Developer, Radio Carrier Control (RCC), Ericsson Korea  
> Focus areas: RU software, carrier management, beamforming, antenna calibration, interference management, O-RAN, Massive MIMO, mmWave, AI Radio, C/C++, Linux, integration and verification.

## How To Use

- Practice answering in English, because the interview will likely test both technical depth and communication.
- Keep answers concise: 60-120 seconds for normal questions, 2-3 minutes for deep technical questions.
- Use your CV examples: GigaLane O-RAN platform, Picocom PC805, OAI/Open5GS, PTP/SyncE, eCPRI, RF validation, AI-RAN telemetry, HanWool POTN/PTP, Kyung Hee research.
- When you do not know Ericsson-specific implementation details, answer with principles, assumptions, and how you would investigate.

---

## 1. Motivation, Role Fit, And Career Story

### 1. Tell us about yourself.

**Suggested answer:**  
I am a senior telecom R&D engineer with experience across 5G NR, O-RAN, RF/PHY validation, Linux-based system software, and AI-RAN research. Recently at GigaLane, I worked on private 5G and O-RAN platforms integrating NR-UE, CU/DU, 5G Core, commercial O-RU, PTP timing, eCPRI fronthaul, and AI telemetry. Before that, I worked on POTN/OTN control plane, PTP synchronization, NETCONF/YANG, and secure transport systems. My PhD and postdoctoral research focused on wireless resource allocation, LTE/5G systems, and optimization. I believe this background matches Ericsson RCC because the role requires both radio system understanding and hands-on software development for RU products.

### 2. Why are you interested in Ericsson RCC?

**Suggested answer:**  
Ericsson is one of the leading companies in radio access networks, and RCC works on core RU software areas such as carrier management, beamforming, antenna calibration, interference management, and 5G/6G evolution. My experience in O-RAN Split 7.2x, RU bring-up, RF calibration, PHY/MAC analysis, and AI-RAN telemetry is closely aligned. I want to contribute to production-grade radio software at global scale, not only prototypes, and Ericsson is a strong environment for that.

### 3. Why do you want to move from your current role?

**Suggested answer:**  
My current work has given me strong hands-on exposure to O-RAN integration, RF validation, and AI-RAN research. The next step I want is to work in a larger global R&D organization where radio software is developed at product scale, with mature engineering processes, deeper architecture ownership, and long-term 5G/6G roadmap impact. Ericsson RCC fits that direction very well.

### 4. What makes you a strong candidate for this role?

**Suggested answer:**  
I bring a combination of radio domain knowledge, software implementation, integration experience, and research capability. I have worked with 5G NR PHY/MAC, O-RAN Split 7.2x, eCPRI, PTP/SyncE, OAI/Open5GS, RF measurements, C/C++/Python/Linux, and AI-based telemetry analysis. I can contribute in requirements analysis, design, integration, debugging, verification, and documentation, which are all part of the RCC role.

### 5. What is your biggest technical strength?

**Suggested answer:**  
My biggest strength is cross-layer debugging and system integration. I can analyze issues from RF measurements and PHY behavior up to MAC scheduling, fronthaul timing, core network signaling, and Linux system performance. This is useful in RU software because many problems are not isolated to one layer.

### 6. What is one technical weakness you are improving?

**Suggested answer:**  
Although I have strong 5G/O-RAN and system integration experience, I want to deepen my product-level implementation experience in Ericsson-specific RU software architecture, especially in large-scale carrier control and advanced beamforming software. I usually close this gap by studying existing architecture, reading code carefully, asking focused questions, and contributing first to well-scoped modules.

### 7. How does your PhD background help in an industrial software role?

**Suggested answer:**  
My PhD trained me to analyze complex systems, model performance trade-offs, read specifications, design algorithms, and validate results rigorously. In industry, this helps me understand 3GPP/O-RAN requirements, investigate system issues, evaluate design alternatives, and communicate technical reasoning clearly. I also have practical software and integration experience, so I can connect research thinking with implementation.

### 8. Why should Ericsson hire you instead of a pure embedded software engineer?

**Suggested answer:**  
A pure embedded engineer may be strong in low-level implementation, but RU software also requires radio system understanding. I can combine C/C++/Linux software skills with 5G NR PHY/MAC, RF calibration, O-RAN fronthaul, synchronization, and KPI analysis. That helps reduce debugging time and improves design decisions because I understand both the software and radio behavior.

### 9. How do you define success in this role after one year?

**Suggested answer:**  
After one year, I would like to be a reliable contributor to RCC software development, able to own features or components from requirement analysis to design, implementation, integration, verification, and documentation. I would also like to contribute improvements to debugging, automation, and AI-assisted development workflows.

### 10. What do you know about Ericsson?

**Suggested answer:**  
Ericsson is a global leader in telecom infrastructure, especially RAN, core network, cloud RAN, and 5G deployment. Ericsson has strong radio product lines and contributes to 3GPP standardization and global operator networks. The company is also investing in 6G, AI-native networks, energy efficiency, and programmable radio access networks, which align with my interests.

### 11. What do you understand about the RCC team?

**Suggested answer:**  
From the job description, RCC is part of the Radio Unit software organization and focuses on carrier control capabilities. The team develops software running on Radio Units and works across requirements, architecture, design, integration, verification, simulation, tooling, lifecycle support, and documentation. Core technical areas include carrier management, beamforming, antenna calibration, interference management, Massive MIMO, mmWave, Classic Radio, O-RAN, and energy efficiency.

### 12. Which part of the job description matches your experience most strongly?

**Suggested answer:**  
The strongest matches are RU software integration and verification, O-RAN Split 7.2x, RF/PHY validation, Linux-based development, and AI-RAN telemetry. At GigaLane, I worked on O-RU platform integration, Picocom PC805 bring-up, CU/DU/RU interoperability, PTP/eCPRI validation, RF calibration, and AI-based anomaly detection.

### 13. Which part of the role is new for you?

**Suggested answer:**  
Ericsson's internal RCC implementation and product-specific carrier control architecture are new for me. However, the underlying concepts such as carrier configuration, synchronization, RF calibration, PHY/MAC behavior, and RU integration are familiar. I would ramp up by studying internal design documents, code structure, test cases, and product requirements.

### 14. What type of work environment helps you perform best?

**Suggested answer:**  
I perform best in an engineering environment with clear technical ownership, open technical discussion, strong code review, good documentation, and practical lab access. I also like teams that value continuous improvement because integration and verification workflows can always be improved with automation and better tooling.

### 15. How do you handle working in a global team?

**Suggested answer:**  
I have worked in Korea for many years and collaborated with people from different technical and cultural backgrounds. I try to communicate clearly, document assumptions, confirm action items, and share evidence such as logs, traces, measurement results, and test reports. For global teams, clarity and follow-up are very important.

### 16. How comfortable are you communicating in English?

**Suggested answer:**  
I am comfortable using English for technical discussion, documentation, research papers, emails, and meetings. I have written publications and technical documents in English. In interviews and meetings, I focus on clear structure: context, problem, analysis, result, and next step.

### 17. How comfortable are you working in Korea?

**Suggested answer:**  
I have lived and worked in Korea for many years, completed my PhD at Kyung Hee University, and currently hold an F5 permanent visa. I am comfortable with Korean work culture, and I also have basic Korean language ability through KIIP Level 3.

### 18. What motivates you technically?

**Suggested answer:**  
I am motivated by complex radio and network systems where software, algorithms, hardware, and real-time constraints interact. I like solving problems that require both theoretical understanding and hands-on debugging, such as PHY/RF performance, synchronization, and AI-based network optimization.

### 19. What is your long-term career goal?

**Suggested answer:**  
I want to become a strong technical expert in 5G/6G radio software and AI-native RAN systems. Long term, I would like to contribute to architecture and advanced features for programmable, energy-efficient, and intelligent radio networks.

### 20. Why are you a good fit for 5G/6G radio software rather than only network research?

**Suggested answer:**  
My career has evolved from research into practical system development. I have hands-on experience with OAI, Open5GS, O-RU integration, RF validation, PTP timing, eCPRI, Linux tuning, and test automation. This allows me to work close to product software while still using research skills for advanced 5G/6G topics such as AI-RAN and resource optimization.

---

## 2. C/C++, Linux, And System Software

### 21. How strong is your C/C++ experience?

**Suggested answer:**  
I have used C and C++ in telecom system software, protocol implementation, Linux daemons, sockets, IPC, PTP modules, OAM utilities, and RAN stack analysis. I am comfortable reading large C/C++ codebases, debugging with logs and gdb, handling memory and concurrency issues, and integrating software with Linux-based platforms.

### 22. What C++ features do you use most often?

**Suggested answer:**  
I commonly use classes, RAII, STL containers, smart pointers, references, const correctness, templates when needed, and exception-safe resource handling. In telecom or embedded-style software, I also pay attention to deterministic behavior, memory ownership, and avoiding unnecessary dynamic allocation in time-critical paths.

### 23. Explain RAII and why it is useful.

**Suggested answer:**  
RAII means Resource Acquisition Is Initialization. A resource such as memory, file descriptor, mutex, or socket is tied to an object's lifetime. When the object goes out of scope, the destructor releases the resource automatically. This reduces leaks and makes error paths safer, especially in complex system code.

### 24. What is the difference between `unique_ptr` and `shared_ptr`?

**Suggested answer:**  
`unique_ptr` expresses exclusive ownership and has low overhead. It should be the default when only one owner exists. `shared_ptr` expresses shared ownership with reference counting, but it has overhead and can create cycles if used carelessly. In system software, I prefer clear ownership and use `shared_ptr` only when shared lifetime is truly needed.

### 25. How do you avoid memory leaks in C/C++?

**Suggested answer:**  
In C++, I use RAII, smart pointers, containers, and clear ownership rules. In C, I use consistent allocation/freeing patterns, cleanup labels for error paths, and tools such as Valgrind, AddressSanitizer, or static analysis when available. I also review ownership at API boundaries.

### 26. How do you debug a segmentation fault?

**Suggested answer:**  
I reproduce the issue, collect core dump or gdb backtrace, inspect the crashing instruction and variables, check recent logs, and identify whether it is null pointer, use-after-free, buffer overflow, stack corruption, or race condition. If needed, I run with ASan or Valgrind and add targeted instrumentation.

### 27. What is a race condition?

**Suggested answer:**  
A race condition occurs when program behavior depends on timing between threads or processes accessing shared state. For example, one thread may read data while another modifies it without synchronization. It can cause intermittent failures, corrupted state, or crashes. I address it with mutexes, atomics, lock-free design only when justified, and clear ownership.

### 28. How do you choose between mutex and atomic?

**Suggested answer:**  
I use atomics for simple independent variables such as flags, counters, or state transitions where memory ordering is well understood. I use mutexes when multiple fields must be updated consistently or when the critical section is more complex. Correctness is more important than premature optimization.

### 29. What is deadlock and how do you prevent it?

**Suggested answer:**  
Deadlock occurs when threads wait forever for resources held by each other. I prevent it by using consistent lock ordering, minimizing lock scope, avoiding calling external code while holding locks, using timeouts when appropriate, and documenting lock hierarchy in complex modules.

### 30. What Linux tools do you use for debugging?

**Suggested answer:**  
I use gdb, strace, ltrace, tcpdump, Wireshark, perf, top/htop, taskset, numactl, journalctl, dmesg, iproute2 tools, and custom logs. For RAN and O-RAN systems, I also use protocol traces, QXDM, Keysight tools, and RF measurements.

### 31. What is a daemon in Linux?

**Suggested answer:**  
A daemon is a background process that provides a service, often started by systemd. In telecom systems, daemons may handle OAM, telemetry, protocol control, synchronization, or hardware monitoring. Good daemon design includes clear logging, signal handling, watchdog integration, configuration management, and recovery behavior.

### 32. How do you design a reliable Linux daemon?

**Suggested answer:**  
I define clear responsibilities, configuration loading, startup checks, structured logging, signal handling, graceful shutdown, health monitoring, retry logic for external dependencies, and safe IPC. I also ensure observability through metrics or status commands and add automated tests for critical paths.

### 33. What IPC mechanisms have you used?

**Suggested answer:**  
I have used sockets, message queues, shared memory concepts, pipes, and file-based or CLI control interfaces. For telecom systems, socket-based IPC and structured message interfaces are common because they support modular daemons and distributed components.

### 34. When would you use TCP vs UDP?

**Suggested answer:**  
TCP is useful when reliable ordered delivery is required, such as control messages, configuration, or management. UDP is useful for low-latency or custom transport where the application handles loss or timing, such as some telemetry or real-time data paths. The choice depends on reliability, latency, ordering, and protocol requirements.

### 35. What is zero-copy and why is it useful?

**Suggested answer:**  
Zero-copy reduces unnecessary memory copies between user space, kernel, and hardware buffers. It improves throughput and lowers CPU usage, which is important in high-performance data planes such as fronthaul or packet processing. DPDK is one example of a framework designed for fast packet I/O.

### 36. What is DPDK?

**Suggested answer:**  
DPDK is a set of libraries and drivers for fast packet processing in user space. It bypasses much of the kernel network stack, uses hugepages, polling, CPU pinning, and optimized NIC access. In RAN systems, DPDK can help with low-latency deterministic data paths.

### 37. Why are hugepages useful?

**Suggested answer:**  
Hugepages reduce TLB misses by using larger memory pages. In packet processing or real-time workloads, they improve memory access efficiency and reduce overhead. They are commonly used with DPDK and high-throughput user-space networking.

### 38. What is CPU isolation?

**Suggested answer:**  
CPU isolation reserves cores for real-time or latency-sensitive tasks by reducing scheduler interference from general system processes. In RAN systems, CPU isolation can help maintain deterministic PHY/MAC processing, fronthaul handling, and timing-sensitive workloads.

### 39. What is NUMA and why does it matter?

**Suggested answer:**  
NUMA means Non-Uniform Memory Access. On multi-socket or multi-node systems, memory access latency depends on where memory is allocated relative to the CPU core. For high-performance RAN workloads, binding threads, memory, and NIC interrupts to the right NUMA node can reduce latency and improve throughput.

### 40. How do you investigate high CPU usage in a Linux process?

**Suggested answer:**  
I identify the process and thread using top/htop or pidstat, check logs and workload, use perf to find hot functions, inspect thread affinity, interrupts, and packet rates, and compare behavior with baseline. If it is a real-time process, I also check scheduling, CPU isolation, and memory allocation.

### 41. How do you investigate memory growth in a long-running process?

**Suggested answer:**  
I monitor RSS and heap usage over time, correlate with traffic or events, check logs for repeated allocation paths, use Valgrind, ASan, heap profiling, or custom counters, and review ownership rules. I also distinguish real leaks from caching or fragmentation.

### 42. What is the difference between process and thread?

**Suggested answer:**  
A process has its own address space and resources. Threads run within a process and share memory and file descriptors. Threads are lighter but require synchronization. Processes provide better isolation but IPC is usually more expensive.

### 43. How do you handle real-time constraints in Linux?

**Suggested answer:**  
I reduce jitter through CPU isolation, real-time scheduling if allowed, IRQ affinity, NUMA tuning, avoiding blocking operations in critical paths, preallocating memory, using lock discipline, hugepages, and careful logging. I also measure latency instead of assuming the system is deterministic.

### 44. What is `epoll` used for?

**Suggested answer:**  
`epoll` is a Linux I/O event notification mechanism used to efficiently monitor many file descriptors. It is useful for scalable network servers or daemons that handle many sockets without creating one blocking thread per connection.

### 45. How do you structure logs for debugging complex systems?

**Suggested answer:**  
I include timestamp, module, severity, correlation ID or UE/session ID when relevant, state transition, key parameters, and error codes. For RAN systems, logs should be aligned with traces and measurements so we can correlate events across PHY, MAC, fronthaul, and core.

### 46. How do you write testable C/C++ code?

**Suggested answer:**  
I separate pure logic from hardware or OS dependencies, define clear interfaces, use dependency injection where practical, keep functions focused, and add unit tests for state machines and parsers. For integration-heavy telecom code, I also create simulation or mock interfaces.

### 47. How do you approach code review?

**Suggested answer:**  
I check correctness, requirements coverage, error handling, thread safety, ownership, performance impact, maintainability, and test coverage. I try to ask questions with evidence and suggest practical improvements, not just style comments.

### 48. What is your approach to refactoring legacy C/C++ code?

**Suggested answer:**  
I first understand behavior and add tests or logging if missing. Then I refactor in small steps, preserving behavior, simplifying ownership and interfaces, and avoiding broad changes without need. In telecom products, stability is critical, so refactoring must be controlled.

### 49. How do you handle endian issues?

**Suggested answer:**  
I identify whether fields are host order or network order, use standard conversion functions like `htons`, `htonl`, `ntohs`, `ntohl`, and avoid direct casting of packed protocol data when alignment or endian may be unsafe. Protocol structures should be parsed explicitly.

### 50. What is your experience with build systems?

**Suggested answer:**  
I have worked with Linux-based build environments, Make/CMake-style builds, Yocto/Buildroot concepts, and open-source stacks such as OAI and Open5GS. I am comfortable investigating build errors, dependencies, compiler flags, cross-compilation issues, and deployment packaging.

---

## 3. 5G NR, RU Software, And O-RAN

### 51. Explain the 5G RAN architecture at a high level.

**Suggested answer:**  
5G RAN consists of gNB functions that may be split into CU, DU, and RU. The CU handles higher-layer protocols such as SDAP, PDCP, and RRC, and can be separated into CU-CP and CU-UP. The DU handles RLC, MAC, and high-PHY. The RU handles low-PHY and RF functions. Interfaces include F1 between CU and DU, fronthaul between DU and RU, and NG between RAN and 5G Core.

### 52. What is a Radio Unit?

**Suggested answer:**  
A Radio Unit is the part of the RAN close to the antenna and RF chain. It handles RF transmission and reception, digital front-end processing, low-PHY functions depending on the split, synchronization, beamforming support, calibration, and fronthaul communication with the DU.

### 53. What is O-RAN Split 7.2x?

**Suggested answer:**  
O-RAN Split 7.2x is a functional split between DU and RU where high-PHY remains mainly in the DU and low-PHY/RF functions are in the O-RU. It uses the Open Fronthaul interface over eCPRI with C-plane, U-plane, S-plane, and M-plane. It enables multi-vendor DU/RU interoperability but requires strict timing and detailed profile alignment.

### 54. What are C-plane and U-plane in O-RAN fronthaul?

**Suggested answer:**  
C-plane carries control information such as section descriptions, scheduling, beam IDs, and resource mapping. U-plane carries user IQ data. Correct alignment between C-plane and U-plane is essential because the RU must know how to process the IQ samples for each symbol, PRB, antenna, and beam.

### 55. What is S-plane?

**Suggested answer:**  
S-plane provides synchronization information, typically based on PTP and SyncE, so DU and RU can maintain accurate time and frequency alignment. This is essential for OFDM symbol timing, TDD switching, beamforming, and multi-RU coordination.

### 56. What is M-plane?

**Suggested answer:**  
M-plane is the management plane for O-RAN, commonly using NETCONF/YANG. It handles configuration, software management, fault management, performance management, and operational state. In my work, I contributed to OAM, M-plane, and provisioning modules.

### 57. What is eCPRI?

**Suggested answer:**  
eCPRI is a packet-based fronthaul protocol used to transport radio data and control information over Ethernet/IP networks. Compared with traditional CPRI, it is more flexible and efficient but requires careful synchronization, latency, and packet handling.

### 58. What O-RAN interfaces have you worked with?

**Suggested answer:**  
I have worked with or integrated systems involving eCPRI Open Fronthaul, F1, E1, E2, NG, O1, and O2 concepts. My strongest practical experience is with DU/RU integration, eCPRI, M-plane/OAM, E2 KPM telemetry, Open5GS core integration, and OAI RAN stack customization.

### 59. What is Near-RT RIC?

**Suggested answer:**  
Near-RT RIC is an O-RAN controller for near-real-time RAN optimization, typically operating in the 10 ms to 1 s timescale. It hosts xApps that can use E2 interface data and control policies to optimize mobility, interference, resource allocation, or QoS.

### 60. What is Non-RT RIC?

**Suggested answer:**  
Non-RT RIC operates at a longer timescale, usually above one second, and is part of the SMO framework. It supports policy management, AI/ML model training, analytics, and rApps. It can provide guidance to Near-RT RIC and support AI-native network optimization.

### 61. What is E2 interface used for?

**Suggested answer:**  
The E2 interface connects Near-RT RIC to RAN nodes such as CU, DU, or sometimes O-RAN components. It enables telemetry, indication messages, control, and policy interaction through service models such as KPM. I used E2 KPM concepts for AI-RAN telemetry exposing PHY/MAC KPIs and scheduler metrics.

### 62. What is O1 interface used for?

**Suggested answer:**  
O1 is used for management, configuration, performance monitoring, and fault management between SMO and O-RAN network functions. It often uses NETCONF/YANG, VES, or related management technologies.

### 63. What is O2 interface?

**Suggested answer:**  
O2 connects SMO with O-Cloud infrastructure management. It supports deployment, lifecycle management, and resource orchestration of cloudified RAN functions. It is more infrastructure-focused than O1.

### 64. What is carrier management in RU software?

**Suggested answer:**  
Carrier management controls radio carriers configured on the RU, including frequency, bandwidth, numerology, antenna mapping, power settings, activation state, and interaction with RF chains and fronthaul resources. It must coordinate with timing, calibration, and resource mapping.

### 65. What could go wrong in carrier activation?

**Suggested answer:**  
Possible issues include invalid configuration, frequency or bandwidth mismatch, unsupported numerology, timing not locked, RF chain not calibrated, fronthaul C/U-plane mismatch, missing beam configuration, or hardware resource conflict. I would debug by checking configuration, state machine logs, timing status, RF status, and fronthaul traces.

### 66. What is numerology in 5G NR?

**Suggested answer:**  
Numerology defines subcarrier spacing and slot duration. For example, 15 kHz, 30 kHz, 60 kHz, and higher spacings are used depending on frequency range and deployment. Higher subcarrier spacing gives shorter slots and can support lower latency but changes timing and bandwidth configuration.

### 67. What is bandwidth part?

**Suggested answer:**  
A bandwidth part is a subset of the carrier bandwidth configured for a UE with specific numerology and parameters. It allows efficient use of spectrum and UE power saving. In implementation, BWP configuration affects scheduling, resource allocation, and control channel mapping.

### 68. What is SSB?

**Suggested answer:**  
SSB stands for Synchronization Signal Block. It contains PSS, SSS, and PBCH and allows UEs to detect the cell, synchronize, and obtain basic system information. In my work, I developed and validated PHY/L1 features including SSB behavior.

### 69. What is PDCCH?

**Suggested answer:**  
PDCCH is the Physical Downlink Control Channel. It carries DCI, which tells the UE about downlink or uplink scheduling, resource allocation, MCS, HARQ information, and other control information. PDCCH configuration and decoding are critical for successful data transmission.

### 70. What is PDSCH?

**Suggested answer:**  
PDSCH is the Physical Downlink Shared Channel. It carries user data and some system information. Its performance depends on scheduling, MCS, channel estimation, HARQ, beamforming, and RF quality.

### 71. What is PUSCH?

**Suggested answer:**  
PUSCH is the Physical Uplink Shared Channel, used by the UE to transmit uplink user data and sometimes control information. It depends on uplink scheduling, power control, timing advance, MCS, and channel conditions.

### 72. What is PRACH?

**Suggested answer:**  
PRACH is the Physical Random Access Channel used by UEs for initial access and timing alignment. In O-RU validation, PRACH testing is important because it verifies uplink detection, timing, and RU/DU coordination. I performed PRACH testing and correlated RF results with Keysight measurements.

### 73. What is HARQ?

**Suggested answer:**  
HARQ combines error detection, retransmission, and soft combining to improve reliability. In 5G NR, HARQ timing and process management affect throughput and latency. I have analyzed HARQ behavior in PHY/MAC processing and scheduler performance.

### 74. What is MCS adaptation?

**Suggested answer:**  
MCS adaptation selects modulation and coding based on channel quality, BLER target, and scheduler policy. Good adaptation balances throughput and reliability. If MCS is too high, BLER increases; if too low, spectral efficiency is wasted.

### 75. What is BLER and why is it important?

**Suggested answer:**  
BLER is Block Error Rate. It measures the percentage of transport blocks decoded incorrectly. It is a key KPI for link adaptation, RF performance, and scheduler tuning. High BLER can indicate poor channel quality, wrong MCS, interference, synchronization issues, or RF impairment.

### 76. What is EVM?

**Suggested answer:**  
EVM is Error Vector Magnitude, a measure of modulation quality. Lower EVM means transmitted symbols are closer to ideal constellation points. It is important for RF validation. In my O-RU validation work, we achieved less than 1.7% EVM and correlated results with Keysight measurements.

### 77. What is IQ imbalance?

**Suggested answer:**  
IQ imbalance occurs when the in-phase and quadrature components have amplitude or phase mismatch. It can degrade EVM, cause image leakage, and reduce demodulation performance. Calibration and compensation are required in RF/PHY systems.

### 78. What is rate matching?

**Suggested answer:**  
Rate matching adapts encoded bits to the available physical channel resources. It includes puncturing, repetition, and interleaving depending on coding and resource allocation. In 5G NR, correct rate matching is essential for successful decoding.

### 79. What is massive MIMO?

**Suggested answer:**  
Massive MIMO uses a large number of antenna elements to improve capacity, coverage, and spatial multiplexing. It relies on beamforming, channel estimation, calibration, and efficient signal processing. RU software must support antenna mapping, calibration, beam control, and timing consistency.

### 80. What is beamforming?

**Suggested answer:**  
Beamforming adjusts phase and amplitude across antenna elements to direct energy toward a desired direction or user. It improves coverage, capacity, and interference management. In RU software, beamforming requires correct beam weights, calibration, synchronization, and coordination with scheduler and fronthaul control.

### 81. What is antenna calibration?

**Suggested answer:**  
Antenna calibration compensates for amplitude, phase, timing, and RF chain differences across antenna paths. It is essential for accurate beamforming and MIMO performance. Without calibration, beams may point incorrectly or lose gain.

### 82. What is interference management?

**Suggested answer:**  
Interference management includes detecting, avoiding, reducing, or coordinating interference between cells, carriers, beams, or users. Techniques may include power control, scheduling, beam coordination, ICIC/eICIC concepts, dynamic spectrum allocation, and AI-based optimization.

### 83. What is mmWave and why is it challenging?

**Suggested answer:**  
mmWave uses high-frequency spectrum with large bandwidth, but it has higher path loss, blockage sensitivity, and stronger need for beamforming. RU software must support fast beam management, calibration, high bandwidth processing, and tight RF performance control.

### 84. What is FR1 and FR2?

**Suggested answer:**  
FR1 covers lower frequency 5G bands below 7.125 GHz, such as n77, n78, and n79. FR2 covers mmWave bands. My hands-on work includes FR1 bands n77/n78/n79 with SISO/MIMO and up to 256-QAM.

### 85. What is 256-QAM?

**Suggested answer:**  
256-QAM is a high-order modulation with 8 bits per symbol. It improves throughput when channel quality is good but requires better SNR and lower EVM than lower-order modulation. RF quality and link adaptation are important for stable 256-QAM performance.

### 86. What is TDD?

**Suggested answer:**  
TDD uses the same frequency band for downlink and uplink separated in time. It requires accurate timing and switching between DL and UL. In O-RAN and RU systems, TDD pattern alignment between DU and RU is critical.

### 87. What is timing advance?

**Suggested answer:**  
Timing advance adjusts UE uplink transmission timing so signals arrive at the gNB aligned with the expected time window. It is important for uplink orthogonality and PRACH/PUSCH reception.

### 88. What is the difference between CU, DU, and RU?

**Suggested answer:**  
CU handles higher-layer control and user-plane functions such as RRC, PDCP, and SDAP. DU handles real-time lower layers such as RLC, MAC, and high-PHY. RU handles low-PHY, RF, antenna, and fronthaul functions. The split allows flexible deployment and scaling.

### 89. What is OpenAirInterface?

**Suggested answer:**  
OpenAirInterface is an open-source implementation of 4G/5G RAN and core components. I used and customized OAI NR-UE, PHY, MAC, CU/DU components to enable UE registration, PDU session establishment, and integration with commercial O-RUs.

### 90. What is Open5GS?

**Suggested answer:**  
Open5GS is an open-source 4G/5G core network implementation. I worked with AMF, SMF, UPF, NRF, UDM, AUSF, and PCF functions to support full 5G core integration, UE registration, and PDU sessions in private 5G testbeds.

---

## 4. Integration, Verification, And Debugging

### 91. How do you approach RU bring-up?

**Suggested answer:**  
I start with hardware and boot status, firmware/software versions, Linux drivers, network configuration, timing lock, M-plane connectivity, fronthaul link status, carrier configuration, RF chain status, and basic TX/RX tests. Then I move to DU/RU interoperability, C/U-plane validation, PRACH, SSB, throughput, and RF KPIs.

### 92. How do you debug DU-RU interoperability issues?

**Suggested answer:**  
I check O-RAN profile compatibility, M-plane configuration, PTP/SyncE lock, VLAN/IP/MTU, eCPRI packet flow, C-plane section parameters, U-plane IQ format, compression settings, numerology, TDD pattern, and logs on both sides. I also use packet captures and RF measurements to isolate the failing layer.

### 93. What tools do you use for protocol debugging?

**Suggested answer:**  
I use Wireshark, tcpdump, QXDM, OAI logs, Open5GS logs, DU/RU logs, gdb, system logs, and vendor diagnostic tools. For RF/PHY validation, I use Keysight VSA/VSG and IQ analysis when available.

### 94. How do you debug a UE registration failure?

**Suggested answer:**  
I check UE RF synchronization, SSB detection, RACH procedure, RRC connection, NAS registration, NGAP messages, AMF/UDM/AUSF authentication, and core network configuration. I correlate UE logs, RAN logs, and core logs to identify the failing stage.

### 95. How do you debug PDU session establishment failure?

**Suggested answer:**  
I check NAS session messages, SMF selection, UPF connectivity, DNN/S-NSSAI configuration, PFCP session setup, GTP-U tunnel, IP allocation, routing, and firewall rules. In my OAI/Open5GS work, this was a key part of end-to-end private 5G validation.

### 96. How do you debug low throughput?

**Suggested answer:**  
I check RF conditions, MCS, BLER, HARQ retransmissions, scheduler allocation, PRB usage, UE capability, MIMO rank, CPU load, fronthaul packet loss, timing issues, core network bottleneck, and transport path. I compare each KPI against expected baseline.

### 97. How do you debug high BLER?

**Suggested answer:**  
I check SNR, EVM, interference, MCS selection, channel estimation, timing alignment, synchronization lock, RF calibration, uplink power control, and HARQ behavior. If the issue appears after integration, I also verify numerology, bandwidth, and IQ format.

### 98. How do you debug eCPRI packet loss?

**Suggested answer:**  
I check NIC statistics, switch counters, MTU, VLAN, QoS, PTP timing, CPU load, DPDK RX/TX drops, buffer sizes, IRQ affinity, and packet capture. I also verify whether loss happens on C-plane, U-plane, or management traffic.

### 99. How do you validate PTP synchronization?

**Suggested answer:**  
I check grandmaster status, boundary/ordinary clock state, offset from master, frequency lock, SyncE status, log messages, hardware timestamping, and stability over time. For radio systems, I also correlate timing status with RF behavior and fronthaul stability.

### 100. What is the difference between PTP and SyncE?

**Suggested answer:**  
PTP provides time and phase synchronization using timestamped packets. SyncE provides frequency synchronization at the Ethernet physical layer. In radio networks, they are often used together: SyncE for stable frequency and PTP for phase/time alignment.

### 101. What is IEEE 1588?

**Suggested answer:**  
IEEE 1588 is the Precision Time Protocol standard. It synchronizes clocks across packet networks using timestamped messages. I developed and worked with PTP modules including boundary clock, ordinary clock, and transparent clock concepts in transport systems.

### 102. What is a boundary clock?

**Suggested answer:**  
A boundary clock has multiple PTP ports and participates in synchronization as a slave on one port and master on others. It helps distribute timing across network segments and reduce accumulated timing error.

### 103. What is a transparent clock?

**Suggested answer:**  
A transparent clock measures residence time of PTP packets through a network device and updates correction fields. This helps downstream clocks compensate for packet delay variation.

### 104. How do you validate RF performance?

**Suggested answer:**  
I validate RF performance using measurements such as EVM, output power, spectrum mask, ACLR, frequency error, IQ imbalance, PRACH detection, throughput, BLER, and OTA behavior. I correlate instrument measurements with system logs and PHY KPIs.

### 105. How do you validate an O-RU before integration with DU?

**Suggested answer:**  
I check boot status, firmware version, M-plane access, timing lock, RF chain calibration, basic carrier configuration, TX/RX path, alarms, software logs, and standalone RF tests if available. Then I move to DU interoperability.

### 106. What is test automation useful for in RU development?

**Suggested answer:**  
Test automation reduces repetitive manual work, improves regression coverage, speeds up bring-up, and makes results reproducible. In my work, I developed OAM/CLI utilities, monitoring tools, and automation for configuration, telemetry, and validation.

### 107. What would you automate first in a radio lab?

**Suggested answer:**  
I would automate environment setup checks, software version collection, timing status, carrier configuration, basic call flow, KPI collection, RF measurement triggering, and result reporting. These provide high value because they are repeated often during integration.

### 108. How do you write a good test report?

**Suggested answer:**  
A good test report includes objective, setup, software/hardware versions, configuration, test steps, expected result, actual result, logs/traces, KPI summary, pass/fail criteria, and issue analysis. It should be reproducible by another engineer.

### 109. How do you handle a bug that appears only sometimes?

**Suggested answer:**  
I collect timing, logs, traces, system load, and environment state for each occurrence. I try to increase reproducibility by controlling variables, adding instrumentation, running stress tests, and checking for race conditions, timing jitter, packet loss, or uninitialized state.

### 110. How do you prioritize bugs?

**Suggested answer:**  
I prioritize based on customer impact, severity, reproducibility, affected scope, safety or network stability risk, and release timeline. Blocking integration or product-critical issues come first. I also consider whether a workaround exists.

### 111. How do you handle integration with vendor software stacks?

**Suggested answer:**  
I first understand the vendor API, configuration model, logs, supported profiles, and known limitations. Then I create a controlled integration plan, validate one interface at a time, document assumptions, and isolate whether issues come from our code, vendor stack, hardware, or configuration.

### 112. What is your experience with Picocom PC805?

**Suggested answer:**  
I worked on O-RAN Split 7.2x O-RU platform integration on the Picocom PC805, focusing on SoC-side software customization, platform bring-up, Low-PHY/CU-plane/OAM integration, RF/PHY tuning, PTP/SyncE synchronization, and eCPRI validation.

### 113. How do you debug a timing issue in O-RAN fronthaul?

**Suggested answer:**  
I check PTP state, SyncE lock, offset and frequency stability, DU/RU time alignment, packet timestamping, TDD pattern, symbol timing, fronthaul latency, and whether C-plane messages arrive before the required deadline. I correlate timing logs with packet captures and RF symptoms.

### 114. What is packet delay variation and why does it matter?

**Suggested answer:**  
Packet delay variation is variation in packet arrival time. In fronthaul, too much variation can cause late packets, buffer underrun/overrun, or symbol processing errors. It is critical for real-time RU operation.

### 115. How do you verify C-plane/U-plane alignment?

**Suggested answer:**  
I compare C-plane section information with U-plane IQ packets for frame, subframe, slot, symbol, PRB range, antenna/port, compression settings, and timing. Packet captures and DU/RU logs are useful for checking alignment.

### 116. How do you verify M-plane configuration?

**Suggested answer:**  
I check NETCONF session, YANG model compatibility, datastore values, operational state, alarms, carrier/resource configuration, timing configuration, and whether changes are applied to the actual hardware or software state.

### 117. What is NETCONF?

**Suggested answer:**  
NETCONF is a network management protocol used to install, modify, delete, and retrieve configuration and operational data. It commonly uses XML and YANG models. It is widely used in O-RAN M-plane and transport network management.

### 118. What is YANG?

**Suggested answer:**  
YANG is a data modeling language used to define configuration and operational data for network devices. It provides structured schemas for NETCONF or RESTCONF management interfaces.

### 119. What is RESTCONF?

**Suggested answer:**  
RESTCONF is an HTTP-based protocol for accessing YANG-defined data. It provides a REST-style alternative to NETCONF for configuration and monitoring.

### 120. How do you verify software quality before release?

**Suggested answer:**  
I verify requirements coverage, unit and integration test results, regression tests, static analysis if available, performance KPIs, memory stability, timing behavior, logs, documentation, and known issue status. For RU software, lab validation and interoperability tests are essential.

---

## 5. PHY, RF, Beamforming, Calibration, And Carrier Control

### 121. What are the main functions of low-PHY?

**Suggested answer:**  
Low-PHY typically includes functions close to sample processing such as FFT/IFFT, cyclic prefix handling, digital beamforming, precoding-related processing depending on split, resource mapping/demapping, compression/decompression, and interaction with RF/DFE. Exact allocation depends on the functional split.

### 122. What is high-PHY?

**Suggested answer:**  
High-PHY includes functions such as channel coding/decoding, rate matching, modulation/demodulation, layer mapping, HARQ-related processing, and other PHY procedures that are generally located in the DU for Split 7.2x.

### 123. Why is RU software tightly coupled with RF hardware?

**Suggested answer:**  
RU software controls and monitors RF chains, clocks, calibration, gain, frequency, power, alarms, and data path configuration. Small software configuration errors can directly affect EVM, output power, synchronization, and beamforming performance.

### 124. What is gain control?

**Suggested answer:**  
Gain control adjusts amplification in TX or RX paths to achieve target signal level without distortion or saturation. In RU systems, gain settings affect EVM, sensitivity, dynamic range, and regulatory compliance.

### 125. What is digital predistortion?

**Suggested answer:**  
Digital predistortion compensates for power amplifier nonlinearity by pre-distorting the signal before amplification so the output becomes more linear. It improves EVM and ACLR, especially at higher transmit power.

### 126. What is ACLR?

**Suggested answer:**  
ACLR is Adjacent Channel Leakage Ratio. It measures how much transmitted power leaks into adjacent channels. It is important for regulatory compliance and interference control.

### 127. What is frequency error?

**Suggested answer:**  
Frequency error is the difference between actual carrier frequency and target frequency. It can degrade demodulation, increase EVM, and cause synchronization problems. It is controlled through stable clocks and RF calibration.

### 128. What is phase noise?

**Suggested answer:**  
Phase noise is short-term random fluctuation in signal phase, usually related to oscillator quality. High phase noise can degrade modulation accuracy and EVM, especially for high-order modulation and mmWave systems.

### 129. What is IQ data?

**Suggested answer:**  
IQ data represents complex baseband samples using in-phase and quadrature components. It is the common format for digital radio signal processing and fronthaul transport.

### 130. What is IQ compression in O-RAN?

**Suggested answer:**  
IQ compression reduces fronthaul bandwidth by representing IQ samples with fewer bits or using compression methods such as block floating point. It saves transport capacity but must preserve enough signal quality to meet EVM and performance targets.

### 131. What is block floating point compression?

**Suggested answer:**  
Block floating point compression represents a block of IQ samples with shared exponent information and reduced mantissa bits. It reduces bandwidth while maintaining dynamic range better than simple truncation.

### 132. How can compression affect RF performance?

**Suggested answer:**  
Compression introduces quantization error and may degrade EVM or BLER if too aggressive. The compression method and bit width must be selected according to modulation order, bandwidth, and performance requirements.

### 133. What is antenna port in 5G NR?

**Suggested answer:**  
An antenna port is a logical concept associated with a specific reference signal and channel characteristics. It is not always equal to a physical antenna element. Mapping between logical ports and physical antennas depends on beamforming and antenna configuration.

### 134. What is beam sweeping?

**Suggested answer:**  
Beam sweeping transmits or receives using multiple beams over time to find a suitable direction for UE access or communication. It is especially important in mmWave and massive MIMO systems.

### 135. What is beam failure recovery?

**Suggested answer:**  
Beam failure recovery is a procedure where the UE detects that the current beam is no longer reliable and requests or selects a new beam. It improves robustness in mobility and blockage scenarios.

### 136. What is CSI?

**Suggested answer:**  
CSI means Channel State Information. It describes channel quality, rank, precoding, and related information used for scheduling, MCS selection, beamforming, and MIMO transmission.

### 137. What is CQI?

**Suggested answer:**  
CQI is Channel Quality Indicator. It helps the network choose an appropriate MCS for downlink transmission. Incorrect CQI interpretation can lead to poor throughput or high BLER.

### 138. What is PMI?

**Suggested answer:**  
PMI is Precoding Matrix Indicator. It helps select a precoding matrix for MIMO transmission based on channel conditions.

### 139. What is RI?

**Suggested answer:**  
RI is Rank Indicator. It indicates the number of transmission layers the channel can support. Higher rank can increase throughput when channel conditions and antenna configuration allow it.

### 140. What is reciprocity calibration?

**Suggested answer:**  
Reciprocity calibration compensates for differences between transmit and receive RF chains in TDD systems so uplink channel estimates can be used for downlink beamforming. It is important for massive MIMO performance.

### 141. What is carrier aggregation?

**Suggested answer:**  
Carrier aggregation combines multiple component carriers to increase bandwidth and throughput. RU software must manage multiple carriers, RF resources, timing, power, and fronthaul capacity.

### 142. What challenges come with multi-carrier RU operation?

**Suggested answer:**  
Challenges include resource allocation, RF chain sharing, power limits, intermodulation, synchronization, fronthaul bandwidth, calibration per carrier, and state management for activation/deactivation.

### 143. What is a state machine and why is it useful in carrier control?

**Suggested answer:**  
A state machine defines valid states and transitions, such as configured, prepared, active, fault, and deactivated. It prevents invalid operations and makes behavior easier to test and debug.

### 144. How would you design a carrier activation state machine?

**Suggested answer:**  
I would define states for idle, configured, timing-ready, RF-ready, fronthaul-ready, active, degraded, fault, and shutdown. Each transition would have preconditions, actions, timeout handling, rollback, alarms, and logs.

### 145. How do you handle fault recovery in RU software?

**Suggested answer:**  
I classify faults by severity, isolate affected resources, raise alarms, collect diagnostic data, attempt safe recovery if possible, and avoid unstable retry loops. For carrier-level faults, recovery may include reconfiguration, restart of a component, or deactivation of the affected carrier.

---

## 6. AI Radio, AI-RAN, And Programmable Networks

### 146. What does AI Radio mean to you?

**Suggested answer:**  
AI Radio means using AI/ML to improve radio network performance, automation, and adaptability. Examples include anomaly detection, predictive maintenance, traffic prediction, energy optimization, beam management, interference mitigation, and closed-loop control.

### 147. What AI-RAN work have you done?

**Suggested answer:**  
I designed an AI-powered O-RAN O-RU framework for anomaly detection and predictive maintenance using RF, PHY, and system telemetry. I built an ML pipeline for ingestion, preprocessing, feature engineering, model training, INT8 quantization, and TensorFlow Lite edge deployment.

### 148. What telemetry did you use for AI-RAN?

**Suggested answer:**  
I used RF performance metrics, PHY/MAC KPIs, scheduler metrics, UE context, system metrics, and O-RAN E2 KPM/O1-style telemetry. The goal was to expose useful data for anomaly detection and RAN optimization.

### 149. Why is feature engineering important for RAN AI?

**Suggested answer:**  
Raw RAN data can be noisy and high-dimensional. Feature engineering extracts meaningful patterns such as moving averages, variance, trends, anomaly scores, BLER changes, throughput drops, timing instability, or RF degradation. Good features improve model accuracy and explainability.

### 150. Why use sliding-window analysis for telemetry?

**Suggested answer:**  
Sliding windows capture temporal behavior and trends instead of isolated samples. Many RAN problems appear as changes over time, such as gradually increasing BLER, temperature-related RF degradation, or periodic traffic congestion.

### 151. Why did you use 1D-CNN?

**Suggested answer:**  
1D-CNN is useful for time-series pattern detection because convolution filters can capture local temporal features. It is efficient compared with heavier models and can be suitable for edge inference after optimization.

### 152. What is GRU useful for?

**Suggested answer:**  
GRU is a recurrent neural network architecture useful for time-series prediction with lower complexity than LSTM. In RAN telemetry, it can predict KPI trends, traffic patterns, or potential degradation.

### 153. What is GNN useful for in networks?

**Suggested answer:**  
GNNs model graph-structured relationships such as cells, UEs, interference links, transport topology, or neighbor relations. They can help with root-cause analysis, resource optimization, and interference management.

### 154. What is reinforcement learning useful for in RAN?

**Suggested answer:**  
Reinforcement learning can optimize decisions such as scheduling, power control, handover parameters, energy saving, or slice resource allocation. It is useful when the system has sequential decisions and feedback, but it must be carefully constrained for safety.

### 155. What is federated learning?

**Suggested answer:**  
Federated learning trains models across distributed sites without moving raw data to a central server. Each site trains locally and shares model updates. It can help multi-site O-RAN learning while reducing privacy and backhaul concerns.

### 156. What is INT8 quantization?

**Suggested answer:**  
INT8 quantization converts model weights and activations to 8-bit integer representation. It reduces memory and computation requirements, enabling faster edge inference, but may reduce accuracy if not calibrated properly.

### 157. Why use TensorFlow Lite at the edge?

**Suggested answer:**  
TensorFlow Lite is optimized for lightweight inference on edge devices. It supports quantized models and lower resource consumption, which is useful for O-RU or edge telemetry analysis where CPU and memory may be constrained.

### 158. How do you avoid unsafe AI control in radio networks?

**Suggested answer:**  
I use guardrails, validation, explainable KPIs, policy constraints, fallback mechanisms, offline testing, shadow mode, and gradual deployment. AI should support or recommend actions first, and closed-loop control should be limited to safe operating ranges.

### 159. How would AI help carrier management?

**Suggested answer:**  
AI could predict traffic demand, detect abnormal carrier behavior, optimize activation/deactivation for energy saving, identify RF degradation, or recommend configuration changes. However, carrier control must remain deterministic and policy-constrained.

### 160. How would AI help beamforming?

**Suggested answer:**  
AI could predict beam quality, accelerate beam selection, detect beam failure patterns, optimize beam weights under mobility, or classify blockage/interference conditions. It should be combined with physical-layer constraints and measurement feedback.

### 161. How would AI help antenna calibration?

**Suggested answer:**  
AI could detect calibration drift, predict RF chain degradation, classify abnormal phase/amplitude patterns, and trigger preventive maintenance. It can improve operational efficiency, but calibration actions must be verified with reliable measurements.

### 162. How would AI help interference management?

**Suggested answer:**  
AI can detect interference patterns from KPIs and spectrum features, classify root causes, predict congestion, and recommend scheduling, power, beam, or carrier adjustments. It is especially useful when interference patterns are dynamic and multi-dimensional.

### 163. What are risks of AI in RAN?

**Suggested answer:**  
Risks include poor generalization, biased training data, unsafe actions, lack of explainability, model drift, high compute cost, and integration complexity. For production networks, AI must be validated, monitored, and constrained.

### 164. How do coding assistants help your development?

**Suggested answer:**  
I use tools such as Cursor, Copilot, Claude Code, Codex, and ChatGPT for code reading, boilerplate generation, log analysis, refactoring ideas, test generation, and documentation drafts. I always review generated code carefully because telecom software requires correctness, performance, and maintainability.

### 165. Give an example of using AI tools responsibly.

**Suggested answer:**  
For a log analysis task, I can use an AI assistant to summarize patterns and suggest possible root causes, but I verify conclusions against timestamps, traces, packet captures, and source code. AI accelerates investigation, but final engineering judgment must be evidence-based.

---

## 7. Software Lifecycle, Architecture, And Process

### 166. How do you analyze requirements?

**Suggested answer:**  
I clarify the objective, scope, interfaces, inputs, outputs, performance targets, error cases, test criteria, and dependencies. For telecom requirements, I map them to standards, system architecture, configuration, and verification scenarios.

### 167. How do you handle unclear requirements?

**Suggested answer:**  
I document assumptions, ask targeted questions, propose examples, and define acceptance criteria. If the requirement affects architecture or interoperability, I prefer early clarification before implementation.

### 168. How do you move from requirement to design?

**Suggested answer:**  
I identify affected components, define interfaces and state changes, evaluate alternatives, consider timing and performance constraints, define error handling, and plan verification. Then I write a design that can be reviewed before coding.

### 169. What makes a good software design document?

**Suggested answer:**  
A good design document explains problem context, requirements, architecture, data flow, interfaces, state machines, error handling, performance considerations, alternatives, test plan, and open issues. It should help reviewers find risks early.

### 170. How do you ensure traceability from requirement to test?

**Suggested answer:**  
I map each requirement to design items, implementation tasks, and verification cases. Test reports should reference the requirement or feature ID, expected behavior, and pass/fail criteria.

### 171. What is continuous improvement to you?

**Suggested answer:**  
Continuous improvement means regularly improving code quality, test automation, debugging tools, documentation, build speed, lab reproducibility, and team workflows. Small improvements can significantly reduce integration time.

### 172. How have you improved a workflow before?

**Suggested answer:**  
At GigaLane, I built OAM/CLI utilities, monitoring tools, and automation to improve system bring-up and validation efficiency. I also worked on telemetry frameworks to expose PHY/MAC KPIs for analysis and optimization.

### 173. How do you handle technical documentation?

**Suggested answer:**  
I document setup, configuration, interfaces, assumptions, test procedures, known issues, and troubleshooting steps. Good documentation is important in global teams because it reduces repeated questions and helps onboarding.

### 174. How do you work with Agile/Scrum?

**Suggested answer:**  
I am familiar with Agile/Scrum workflows, including sprint planning, task breakdown, daily updates, reviews, and retrospectives. I focus on delivering small, verifiable increments and communicating blockers early.

### 175. How do you estimate development tasks?

**Suggested answer:**  
I break the task into analysis, design, implementation, unit test, integration, verification, and documentation. I include risk for unclear requirements, hardware dependency, vendor dependency, and lab availability.

### 176. How do you manage multiple urgent tasks?

**Suggested answer:**  
I clarify priority based on impact and deadline, communicate trade-offs, focus on the highest-risk blocker first, and keep stakeholders updated. I avoid multitasking too much when deep debugging is required.

### 177. How do you handle production lifecycle support?

**Suggested answer:**  
I collect issue evidence, reproduce or isolate the problem, analyze logs and configuration, identify impact, propose workaround if needed, implement root-cause fix, verify regression, and document the resolution.

### 178. How do you learn a large codebase?

**Suggested answer:**  
I start from architecture documents, build/run instructions, main modules, logs, configuration files, and test cases. Then I trace one or two key workflows end to end, such as carrier activation or UE attach, and gradually build a mental model.

### 179. How do you reduce risk when changing shared code?

**Suggested answer:**  
I understand all call paths, add or update tests, keep changes minimal, preserve interfaces when needed, review error handling, and run regression tests. I also communicate potential side effects in code review.

### 180. How do you handle disagreements in design review?

**Suggested answer:**  
I focus on requirements, evidence, trade-offs, and maintainability. I listen to other engineers, explain my reasoning clearly, and try to converge on the best solution for the product rather than personal preference.

---

## 8. Behavioral, Collaboration, And Scenario Questions

### 181. Tell us about a difficult debugging problem you solved.

**Suggested answer:**  
One example was cross-layer debugging in a private 5G/O-RAN setup. Issues could appear as UE registration failure or low throughput, but the root cause might be RF, PHY, fronthaul timing, core configuration, or Linux performance. I correlated protocol traces, RF measurements, OAI/Open5GS logs, timing status, and packet captures to isolate the problem and validate the fix.

### 182. Tell us about a time you worked under pressure.

**Suggested answer:**  
During integration phases, lab time and customer deadlines are often limited. I handle pressure by defining the fastest path to isolate the issue, collecting evidence, dividing tasks with teammates, and communicating status clearly. I focus first on restoring a working baseline, then on root-cause analysis.

### 183. Tell us about a time you had to learn a new technology quickly.

**Suggested answer:**  
When working on O-RAN Split 7.2x and Picocom PC805 integration, I had to understand vendor software stacks, O-RAN fronthaul profiles, M-plane configuration, timing, and RF tuning. I learned by reading specifications, studying code and logs, setting up small tests, and validating behavior step by step.

### 184. Tell us about a failure and what you learned.

**Suggested answer:**  
In complex integration work, I learned that assuming one layer is correct can waste time. A symptom at the application level may come from RF, timing, transport, or configuration. Now I use a more systematic approach: verify baseline, isolate layers, collect evidence, and document findings.

### 185. How do you handle feedback?

**Suggested answer:**  
I treat feedback as part of engineering improvement. If feedback is technical, I try to understand the reason and update my design or implementation. If I disagree, I discuss with evidence and remain open to better alternatives.

### 186. How do you mentor junior engineers?

**Suggested answer:**  
I help them understand the system context, not just the immediate task. I encourage structured debugging, good logs, small experiments, and clear documentation. I also review their code and explain why certain choices matter.

### 187. How do you explain complex technical issues to non-experts?

**Suggested answer:**  
I start with the impact, then explain the cause at a high level, and finally describe the next action. I avoid unnecessary details unless needed. For example, instead of starting with eCPRI packet timing, I may say: "The radio and DU are not aligned in time, so uplink packets arrive too late."

### 188. How do you work with hardware engineers?

**Suggested answer:**  
I share clear software configuration, logs, RF measurements, and reproduction steps. I also ask for hardware constraints such as clocking, RF chain behavior, calibration data, and board-level limitations. RU problems often require close software-hardware collaboration.

### 189. How do you work with test engineers?

**Suggested answer:**  
I align on test objectives, setup, pass/fail criteria, required logs, and expected KPIs. If a test fails, I help isolate whether it is setup, configuration, software, hardware, or requirement mismatch.

### 190. How do you handle a situation where you do not know the answer?

**Suggested answer:**  
I am transparent. I explain what I know, what I need to verify, and how I would investigate. In engineering, a structured investigation is better than guessing, especially for production radio software.

### 191. Why did you work on both transport networks and RAN?

**Suggested answer:**  
Transport networks and RAN are closely connected, especially for synchronization, fronthaul, latency, and reliability. My transport experience in PTP, OTN/POTN, GMPLS, OAM, and NETCONF/YANG helps me understand the network foundation required for modern RAN systems.

### 192. How does your VNPT NOC experience help you today?

**Suggested answer:**  
NOC experience gave me operational thinking: availability, troubleshooting, customer impact, and network stability. It helps me design and debug systems with real deployment constraints in mind, not only lab functionality.

### 193. What is your proudest achievement?

**Suggested answer:**  
One achievement is building and integrating an AI-RAN-ready private 5G/O-RAN platform with OAI, Open5GS, commercial O-RU, PTP timing, RF validation, and telemetry. It combined many layers of the system and gave me strong practical experience relevant to Ericsson RCC.

### 194. How do you balance research and product delivery?

**Suggested answer:**  
Research explores new possibilities, while product delivery requires reliability, maintainability, and verification. I separate experimental work from production code, validate assumptions, and convert research ideas into controlled features only when they meet product requirements.

### 195. What do you expect from your manager?

**Suggested answer:**  
I expect clear priorities, technical direction, honest feedback, and support for removing blockers. In return, I communicate progress, risks, and results clearly and take ownership of my tasks.

### 196. What do you expect from your teammates?

**Suggested answer:**  
I value collaboration, technical honesty, code review, knowledge sharing, and respect. In complex radio software, no one can solve everything alone, so teamwork and clear communication are essential.

### 197. Are you willing to work on maintenance or documentation tasks?

**Suggested answer:**  
Yes. Maintenance and documentation are important parts of product engineering. Good lifecycle support, clear documents, and stable maintenance work directly improve product quality and team efficiency.

### 198. What salary do you expect?

**Suggested answer:**  
I am flexible and would like to understand the full compensation package, role level, and responsibilities. Based on my PhD, permanent visa, and experience in 5G/O-RAN/RU software and telecom R&D in Korea, I hope for a competitive package aligned with Ericsson's level for this position.

### 199. When can you start?

**Suggested answer:**  
I would need to follow the notice period and transition requirements at my current company. I can discuss the exact start date, but I will try to make the transition smooth and professional.

### 200. Do you have any questions for us?

**Suggested answer:**  
Yes. I would like to understand which RCC software areas this position will focus on first: carrier management, beamforming, antenna calibration, interference management, or O-RAN integration. I am also interested in the team's development workflow, lab environment, 5G/6G roadmap, and how AI-assisted development or AI Radio is being adopted in the organization.

---

## Quick Final Interview Tips

- Lead with hands-on examples, not only theory.
- Connect your answers to Ericsson's keywords: RU software, carrier control, beamforming, calibration, interference management, integration, verification, AI Radio, 6G.
- For coding questions, emphasize correctness, ownership, concurrency, Linux debugging, and testability.
- For radio questions, show cross-layer thinking: RF -> PHY -> MAC -> fronthaul -> core -> KPIs.
- For AI questions, be practical: telemetry, model validation, edge inference, guardrails, and production safety.
