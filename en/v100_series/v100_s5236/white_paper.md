---
title: V100 S5236 Storage Server White Paper
sidebar_position: 2
---

# V100 S5236 Storage Server White Paper

Click to download **[V100 S5236 Storage Server White Paper (PDF)](https://cdn-resource.spacemit.com/file/product/V100/s5236_white_paper_en.pdf)**.

## 1. Overview

The S5236 is a 4U high-density rackmount storage server powered by SpacemiT's in-house-developed, RISC-V  V100 CPU. Designed for cloud computing and storage, AI computing centers, data archiving, backup and disaster recovery, and government and enterprise applications, it balances compute performance, storage capacity, scalability, reliability, compatibility with China-developed hardware and software, and energy efficiency for easy deployment and management.

This independently developed 4U dual-socket server uses high-performance V100 processors, eight-channel DDR5 memory at 4800 MT/s, 16 DIMM slots, and up to 2 TB of memory. PCIe 5.0 I/O and up to 36 drive bays support high-capacity storage and high-speed expansion. A 0°C to 40°C operating range and redundant power supplies and fans provide enterprise customers in cloud computing and cloud storage with a high-performance, reliable, scalable, and energy-efficient storage platform.

![](./static/1-1_s5236_front-view.png)
![](./static/1-1_s5236_rear-view.png)

## 2. Features

### 2.1. High Performance

The V100 S5236 storage server is powered by two V100 46-core processors. Each processor integrates 46 high-performance cores. The V100 cores operate at 2.4 GHz, and the KMH cores at 2.1 GHz. The processors are compatible with the RISC-V instruction set architecture and support link speeds of up to 32 Gbps. The server supports up to eight GPUs and integrates eight DDR5 memory controllers. Built on the cache-coherent on-chip interconnect of the SpacemiT V100 46-core processors, the system delivers leading compute performance, memory bandwidth, and I/O expansion capability for large internet data centers and other demanding deployments.

### 2.2. High Reliability

Deep software and hardware optimization and intelligent thermal control help ensure continuous and reliable system operation. Multiple RAID protection levels and power-loss protection improve data reliability. Efficient 1+1 redundant power supplies provide additional protection for server operation.

Optional three-proof treatment is available to protect critical components against mold, humidity, and salt spray.

### 2.3. High Scalability

The system supports one OCP 3.0 expansion slot and non-disruptive BIOS and BMC controller upgrades and maintenance. An onboard M.2 connector supports NVMe drive expansion. The server also supports mainstream RAID controllers, network adapters, Mini PCIe cards, and other expansion cards. Two full-featured front-panel Type-A ports support high-speed USB 3.0 data transfer. An optional high-definition display and control module is available, and PCIe 5.0 is supported.

## 3. Logical Architecture Diagram

The V100 S5236 storage server connects its two SpacemiT V100 46-core processors through two X8_C2C links, each operating at 32 Gbps. Each processor supports up to 52 lanes of PCIe 5.0, enabling expansion through MCIO, risers, OCP, USB, SATA, and other interfaces. Each processor integrates eight DDR5 memory controllers, supporting up to 16 DDR5 DIMM slots in the system.

The logical block diagram is shown below:

![](./static/3-1_motherboard-block-diagram.png)

## 4. Description

### 4.1. CPU

The V100 S5236 storage server uses two SpacemiT V100 46-core high-performance general-purpose processors. The SpacemiT V100 is the highest-performance domestically developed RISC-V CPU, based on XiangShan cores and SpacemiT-developed cores. It delivers 25 TOPS of combined compute performance per socket at INT8 and is compatible with the RISC-V instruction set architecture. Each processor integrates eight dual-channel DDR5-4800 interfaces and 52 lanes of PCIe 5.0, and supports direct two-socket processor-to-processor expansion.

Processor specifications:

- CPU: Two SpacemiT V100 processors
- Clock frequency: X100 cores at 2.4 GHz; KMH cores at 2.1 GHz
- Physical cores: 46 per processor, comprising 40 X100 cores and 6 KMH cores
- X100: Single-core SPECint2006 ≥ 9.0/GHz; supports the RVA23 Profile
- KMH: Single-core SPECint2006 ≥ 15.0/GHz
- Thermal design power (TDP): 120 W
- Memory channels: Eight 72-bit dual-channel DDR5-4800 interfaces, with ECC support on the data channel

### 4.2. Memory

#### 4.2.1. DIMM Installation Locations

The server supports 16 GB, 32 GB, and 64 GB DDR5 DIMMs, with up to 16 RDIMMs.

![](./static/4-1_dimm-layout.png)

![](./static/4-2_dimm-population-and-installation-locations.png)

#### 4.2.2. Memory Usage Notes

- Supports single-rank and dual-rank memory

- Supports RDIMMs

- Supports ECC

- Supports 1 DIMM per channel (1DPC)

- Supports up to 16 DIMMs; two DIMMs are installed by default

- The maximum memory data rate supported by the CPU is 4800 MT/s

- All memory installed in a server must be of the same brand and model

### 4.3. Boards

#### 4.3.1. Motherboard

![](./static/4-3_motherboard-layout.png)

|No.|Description|No.|Description|
|---|---|---|---|
|1|Chassis intrusion switch|12|PSU 1 connector|
|2|MCIO x8 connectors (CPU 0) x2|13|PSU 2 connector|
|3|Front USB 3.0 header|14|GPU power connector|
|4|Front VGA header|15|Rear drive backplane power connectors x2|
|5|Front drive backplane power connectors x2|16|Fan control board power connectors x2|
|6|Riser cable power connectors x3|17|MCIO x8 connectors (CPU 1) x2|
|7|M.2 connector|18|Button and indicator connector|
|8|Debug I/O board slot|19|Front backplane BMC management connector|
|9|SCM board slot|20|Fan control connector|
|10|OCP network adapter slot|21|MCIO x8 connectors (CPU 1) x3|
|11|Rear drive status indicator connector|22|MCIO x8 connectors (CPU 0) x3|

#### 4.3.2. BMC Board

![](./static/4-4_bmc-board-layout.png)

|No.|Description|No.|Description|
|---|---|---|---|
|1|VGA port|4|System serial port (Type-C)|
|2|BMC management Ethernet port|5|BMC TF card slot|
|3|Two USB 3.0 ports|||

#### 4.3.3. Fan Control Board

![](./static/4-5_fan-control-board-layout.png)

|No.|Description|No.|Description|
|---|---|---|---|
|1|Ten 6056 fans|3|Fan board control connector|
|2|Two fan board power connectors|||

#### 4.3.4. 24-Bay Drive Expander Board

![](./static/4-6_24-bay-drive-expander-board-top-view.png)

|No.|Description|Function|
|---|---|---|
|1|SAS/SATA drive connector|1. Supports SAS drives at up to 12 Gb/s<br>2. Supports SATA drives at up to 6 Gb/s<br>3. Supports hot-swappable SAS/SATA drives|

![](./static/4-7_24-bay-drive-expander-board-bottom-view.png)

|No.|Description|Function|
|---|---|---|
|1|Backplane power connector|Backplane power connector for 12 V and 5 V power delivery|
|2|Fan connector|For a 4-pin fan connector|
|3|SFF-8643 12 Gb/s SAS connector|Carries 12 Gb/s SAS or 6 Gb/s SATA signals|
|4|Expander controller|PM8043SXP24Sx12G, 24-port 12G SAS expander|
|5|CPLD|Performs data logic processing|

#### 4.3.5. 12-Bay Drive Expander Board

![](./static/4-8_12-bay-drive-expander-board-top-view.png)

|No.|Description|Function|
|---|---|---|
|1|SAS/SATA drive connector|1. Supports SAS drives at up to 12 Gb/s<br>2. Supports SATA drives at up to 6 Gb/s<br>3. Supports hot-swappable SAS/SATA drives|

![](./static/4-9_12-bay-drive-expander-board-bottom-view.png)

|No.|Description|Function|
|---|---|---|
|1|Backplane power connector|Backplane power connector for 12 V and 5 V power delivery|
|2|Fan connector|For a 4-pin fan connector|
|3|SFF-8643 12 Gb/s SAS connector|Carries 12 Gb/s SAS or 6 Gb/s SATA signals|

### 4.4. Panels

#### 4.4.1. Left and Right Front Panel Ears

![](./static/4-10_front-panel-ears.png)

The image above shows the front-panel buttons and LED indicators. Each button and indicator has a specific function and status indication, as described in the image below:

![](./static/4-11_front-panel-indicators-and-ports.png)

#### 4.4.2. Drive LEDs

![](./static/4-12_drive-leds.png)

1. Activity LED
2. Fault LED
3. Status LED
4. LED indications are described below.

|Function|Activity LED|Fault LED|Status LED|
|--|--|--|--|
|Drive present|Solid on|Off|Off|
|Drive activity|Flashes at 4 Hz|Off|Off|
|Drive locate|Solid on|Flashes at 4 Hz|Off|
|Drive fault|Solid on|Off|Solid on|
|RAID rebuild|Solid on|Off|Flashes at 1 Hz|

#### 4.4.3. Rear Panel

![](./static/4-13_rear-panel-layout.png)

|No.|Description|No.|Description|
|---|---|---|---|
|1|Network adapter/RAID controller expansion slot|5|UID button, indicator, and grounding stud locations|
|2|BMC card location|6|Locations for 12 rear NVMe drives|
|3|OCP card location|7|Rear NVMe drive (2.5-inch)|
|4|PSU module locations|
#### 4.4.4. Riser Cards

![](./static/4-14_riser-card-layout.png)

|No.|Location|Supported PCIe slots|
|---|---|---|
|1|A|One, two, or three PCIe x16 riser cables, each carrying one PCIe 5.0 x16 signal; supports full-height PCIe expansion cards ( including NICs and RAID card)|


![](./static/4-15_riser-cable-layout.png)

|No.|Description|No.|Description|
|---|---|---|---|
|1|PCIe x16 slot (PCIe 5.0)|3|MCIO connector (upper 8 lanes of the PCIe x16 signal, PCIe 5.0)|
|2|MCIO connector (lower 8 lanes of the PCIe x16 signal, PCIe 5.0)|4|Power connector|

#### 4.4.5. PSU Modules

![](./static/4-16_power-supply-module.png)

- Supports two power supply modules

- Supports hot-swap replacement

- With two power supply modules installed, supports 1+1 redundancy

- All power supply modules installed in the same server must have the same part number (P/N).

### 4.5. Chassis Overview

![](./static/4-17_chassis-layout.png)

|No.|Description|No.|Description|
|---|---|---|---|
|1|Chassis base|6|Rear window assembly|
|2|Front 24-drive module|7|Quick-release 6056 fan wall assembly|
|3|Rear 12-drive module|8|Low-profile PCIe expansion module|
|4|Chassis center divider|9|Full-height PCIe expansion module|
|5|Motherboard tray assembly|10|Rear cover assembly|

## 5. Installation

### 5.1. Removing the Chassis Top Cover

![](./static/5-1_top-cover-removal.png)

1. Loosen the top-cover retaining screws on both sides in the direction indicated by the arrows.

2. Press the top-cover release button.

3. Slide the cover toward the rear of the chassis.

4. Lift the cover off the chassis.

### 5.2. Installing and Removing Drives

1. Press the latch to release the drive carrier. Once the handle pops out, use it to pull the carrier from the chassis.

	![](./static/5-2_drive-carrier-removal.png)

2. Align the 3.5-inch drive with the mounting holes in the drive tray and secure it with screws, as shown below.

	![](./static/5-3_drive-installation.png)

3. The drive should look as shown below once installed.

	![](./static/5-4_drive-installed.png)

4. Slide the drive carrier into the chassis and close the carrier handle, as shown below.

	![](./static/5-5_drive-carrier-installation.png)

### 5.3. Installing and Removing Fan Modules

1. Press the release clips on both sides of the fan module inward to disengage the retainers, then lift the 6056 fan module out.

	![](./static/5-6_fan-module-removal.png)

2. After removing all fan modules, rotate the locking tabs on both sides of the fan wall and remove the complete fan wall assembly, as shown below.

	![](./static/5-7_fan-wall-removal.png)

### 5.4. Installing and Removing PCIe Expansion Modules

1. Rotate the retaining plate 90 degrees and remove the blanking plate.

2. Select the required riser card.

3. Insert the required PCIe expansion card, such as a network adapter or RAID controller, into the appropriate slot.

	![](./static/5-8_pcie-expansion-card-installation-removal.png)

4. Rotate the retaining plate back into position and secure it.

5. Place the assembled PCIe module into the corresponding chassis slot and tighten the captive screw.

	![](./static/5-9_pcie-expansion-assembly-removal.png)

## 6. Specifications

|||
|---|---|
|Model|S5236|
|Chassis|4U|
|Processor|2 × SpacemiT V100 processors, 46 cores per processor, up to 2.4 GHz|
|Memory|16 DDR5 DIMM slots; 2 DDR5 DIMMs installed by default|
|Storage|Front:  24 × 3.5-inch SATA drives<br>Rear: 12 × 3.5-inch SATA drives and 2 × 2.5-inch NVMe drives|
|Networking|Standard configuration: 1 × OCP 3.0 network adapter, 1 × 25GbE dual-port network interface cards|
|I/O Expansion Slots|Supports 3 × RISER slots for 2 × network interface cards and 1 × RAID controller|
|I/O Ports|Front: 2 × USB 3.0 ports and 1 × VGA port<br>Rear: 2 × power inputs, 1 × VGA port, 2 × USB 3.0 ports, 1 × USB Type-C debug port, and 1 × management Ethernet port|
|Fans|N+1 redundant, hot-swappable fans; 12 × 6056 fans included as standard|
|Power Supply|Standard CRPS power supplies with 1+1 redundancy|
|System Management|Supports remote KVM, intelligent fan-speed control, and remote power control|
|Operating System|Main stream OSs support: Ubuntu, Red Hat, Fedora, Rocky Linux, openRuyi, openEuler, openKylin|
|Weight|55 kg|
|Noise|<55 dB|
|Operating Temperature|0°C ~ 40°C|
|Storage Temperature|-40°C ~ 55°C|
|Relative humidity|Operating: 35% ~ 80%<br>Storage: 20% ~ 93% (at 40°C)|
|Chassis Dimensions|820 × 447.4 × 176.9 mm (D × W × H)|
|Carton Dimensions|1173.5 x 661 x 384mm (D × W × H)|
