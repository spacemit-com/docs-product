---
title: V100 G5201 AI Computing Server White Paper
sidebar_position: 2
---

# V100 G5201 AI Computing Server White Paper

Click to download **[V100 G5201 AI Computing Server White Paper (PDF)](https://cdn-resource.spacemit.com/file/product/V100/g5201_white_paper_en.pdf)**.

## 1. Overview

The G5201 is a 4U, high-density rackmount intelligent computing server powered by SpacemiT's in-house-developed RISC-V server-class V100 CPU. Designed for large-model inference, scientific computing, AI computing centers, data centers, and government, finance, healthcare, and energy applications, it combines high compute density, scalability, security, and broad compatibility with hardware and software for easy deployment and centralized management.
 
This independently developed intelligent server supports coordinated operation and flexible expansion of up to eight PCIe air-cooled accelerator cards. High-speed GPU interconnects, large system memory, high-performance GPU memory, and efficient data processing support large-model inference, scientific computing, cloud computing, and virtualization. Compatible with multiple mainstream accelerators and operating systems, enabling a secure, efficient, and flexible heterogeneous computing platform.


![](./static/1-1_g5201_front-view.PNG)
![](./static/1-1_g5201_rear-view.PNG)

## 2. Features
### 2.1. High Performance
The V100 G5201 AI computing server is powered by two V100 46-core processors. Each processor integrates 46 high-performance cores. The V100 cores operate at 2.4 GHz, and the KMH cores at 2.1 GHz. The processors are compatible with the RISC-V instruction set architecture and support link speeds of up to 32 Gbps. The server supports up to eight GPUs and integrates eight DDR5 memory controllers. Built on the cache-coherent on-chip interconnect of the SpacemiT V100 46-core processors, the system delivers leading compute performance, memory bandwidth, and I/O expansion capability for large internet data centers and other demanding deployments.

### 2.2. High Reliability
Deep software and hardware optimization and intelligent thermal control help ensure continuous and reliable system operation. Multiple RAID protection levels and power-loss protection improve data reliability. Efficient 1+1 redundant power supplies provide additional protection for server operation.

Optional three-proof treatment is available to protect critical components against mold, humidity, and salt spray.

### 2.3. High Expandability
The system supports one OCP 3.0 expansion slot and enables non-disruptive BIOS and BMC controller upgrades and maintenance. It supports up to eight GPUs, as well as mainstream RAID controllers, network adapters, Mini PCIe cards, and other expansion cards. Two front-panel full-featured Type-A ports support high-speed USB 3.0 data transfer. An optional high-definition display and control module is available, and PCIe 5.0 support is provided.

## 3. Logical Architecture Diagram
The V100 G5201 AI computing server connects its two SpacemiT V100 46-core processors using two X8_C2C links, each operating at 32 Gbps. Each processor supports up to 52 lanes of PCIe 5.0, enabling expansion through MCIO, risers, OCP, USB, SATA, and other interfaces. Each processor integrates eight DDR5 memory controllers, supporting up to 16 DDR5 DIMM slots in the system.

The logical block diagram is shown below:

![](./static/3-1_motherboard-block-diagram.png)

## 4. Description
### 4.1. CPU
The V100 G5201 AI computing server uses two SpacemiT V100 46-core high-performance general-purpose processors. The SpacemiT V100 is a high-performance RISC-V processor based on XiangShan cores and SpacemiT-developed cores. It delivers 25 TOPS of combined compute performance per socket at INT8 and is compatible with the RISC-V instruction set architecture. Each processor integrates eight dual-channel DDR5-4800 interfaces and 52 lanes of PCIe 5.0, and supports direct two-socket processor-to-processor expansion.

Processor specifications:

- CPU: Two SpacemiT V100 processors
- Clock frequency: X100 cores at 2.2-2.4 GHz; KMH cores at 2.1 GHz
- Physical cores: 46 per processor, comprising 40 X100 cores and 6 KMH cores
- X100: Single-core SPECint2006 ≥ 9.0/GHz; supports the RVA23 Profile
- KMH: Single-core SPECint2006 ≥ 15.0/GHz
- Thermal design power (TDP): 120 W
- Memory channels: Eight 72-bit dual-channel DDR5-4800 interfaces, with ECC support on the data channel

### 4.2. Memory
#### 4.2.1. Memory Installation Locations
The rack server supports 16 GB, 32 GB, 64 GB, and 128 GB DDR5 memory, depending on the model, and supports up to 16 RDIMMs.

![](./static/4-1_dimm-layout.png)

The table below shows supported DIMM population configurations and installation locations.

![](./static/4-2_dimm-population-and-installation-locations.png)

#### 4.2.2. Memory Usage Notes

- Supports single-rank and dual-rank memory

- Supports RDIMMs

- Supports ECC

- Supports 1DPC

- Supports up to 16 DIMMs. Memory must be installed in matching locations on both CPUs.

- The maximum memory data rate supported by the CPU is 4800 MT/s.

- All memory installed in a server must be of the same brand and model.

### 4.3. Boards
#### 4.3.1. Motherboard

The motherboard is shown below.

![](./static/4-3_motherboard-layout.png)

|No.|Description|No.|Description|
|--|--|--|--|
|1|Chassis intrusion switch|12|PSU 1 connector|
|2|MCIO x8 connectors (CPU 0) x2|13|PSU 2 connector|
|3|Front USB 3.0 connector|14|GPU power connector|
|4|Front VGA connector|15|Rear drive backplane power connectors x2|
|5|Front drive backplane power connectors x2|16|Fan control board power connectors x2|
|6|Riser cable power connectors x3|17|MCIO x8 connectors (CPU 1) x2|
|7|M.2 connector|18|Button and indicator connector|
|8|Debug I/O board slot|19|Front backplane BMC management connector|
|9|SCM board slot|20|Fan control connector|
|10|OCP network adapter slot|21|MCIO x8 connectors (CPU 1) x3|
|11|Rear drive status indicator connector|22|MCIO x8 connectors (CPU 0) x3|

#### 4.3.2. BMC Board

The BMC board is shown below.

![](./static/4-4_bmc-board-layout.png)

|No.|Description|No.|Description|
|--|--|--|--|
|1|VGA port|4|System serial port (Type-C)|
|2|BMC management network port|5|BMC TF card slot|
|3|USB 3.0 x 2|||

#### 4.3.3. Fan Control Board

The fan control board is shown below.

![](./static/4-5_fan-control-board-layout.png)

|No.|Description|No.|Description|
|--|--|--|--|
|1|Ten 6056 fans|3|Fan board control connector|
|2|Two fan board power connectors|||

#### 4.3.4. Drive Backplane

The drive backplane is shown below.

![](./static/4-6_drive-backplane.png)

|No.|Description|No.|Description|
|--|--|--|--|
|1|MCIO connector|3|12-pin power connector|
|2|SlimSAS connector|4|Drive connector|

#### 4.3.5. Power Distribution Board

The power distribution board is shown below.

![](./static/4-7_power-distribution-board.png)

|No.|Description|No.|Description|
|--|--|--|--|
|1|PSU power connector|3|CRBS power GF connector|
|2|BMC mezzanine connector|||

![](./static/4-8_power-distribution-board-detail.png)

|No.|Description|No.|Description|
|--|--|--|--|
|1|PSU power connector|2|CRBS power GF connector|

#### 4.3.6. OCP Riser Board

![](./static/4-9_ocp-riser-board.png)

|No.|Description|No.|Description|
|--|--|--|--|
|1|MCIO connector|3|Power connector|
|2|BMC mezzanine connector|4|20-pin low-speed connector|

#### 4.3.7. Switch Board

![](./static/4-10_switch-board.png)

|Label|Description|Label|Description|
|--|--|--|--|
|A|MCIO connector|C|Power connector|
|B|PCIe slot (for GPU installation)|E|BMC control interface|

### 4.4. Panels
#### 4.4.1. Left and Right Front Panel Ears

![](./static/4-11_left-and-right-front-panel-ears.png)

The image above shows the front-panel buttons and LED indicators. Each button and indicator has a specific function and status indication, as described in the image below:

![](./static/4-12_front-panel-indicators-and-ports.png)

#### 4.4.2. Drive LEDs

![](./static/4-13_drive-leds.png)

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

![](./static/4-14_rear-panel-layout.png)

|No.|Description|No.|Description|
|--|--|--|--|
|1|GPU card location|3|BMC card location|
|2|OCP card location|4|PSU module locations|

#### 4.4.4. Front Panel

![](./static/4-15_front-panel-layout.png)

|No.|Description|No.|Description|
|--|--|--|--|
|1|Network adapter/RAID controller location|3|SATA drive locations|
|2|NVMe drive locations|4|Fan locations|

#### 4.4.5. PSU Modules

![](./static/4-16_psu-module.png)

- Supports four power supply modules, rated at 2000 W each
- Supports hot-swap replacement
- With four power supply modules installed, supports N+1 redundancy
- All power supply modules installed in the same server must have the same part number (P/N).

## 5. Installation
### 5.1. General Dimensions

![](./static/5-1_chassis-dimensions.png)

### 5.2. Removing the Chassis Top Cover

![](./static/5-2_top-cover-removal.png)

1. Loosen the top-cover retaining screws on both sides in the direction indicated by the arrows.
2. Press the top-cover release button.
3. Slide the cover toward the rear of the chassis.
4. Lift the cover off the chassis.

### 5.3. Installing and Removing Drives

1. Press the latch to release the drive carrier. Once the handle pops out, use it to pull the carrier from the chassis.

	![](./static/5-3_drive-carrier-removal.png)

2. Align the 3.5-inch drive with the mounting holes in the drive tray and secure it with screws, as shown below.

	![](./static/5-4_drive-installation.png)

3. The drive should look as shown below once installed.

	![](./static/5-5_drive-installed.png)

4. Slide the drive carrier into the chassis and close the carrier handle, as shown below.

	![](./static/5-6_drive-carrier-installation.png)

### 5.4. Installing and Removing Fan Modules

1. Press the release clips on both sides of the fan module inward to disengage the retainers, then lift the 6056 fan module out.

	![](./static/5-7_fan-module-removal.png)

2. After removing all fan modules, rotate the locking tabs on both sides of the fan wall and remove the complete fan wall assembly, as shown below.

	![](./static/5-8_fan-wall-removal.png)

## 6. Specifications
|||
|--|--|
|Model|G5201|
|Chassis|4U|
|Processor|2 × SpacemiT V100 processors, 46 cores per processor, up to 2.4 GHz|
|Memory|16 DDR5 DIMM slots|
|Storage|Front: 8 × SATA drives + 4 × NVMe drives <br>Rear: 2 × 2.5-inch SATA drives |
|GPU|Supports 8 × GPU cards rated at up to 600 W each|
|Networking|Standard configuration: 1 × OCP 3.0 network adapter, 4 × 400GbE RoCE network cards|
|I/O Expansion Slots|PCIE_SW board: 12 PCIe expansion slots<br>MCIO adapter board: 5 PCIe expansion slots|
|I/O Ports|Front: 2 × USB 3.0 ports and 1 × VGA port<br>Rear: 2 × power inputs, 1 × VGA port, 2 × USB 3.0 ports, 1 × USB Type-C debug port, and 1 × management Ethernet port|
|Fans|N+1 redundant, hot-swappable fans; 12 × 6056 fans included as standard|
|Power Supply|4 standard CRPS power supplies with N+1 redundancy|
|System Management|Supports remote KVM over IP, intelligent fan-speed control, and remote power control|
|Operating System|Main stream OSs support: Ubuntu, Red Hat, Fedora, Rocky Linux, openRuyi, openEuler, openKylin|
|Weight|Approx. 70～90 kg|
|Noise|<55 dB|
|Operating Temperature|0 °C to 40 °C|
|Storage Temperature|-40 °C to 55 °C|
|Relative Humidity|Operating: 35% to 80%<br>Storage: 20% to 93% (at 40°C)|
|Chassis Dimensions|895 × 447.4 × 176.8 mm (D × W × H)|
|Carton Dimensions|1173.5 x 661 x 384mm (D × W × H)|
