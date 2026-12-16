---
title: V100 Computing Server C2201 Product White Paper
sidebar_position: 2
---

# V100 Computing Server C2201 Product White Paper

Click to download **[V100 Computing Server C2201 Product White Paper (PDF)](https://cdn-resource.spacemit.com/file/product/V100/c2201_white_paper_en.pdf)**

## 1. Product Overview
The C2201 is a 2U dual-socket rackmount server powered by SpacemiT. Designed for data centers, cloud and scientific computing, and mission-critical workloads, it balances compute performance, memory bandwidth, scalability, reliability, security, and ecosystem compatibility for easy deployment and management.

It bases on the RISC-V server-grade CPU V100, fully supports the RISC-V RVA23 Profile, and combines a dual-socket architecture, high clock speeds and core density, high-bandwidth DDR5 memory, and PCIe 5.0 I/O. It provides a high-performance, reliable, and scalable computing platform for data-intensive and high-concurrency workloads.

![](./static/1.png)
![](./static/2.png)

External view

## 2. Product Features

### 2.1. High Performance
The C2201 uses two SpacemiT V100 server processors. Each processor integrates 46 high-performance processor cores. The X100 operates at 2.2–2.4 GHz and the KMH at up to 2.1 GHz. The processors comply with the RISC-V instruction set specification, provide link speeds of up to 32 Gbps, and integrate eight DDR5 memory controllers.

Based on the cache-coherent on-chip interconnect network of the SpacemiT V100 server processor, C2201 delivers industry-leading compute performance, memory bandwidth, and I/O expansion capabilities for large-scale Internet data centers and other demanding workloads.

### 2.2. High Reliability

Deep software and hardware optimization and intelligent thermal control help ensure continuous and reliable system operation. Multiple RAID protection levels and power-loss protection improve data reliability. Efficient 1+1 redundant power supplies provide additional protection for server operation.

Optional three-proof treatment is available to protect critical components against mold, humidity, and salt spray.

### 2.3. High Scalability

The system supports one OCP 3.0 expansion slot and lossless BIOS and BMC controller upgrades and maintenance. An onboard M.2 interface supports NVMe storage expansion. The system supports mainstream RAID controllers, network adapters, MINI-PCIe, and other expansion cards. Two full-function front-panel Type-A ports support high-speed USB 3.0 data transfer. An optional high-definition display and control module is available, and PCIe 5.0 is supported.

## 3. Logical Architecture Diagram
The C2201 connects its two SpacemiT V100 server processors through one 32 Gbps x8 C2C link. Each processor supports up to 52 PCIe 5.0 lanes and can expand to MCIO, Riser, OCP, USB, SATA, and other interfaces. Each processor integrates eight DDR5 memory controllers and supports up to 16 DDR5 DIMM slots.

The logical block diagram is shown below:

![](./static/C2201_Motherboard_logical_block_diagram.png)

Motherboard logical block diagram

## 4. Product Description

### 4.1. CPU
The V100 Compute Server C2201 is powered by two SpacemiT V100 server processors. The SpacemiT V100 server processor combines key advantages such as high clock frequency, high core count, high reliability, strong scalability, and high security. 

The processor integrates 46 RISC-V CPU cores, fully supports the RISC-V RVA23 Profile, and provides a maximum clock frequency of 2.4 GHz to deliver strong computing performance for data centers. As a RISC-V CPU designed to meet server specification requirements, it supports a wild range of applications, including AI training servers, inference servers, general-purpose computing servers, storage servers, and edge servers. 

A single processor supports eight DDR5 channels and 1DPC, is compatible with mainstream DDR5 RDIMMs, supports data rates of up to 4800 MT/s, and provides maximum bandwidth of 307 GB/s. It provides multi-level arbitration, QoS policies, bandwidth limiting, and performance monitoring. 

The processor supports the PCIe 5.0 standard and up to 52 high-speed lanes, with x16 to x1 configuration modes. It can be expanded with AI accelerator cards and supports four- or eight-card deployments. It also supports multiple types of storage devices, including SAS/SATA and NVMe.

Processor specifications:

- CPU: Two SpacemiT V100 processors
- Clock Frequency: X100 up to 2.4 GHz; KMH 2.1 GHz
- Physical Cores: 46 cores per processor, including 40 X100 cores and 6 KMH cores
- X100: Single-core SPECint2006 ≥ 9.0/GHz; supports the RVA23 Profile
- KMH: Single-core SPECint2006 ≥ 15.0/GHz
- Thermal design power: 120 W
- Memory channels: Eight 72-bit dual-channel DDR5-4800 interfaces; supports ECC on data channels

### 4.2. Memory

#### 4.2.1. Memory Installation Locations

The rack server supports 16 GB, 32 GB, 64 GB, and 128 GB DDR5 memory, depending on the model, and supports up to 16 RDIMMs.

![](./static/C2201_Memory_locations.png)

Memory locations

![](./static/C2201_Memory_population_installation_locations.png)

Memory population and installation locations

#### 4.2.2. Memory Usage Notes
- Supports 1-Rank and 2-Rank memory;
- Supports RDIMM memory;
- Supports ECC;
- Supports 1DPC;
- Supports up to 16 DIMMs; memory installation locations must match for the two CPUs;
- The maximum memory frequency supported by the CPU is 4800 MT/s;
- Memory modules installed in the same server must have the same brand and model.

### 4.3. Boards

#### 4.3.1. Motherboard

![](./static/C2201_Motherboard_layout.png)

Motherboard layout

|No.|Description|No.|Description|
|--|--|--|--|
|1|Chassis intrusion detection|12|PSU1 connector|
|2|MCIO x8 connectors (CPU0) x 2|13|PSU2 connector|
|3|Front USB 3.0 connector|14|GPU power connector|
|4|Front VGA connector|15|Rear drive backplane power connectors x 2|
|5|Front drive backplane power connectors x 2|16|Fan control board power connectors x 2|
|6|Riser cable power connectors x 3|17|MCIO x8 connectors (CPU1) x 2|
|7|M.2 connector|18|Button and indicator connector|
|8|Debug I/O board slot|19|Front drive backplane BMC management connector|
|9|SCM board slot|20|Fan control connector|
|10|OCP network adapter slot|21|MCIO x8 connectors (CPU1) x 3|
|11|Rear drive indicator connector|22|MCIO x8 connectors (CPU0) x 3|

#### 4.3.2. BMC Card

![](./static/BMC_card_layout.png)

BMC card layout

|No.|Description|No.|Description|
|--|--|--|--|
|1|VGA connector|4|System serial port (Type-C)|
|2|BMC management network port|5|BMC TF card slot|
|3|USB 3.0 x 2|||

#### 4.3.3. Fan Control Board

![](./static/C2201_Fan_control_board_layout.png)

Fan control board layout

|No.|Description|No.|Description|
|--|--|--|--|
|1|6056 fan connectors x 6|4|Fan control board power connectors x 2|
|2|Microcontroller programming connector|5|Fan control board control connector|
|3|Microcontroller serial port (TTL)|||

#### 4.3.4. Drive Backplane

![](./static/C2201_12-drive-bay_backplane.png)

C2201 12-drive-bay backplane

|No.|Description|No.|Description|
|--|--|--|--|
|1|Backplane power input connectors x 5|3|Slimline x8 high-speed cable connectors x 6|
|2|BMC management connector|||

### 4.4. Front Panel

#### 4.4.1. Side Ear

![](./static/C2201_side_ear.png)

C2201 side ear

|No.|Description|No.|Description|
|--|--|--|--|
|1|Power button and indicator|5|System alarm indicator|
|2|Drive indicator|6|VGA connector|
|3|UID button and indicator|7|USB 3.0 x 2|
|4|Server reset button|||

#### 4.4.2. Drive Panel

![](./static/C2201_12-drive-bay_layout.png)

C2201 12-drive-bay layout

![](./static/C2201_Drive_indicator_definitions.png)

Drive indicator definitions

|Function|Act LED|Fault LED|Status LED|
|--|--|--|--|
|Drive present|Steady on|OFF|OFF|
|Drive activity|Flashing at 4 Hz|OFF|OFF|
|Drive location|Steady on|Flashing at 4 Hz|OFF|
|Drive error|Steady on|OFF|Steady on|
|RAID rebuild|Steady on|OFF|Flashing at 1 Hz|

### 4.5. Rear Panel

#### 4.5.1. I/O and Expansion Slots

![](./static/C2201_rear-panel_interfaces.png)

C2201 rear-panel interfaces

|No.|Description|No.|Description|
|--|--|--|--|
|1|PCIe card expansion slots x 3|8|BMC management network port|
|2|PCIe card expansion slots x 3|9|VGA connector|
|3|Rear drive slot 2 (reserved)|10|OCP 3.0 network adapter slot|
|4|2.5-inch drive expansion module|11|UID button and indicator|
|5|Debug I/O card slot|12|PSU1 power socket|
|6|BMC Type-C debug port|13|PSU2 power socket|
|7|USB 3.0 x 2|||

#### 4.5.2. Riser Card

![](./static/C2201_rear-panel_expansion_slots.png)

C2201 rear-panel expansion slots

|No.|Location|Supported PCIe slot|Notes|
|--|--|--|--|
|1|A|One PCIe x16 riser cable (one PCIe 5.0 x16 signal) or<br>two PCIe x16 riser cables (two PCIe 5.0 x8 signals)|The system supports a total of three riser cables|
|2|B|One PCIe x16 riser cable (one PCIe 5.0 x16 signal) or<br>two PCIe x16 riser cables (two PCIe 5.0 x8 signals)|The system supports a total of three riser cables|

![](./static/C2201_riser_cable.png)

C2201 riser cable

|No.|Description|No.|Description|
|--|--|--|--|
|1|PCIe x16 slot (PCIe 5.0)|3|MCIO connector (upper 8 bits of PCIe x16 signal, PCIe 5.0)|
|2|MCIO connector (lower 8 bits of PCIe x16 signal, PCIe 5.0)|4|Power connector|

### 4.6. Power Supply Module

![](./static/C2201_Power_supply_module_locations.png)

Power supply module locations

- Supports two power supply modules;
- Supports hot-plug operation;
- When two power supply modules are installed, supports 1+1 redundant backup;
- Power supply modules installed in the same server must have the same P/N.

### 4.7. Fan Module

- Supports six fan modules; 6038 and 6056 fan specifications can be used according to the configuration;
- Supports hot-plug operation;
- Supports N+1 redundancy, allowing the server to operate normally after a single fan failure;
- Supports intelligent fan-speed control;
- Fan modules installed in the same server must have the same P/N.

### 4.8. Mechanical Dimensions

#### 4.8.1. Product Dimensions

Product dimensions are 820 × 447.4 × 87.8mm (D × W × H).

![](./static/C2201_product_dimensions.png)

C2201 product dimensions

#### 4.8.2. Rail Structure and Installation

The rail uses a three-section structure. The recommended compatible server chassis width is 435 to 436 mm (lower chassis width). Deflection under the fully loaded, retracted condition is no greater than 0.5 mm. The rail is compatible with rack square-hole sizes from 9.0 mm to 9.5 mm. The telescoping travel of the rail brackets is 610 mm to 930 mm, and the extension travel is at least 847 mm. Rail dimensions are shown below.

![](./static/C2201_Rail_extended_dimensions.png)

Rail extended dimensions

![](./static/C2201_Basic_rail_dimensions.png)

Basic rail dimensions

![](./static/C2201_Rail_fixed-end_dimensions.png)

Rail fixed-end dimensions

The inner rail connects to the chassis using keyholes and T-studs. A tool-less spring clip mechanism locks the T-studs in place, as shown below.

![](./static/C2201_Rail_assembly.png)

Rail assembly

The rail supports tool-less installation between the front and rear rack posts.

![](./static/C2201_Tool-less_front_bracket_installation.png)

Tool-less front bracket installation

![](./static/C2201_Tool-less_rear_bracket_installation.png)

Tool-less rear bracket installation

## 5. Product Specifications

| Item | Specification |
| -- | -- |
| Model | C2201 |
| Chassis | 2U rackmount server |
| Processor | 2×SpacemiT V100 processors, 46 cores per processor, up to 2.4 GHz |
| Memory | 16 DDR5 DIMM slots, up to 2 TB, up to 4800 MT/s, and up to 307 GB/s of bandwidth per processor |
| Storage | Front: Up to 8 × 3.5-inch U.2 NVMe SSDs<br>Internal: Up to 1 × M.2 NVMe SSD<br>Rear: Up to 2 × 2.5-inch SATA HDDs/SSDs |
| Networking | Network controller with OCP expansion for Gigabit or 10 Gigabit Ethernet |
| I/O Expansion Slots | Up to 3 × PCIe x8 cards;<br>or 2 × PCIe x16 cards;<br>or 1 × PCIe x16 card and 2 × PCIe x8 cards |
| I/O Ports | Front: 2 × USB 3.0 ports and 1 × VGA port<br>Rear: 2 × power inputs, 1 × VGA port, 2 × USB 3.0 ports, 1 × USB Type-C debug port, and 1 × management Ethernet port |
| Fans | N+1 redundant, hot-swappable fans |
| Power Supply | Standard 1600 W CRPS Platinum power supplies with 1+1 redundancy |
| System Management | Standard UEFI and ACPI management firmware; integrated AST2600 BMC; supports IPMI, Redfish, SOL, and KVM virtual media |
| Operating System | Main stream OSs support: Ubuntu, Red Hat, Fedora, Rocky Linux, openRuyi, openEuler, openKylin |
| Weight | ≤35 kg |
| Noise | < 55 dB |
| Operating Temperature | 0°C to 40°C |
| Storage Temperature | -40°C to 55°C |
| Relative Humidity | Operating: 35% to 80%<br>Storage: 20% to 93% (at 40°C) |
| Chassis Dimensions | 820 × 447.4 × 87.8mm (D × W × H) |
|Carton Dimensions|1055 x 591 x 228mm (D × W × H) |

## 6. Compatibility List

### 6.1. Memory

C2201 supports 16 GB, 32 GB, 64 GB, and 128 GB DDR5 memory and up to 16 RDIMMs. Supported memory is listed below.

|Capacity|Frequency|Manufacturer and part number|
|--|--|--|
|16 GB|4800 MHz|SK hynix HMCG78AGBRA190N|
|64 GB|4800 MHz|SK hynix HMCG94AGBRA628N / HMCG94AGBRA181N<br>Samsung M321R8GA0PB0-CWMXJ|

Note: The same server must not use different memory types (RDIMM and LRDIMM) or different specifications (capacity, bus width, rank, height, and so on) in combination.

### 6.2. Storage

#### 6.2.1. SSD Drive

|Model|Capacity|
|--|--|
|Intel P5530|960 GB, 1.92 TB|
|Samsung PM9A3|3.84 TB|

#### 6.2.2. M.2 Drive

|Model|Capacity|
|--|--|
|Yunwei P70A|128 GB|
|DapuStor J5101|480 GB|

#### 6.2.3. SATA/SAS Drive

|Form factor|Rotational speed (rpm)|Capacity|
|--|--|--|
|2.5-inch SAS|7200|4 TB – 20 TB. Seagate recommended. Configurable per customer requirements. SAS drives are not included in the default configuration and are not recommended as add-ons; contact SpacemiT for add-on requirements.|
|3.5-inch SAS|7200|4 TB – 20 TB. Seagate recommended. Configurable per customer requirements. SAS drives are not included in the default configuration and are not recommended as add-ons; contact SpacemiT for add-on requirements.|
|3.5-inch SATA|7200|4 TB – 20 TB. Seagate recommended. Configurable per customer requirements. SATA drives are not included in the default configuration and are not recommended as add-ons; contact SpacemiT for add-on requirements.|

### 6.3. RAID/SAS Cards

|Brand|Model|
|--|--|
|LSI|9361-8i/3008|

### 6.4. Network Adapter

|Type|Model and description|Speed|Number of interfaces|
|--|--|--|--|
|Standard PCIe card|LR-LINK LRES1021PF-2SFP28|25 Gb|2|
|OCP network adapter|LR-LINK LRES3029PF-OCP|25 Gb|2|

### 6.5. Operating System

|OS brand|Version|
|--|--|
|openEuler|openEuler 24.03 LTS SP3, openEuler 24.03 LTS SP4|
|Ubuntu|Ubuntu 26.04 LTS for RISC-V|

## 7. Product Performance

The test data in this chapter was obtained from internal testing. Different configurations, operating systems, and software versions may produce different results. The data is provided for reference only.

|||
|--|--|
|Processor|2 × SpacemiT V100 processors, 46 cores per processor, up to 2.4 GHz|
|Memory|16 DDR5 DIMM slots, up to 2 TB, up to 4800 MT/s, and up to 307 GB/s of bandwidth per processor|
|Storage|Front: Up to 8 × 3.5-inch U.2 NVMe SSDs<br>Internal: Up to 1 × M.2 NVMe SSD<br>Rear: Up to 2 × 2.5-inch SATA HDDs/SSDs|
|RAID Controller|Supported; not included in default configuration|
|Operating System|Main stream OSs support: Ubuntu, Red Hat, Fedora, Rocky Linux, openRuyi, openEuler, openKylin|

The following data is for reference only and must be updated based on actual results:

|Test item|Test software|Test result|Notes|
|--|--|--|--|
|Processor computing performance|SPEC CPU 2006|- SPEC CPU Speed Base Integer Performance: 19.7<br>- SPEC CPU Speed Base Floating-Point Performance: 19.45<br>- SPEC CPU Rate Base Integer Performance: 502.4<br>- SPEC CPU Rate Base Floating-Point Performance: 549.2|Measured on a single socket with 40 X100 cores and eight DIMMs. Performance can scale with a dual-socket, dual-NUMA configuration.|
|Memory bandwidth|Stream|Single-thread memory bandwidth:<br>- Copy: 15245.92 MB/s<br>- Scale: 13908.98 MB/s<br>- Add: 10163.07 MB/s<br>- Triad: 9597.27 MB/s<br>Multithreaded memory bandwidth:<br>- Copy: 158824.7 MB/s<br>- Scale: 157199.7 MB/s<br>- Add: 138047.8 MB/s<br>- Triad: 137523.2 MB/s|Measured on a single socket with 40 X100 cores and eight DIMMs. Performance can scale with a dual-socket, dual-NUMA configuration.|
