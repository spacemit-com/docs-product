---
sidebar_position: 2
---

# K1 MUSE Pi Pro User Guide

## 1. Introduction

**MUSE Pi Pro** is a single-board computer integrating a RISC-V 8-core processor, onboard storage, general-purpose interface components and expansion ports onto a single PCB. It supports UEFI boot, multiple operating systems and versatile applications, making it a complete standalone computing system.

MUSE Pi Pro comes in a compact 1.8-inch board form factor, designed to deliver efficient computing performance under low-power, space-constrained scenarios. It is especially suitable for large language model applications, robotics, education & research and IoT devices, providing essential computing power and extensive interface expansion for the new era of AI.

## 2. Hardware

### 2.1 On-Board Resources Overview

![MUSE Pi Pro Board](./static/pi_pro_board.png)

> **Note:** Board appearance may vary slightly between hardware revisions.

### 2.2 Indicators and Buttons

#### LED Indicators

| LED   | Description       |
| ------ | -------- |
| **STAT (System Status)** | - **Off:** No power or hardware fault<br>- **Solid green:** System booted and running normally<br>- **Solid green for 3s → 1 blink:** Boot error (SPI Flash content or communication failure)<br>- **Solid green for 3s → 2 blinks:** External RAM error (DDR communication failure or memory damage)<br>- **Solid green for 3s → 3 blinks:** Kernel error (invalid image or storage corruption)<br>- **Solid green for 3s → 4 blinks:** GRUB/bootloader error (invalid or incompatible boot content) |

#### Buttons

| Button   | Description    |
| ---------- | -------- |
| **PWR (Power Button)** | - **Off:** Press and release after approximately 1 second to power on<br>- **Standby:** Press and release after approximately 1 second to wake the system<br>- **Normal operation:** Hold for approximately 3 seconds to force power off |
| **RST (Reset Button)**      | - **Short press:** System reset (cold reboot)                                                                                   |
| **FDL (Firmware Download)** | - **Hold while powering on / resetting:** Enter firmware flashing mode                                                          |

![Buttons](./static/JT6LbmgB9ogTOPx2PkjcNhfsnjf.png)

### 2.3 Interface Description

#### Power & Firmware Download Port (PWR)

- Connector: **USB Type-C**
- Supports USB-PD input at **5 V/3 A, 9 V/3 A, and 12 V/3 A**.
- In firmware download mode, the port supplies power and functions as a USB device. Connect it to a host computer to detect the board and flash firmware.

> **Important:** Use a USB cable with data lines; charge-only cables do not support flashing. For a stable firmware update, ensure the USB power source can supply at least **10 W**.

![Type-C](./static/XLvWbnBe6oKzrpxa5Uzc9mKnnKg.png)

#### M.2 M-Key Storage Expansion

- Connector: **M.2 (Key-M), height 3.2 mm**
- Supports **NVMe protocol**, 2230 form-factor SSDs
- PCIe 2.0 ×2 bandwidth

> **Important:** Hot-plug is **not supported**. Install or remove SSDs only when power is off.

![M.2](./static/Nm3XbpoC3om51AxAusDcRslOnXG.png)

#### HDMI Display Output

- Connector type: **HDMI Type-A**
- Used for UEFI boot configuration display
- Desktop OS display supports **1080p @ 60Hz**
- Hot-plug supported

#### MIPI DSI Display Interface (DISPLAY)

- Connector: **15-pin, 1.0 mm FFC**
- **2-lane MIPI DSI** interface with an I²C control channel and touch support
- With only a MIPI display connected, it is the primary display.
- When MIPI and HDMI displays are connected together, MIPI is the default primary display and HDMI is the extended display. Change the primary display in the operating system settings if needed.

> **Important:** Hot-plug for MIPI devices is **not supported**.

![DISPLAY](./static/Lxfobq9KFojMdVxzOQvc6AeTnAi.png)

#### Camera Input Interface CAMERA0

- Connector: **22-pin, 0.5 mm FFC**
- Compatible camera modules listed in:
  **[K1 AVL](https://cdn-resource.spacemit.com/file/%E8%8A%AF%E7%89%87/K1/K1_Key_Parts_AVL-V2.6-20251119.xlsm) – Key Component List**

![CAMERA0](./static/LLVibDZlAoUzoZxphA2c9sAdnKf.png)

> **Note:** For MIPI camera connection instructions and troubleshooting, see [MIPI Camera Usage and FAQ](https://www.spacemit.com/community/document/info?lang=en&nodepath=software/SDK/bianbu/user_guide/LXQt/Camera_FAQ.md).

#### Camera Input Interface CAMERA1

- Connector: **15-pin, 1.0 mm FFC**
- Compatible camera modules listed in the **[K1 AVL](https://cdn-resource.spacemit.com/file/%E8%8A%AF%E7%89%87/K1/K1_Key_Parts_AVL-V2.6-20251119.xlsm)**

![CAMERA1](./static/L0jUbUjaCoOXkCxTtIDcK1Oanng.png)

#### Audio Interface (AUDIO)

- Standard **3.5 mm audio jack**
- Uses the **ES8326 audio codec**. Select the interface in the operating system’s audio settings to test audio.

#### 1G Ethernet Port (1G ETH)

- Connector: **RJ45 with LED indicators**
- Supports **1000M/100M**, auto-negotiation

**Green LED (LINK SPEED):**

1. Solid green → Link established at highest supported speed
2. Off → Link established but not at top speed
3. Off when no link is established

**Yellow LED (ACTIVE):**

1. Off → No data traffic
2. Blinking → Active data transfer (faster blinking = higher traffic)
3. Off when no link is established

#### USB3 Host Interface

- Connector: **USB Type-A**
- Supports **USB 3.0 Host**
- Compatible with multiple devices simultaneously (keyboard, mouse, drive, USB camera, compute stick, etc.)
- Device compatibility list: **[K1 AVL](https://cdn-resource.spacemit.com/file/%E8%8A%AF%E7%89%87/K1/K1_Key_Parts_AVL-V2.6-20251119.xlsm)**

#### miniPCIe Expansion Slot

- Connector: **miniPCIe, height 9.9 mm**
- Supports **USB 2.0** and **PCIe 2.0 ×1**
- Compatible with standard full-size miniPCIe modules (4G/5G, wireless, network cards)

> **Important:** Hot-plug is **not supported**.

![miniPCIe](./static/FCjqb2RjPohLX4xvekbcoUsNnMg.png)

#### GPIO Header

- Connector: **2×20, 2.54 mm pitch**
- **PIN2 / PIN4:** 5 V output (up to 1 A) for fans or expansion boards
- **PIN6 / PIN8 / PIN10:** GND / debugUART_TX / debugUART_RX (from the host perspective)
- For GPIO usage, see the [GPIO guide](https://www.spacemit.com/community/document/info?lang=en&nodepath=software/SDK/buildroot/k1_buildroot/device/peripheral_driver/02-GPIO.md).
- For the MUSE Pi / MUSE Pi Pro expansion I/O pin definitions, see the [expansion I/O pinout](https://www.spacemit.com/community/document/info?lang=en&nodepath=software/SDK/bianbu/user_guide/LXQt/MUSEPi_and_MUSEPiPro_expansion_IO_pinout.md).
- GPIO voltage level: **3.3 V**; pins support multiplexed functions.

![GPIO](./static/CRNsbxdgGodPOsxIdqAcGEyJnqb.png)

### 2.4 Product Specifications

| Module | Description  |
| --- | --- |
| Processor | SpacemiT M1, 8-core 64-bit RISC-V processor with 2.0 TOPS AI performance |
| Display | - HDMI 1.4 Type-A (up to 1080p @ 60 Hz)<br>- 2-lane MIPI DSI FPC (up to 1080p @ 60 Hz) |
| Memory | LPDDR4X @ 2400MT/s, 8GB / 16GB options |
| Local Storage | eMMC 5.1, 64GB / 128GB options |
| Storage Expansion | - M.2 M-Key connector, 2230 size NVMe SSD <br>- MicroSD slot, supports UHS-II |
| Wireless | Onboard Wi-Fi 6 and Bluetooth 5.2, supports dual wireless via M.2/mPCIe |
| Network Port | 1 x Ethernet port, RJ45 connector, 1000M/100M auto-sensing |
| Audio | 3.5mm audio jack |
| USB | 4× USB 3.0 Type-A (host), 1× USB 2.0 Type-C (device/OTG) |
| Debug | UART TTL debug port + 3 buttons: reset / power / flash |
| I/O Expansion | - Standard M.2 M-Key slot (2230, supports SSD, PCIe-to-SATA, PCIe comm boards, etc.)<br>- Full-size miniPCIe slot (supports 4G/5G, PCIe wireless/network modules)<br>- 40-pin standard GPIO interface |
| MIPI Interfaces | - 1 x 2-lane MIPI DSI FPC 15-pin interface<br>- 1 x 4-lane MIPI CSI FPC 22-pin interface, 1 x 2-lane MIPI CSI FPC 15-pin interface |
| Form Factor | Single-board computer, FEMTO-ITX form factor, 85 mm × 56 mm (approximately credit-card sized) |
| OS | Bianbu Desktop, Ubuntu, OpenKylin, Deepin, Fedora and other OSs |
| Power | USB-PD: 5V/9V/12V @ 3A |
| Reliability | - ESD: ±4kV contact / ±8kV air, CE/FCC compliant<br>- Available in consumer-grade (-20°C to 70°C) or industrial-grade (-40°C to 85°C) versions |
| Structure | - Optional passive or active cooling heat sinks<br>- Optional metal chassis or acrylic case<br>- Optional touch screen or industrial terminal configurations |

### 2.5 Block Diagram

![Block Diagram](./static/QVGAbS5pEou7W9xYwn4cNaKFnsb.png)

## 3. Quick Start

### 3.1 Preparation

Since MUSE Pi Pro is a single-board computer, some peripherals are needed for working with it, in particular:

- A power supply
- A display
- An HDMI cable
- A keyboard
- A mouse

![](./static/EpmwbwKeSofjCIxP91pcBHq4nCh.png)

### 3.2 Powering On

Connect the required peripherals and power on the MUSE Pi Pro. On first boot, follow [3.3 Initial Setup](#33-initial-setup) to configure the system.

### 3.3 Initial Setup

K1 MUSE Pi Pro supports UEFI boot and configuration. Press **F2** within 3 seconds of powering on to enter UEFI setup, where you can select the boot medium and configure boot options.

![](./static/UzeVbTmnCowOmExaIswcyc1qnmf.png)

#### UEFI Configuration Guide

The UEFI setup interface provides the following functions:

- **Boot Manager**
  Use the **↑** and **↓** keys to select eMMC, SSD, USB drive, or SD card as the boot device. You can also select the UEFI Shell.

  ![](./static/DussbQopfo5C9RximKGcgFAenUc.png)
  
- **Boot Maintenance Manager**
  Open **Boot Options** and select **Change Boot Order**. Use **+** and **-** to adjust the boot priority. Press **Enter**, select **Commit Change and Exit**, then press **F10** to save the settings.
  ![](./static/G983bN6RMonWDXxmz09cksH4nDb.png)

- **UEFI Interactive Shell**
  On first entry, the shell displays the detected storage devices. Press any key except **Esc**, or wait 5 seconds, before entering commands. Type `help` to list supported commands and their descriptions.
  ![](./static/Unf4bd8KIoIzihx4ehKcJr5Gngc.png)

**Open-source UEFI repositories from SpacemiT:**
 - [edk2](https://gitee.com/bianbu-linux/edk2)
 - [edk2-platforms](https://gitee.com/bianbu-linux/edk2-platforms)

Refer to [UEFI firmware development for MUSE Pi Pro](https://mp.weixin.qq.com/s/s7S3pQesObrmAF_56Cq9Lg) for more details.

#### Bianbu OS Setup Guide

If you do not press **F2** within 3 seconds of powering on the MUSE Pi Pro, the system boots from onboard storage and starts the preinstalled Bianbu Desktop OS. On first boot, follow the configuration wizard. Connect a display, keyboard, and mouse to complete setup.

1. System Language

   Choose the system language. English and Chinese are displayed by default. If need more language options, just click the three dots below to show them.

   ![](./static/JRoobRffJofXQ8x5JxZc3EUpn1g.png)

2. Input Method

   Configure the MUSE Pi Pro’s keyboard layout and input method.

   ![](./static/MoIfbrH7jow5khxznDNcUXdyn5e.png)

3. Wireless Internet Connection

   Select a valid Wi-Fi network from the list and connect it. If there is no suitable Wi-Fi network, skip this setting by clicking on the upper right corner.

   ![](./static/JOgPbIWJwoWAHQxluzhcqFkGnSf.png)

4. Location Services

   Turning on location services can facilitate the usage experience, but it may also bring risks of location privacy leakage. Please be aware and careful!

   ![](./static/Lj8mbqTqzoFPeWxmsDRcyEI5nXb.png)

5. Time Zone

   Configure user time zone information. While online (i.e. Wi-Fi connected), the system can automatically synchronize the corresponding time zone, then user can search for cities to add settings.

   ![](./static/P9y8bMbz2oKURNxIbMPcAB13nlc.png)

6. Username & Password Account

   Set username and password

   ![](./static/Xnq4b4GIFoFDUmxoTv8cYjDdnZb.png)

   ![](./static/G8R3bsqhcosIAYxrP8oc8FBGn4d.png)

7. Setup Complete

   When setup is complete, click **Start using Bianbu** to open the desktop.

   ![](./static/AjGmbBkM2o8culxW4BmcWJw1nFg.png)

## 4. Firmware Flashing & Serial Port Debugging

### 4.1 Flashing Process

#### Via USB Type-C Cable

- When the device is powered off,

  - Press and hold the **Firmware Download (FDL)** button without releasing it
  - Connect the USB Type-C cable to the device and the host computer, which also supplies power to turn on the device itself
  - Release the **Firmware Download (FDL)** button
  - Use

    - Either the official **Titan Flasher** tool provided by **SpacemiT** as per description in the [Flashing Tool User Manual](https://www.spacemit.com/community/document/info?lang=en&nodepath=tools/user_guide/flasher_user_guide.md)
    - Or the **fastboot** command

    to proceed with the firmware flashing operation
- When the device is powered on and connected to the USB Type-C cable for power,

  - Press and hold the **Firmware Download (FDL)** button without releasing it
  - Press shortly the **Reset (RST)** button
  - Release the **Firmware Download (FDL)** button
  - Use

    - Either the official **Titan Flasher** tool provided by **SpacemiT** as per description in the [Flashing Tool User Manual](https://www.spacemit.com/community/document/info?lang=en&nodepath=tools/user_guide/flasher_user_guide.md)
    - Or the **fastboot** command

    to proceed with the firmware flashing operation

**Note:** Download the system image from [K1 Bianbu](https://www.spacemit.com/community/resources-download/Images%20Collects/K1/Bianbu).

![](./static/RoFhbwRnEodBcAxCeQfcpArdnLb.png)

### 4.2 Serial Port Debugging

#### Interface Connection

The host computer is normally connected to the TX, RX and GND of the MUSE Pi via the USB to TTL device. The signal interface connection is shown below.

![](./static/Q0H1bvBILoAzVwxGIudczWwLn0g.png)

#### Windows Serial Debugging

For this example, use MobaXterm. Connect the USB-to-TTL adapter to the board’s TX, RX, and GND pins, then check Device Manager to confirm that a COM port appears. In MobaXterm, select **Sessions** → **New Session** → **Serial**, choose the detected COM port, set the speed to **115200**, and click **OK** to open the serial terminal.

![](./static/E1p9bnV5voQcKbxQrvncVFnLn3b.png)

![](./static/FPsyb2sIMoIdMtxUFHvcysLinq9.png)

![](./static/OOH8bf04ZoFZ9sxt4JDc7Qown9b.png)

## 5. Precautions

The MUSE Pi Pro is designed for home, office, and industrial environments. Read these precautions before operating the board:

1. Do not hot-plug the display interface, CSI interface, or any expansion board.
2. Before unpacking or installing the board, take appropriate ESD precautions to prevent hardware damage.
3. Hold the board by its edges when handling it. Avoid touching exposed metal components to prevent ESD damage.
4. Place the board on a dry, level surface, away from heat sources, electromagnetic interference, radiation sources, and EMI-sensitive equipment such as medical devices.
5. Ensure adequate ventilation. For continuous full-load operation lasting 72 hours or longer, install the manufacturer’s heatsink or provide adequate cooling.

## 6. Open-Source Resources

**Structure Drawing:**

![](./static/AuLqbhcMOo206mxtvVfcwR6Nnje.png)

## 7. Appendix — Interface Pin Assignments

### 7.1 MIPI CSI High-Speed Connectors

The MUSE Pi Pro is equipped with one 4-lane MIPI CSI (FPC 22-pin) interface and one 2-lane MIPI CSI (FPC 15-pin) interface.

![](./static/AsqcbGXvaoYKR1xx014cLMQrnmb.png)

**15-Pin High-Speed Connector Pin Assignment**：

| pin | Signal Name |
|-----|----------|
| 1 | GND |
| 2 | MIPI_CSI3_DN0 |
| 3 | MIPI_CSI3_DP0 |
| 4 | GND |
| 5 | MIPI_CSI3_DN1 |
| 6 | MIPI_CSI3_DP1 |
| 7 | GND |
| 8 | MIPI_CSI3_CLKN |
| 9 | MIPI_CSI3_CLKP |
| 10 | GND |
| 11 | CAMERA1_PDN |
| 12 | CAM_MCLK1 |
| 13 | CAM_I2C1_SCL_3V3 |
| 14 | CAM_I2C1_SDA_3V3 |
| 15 | CSI_VCC33 |

![](./static/SJEJbRHcBoDjRxx4tCZcU724npc.png)

**22-Pin High-Speed Connector Pin Assignment**：

| pin | Signal Name |
|-----|----------|
| 1 | GND |
| 2 | MIPI_CSI1_DN0 |
| 3 | MIPI_CSI1_DP0 |
| 4 | GND |
| 5 | MIPI_CSI1_DN1 |
| 6 | MIPI_CSI1_DP1 |
| 7 | GND |
| 8 | MIPI_CSI1_CLKN |
| 9 | MIPI_CSI1_CLKP |
| 10 | GND |
| 11 | MIPI_CSI1_DN2 |
| 12 | MIPI_CSI1_DP2 |
| 13 | GND |
| 14 | MIPI_CSI1_DN3 |
| 15 | MIPI_CSI1_DP3 |
| 16 | GND |
| 17 | CAMERA0_PDN |
| 18 | CAM_MCLK0 |
| 19 | GND |
| 20 | CAM_I2C0_SCL_1833 |
| 21 | CAM_I2C0_SDA_1833 |
| 22 | CSI_VCC33 |

### 7.2 MIPI DSI Display Connector

The MUSE Pi Pro includes one 2-lane MIPI DSI FPC 15-pin interface.

![](./static/M1jLbBDcIomrEYx2whIcbUowncN.png)

**MIPI DSI FPC 15-Pin High-Speed Connector Pin Assignment**：

| pin | Signal Name |
|-----|----------|
| 1 | GND |
| 2 | MIPI_DSI1_LANE1_DN |
| 3 | MIPI_DSI1_LANE1_DP |
| 4 | GND |
| 5 | MIPI_DSI1_CLK_N |
| 6 | MIPI_DSI1_CLK_P |
| 7 | GND |
| 8 | MIPI_DSI1_LANE0_DN |
| 9 | MIPI_DSI1_LANE0_DP |
| 10 | GND |
| 11 | AP_I2C5_SCL_3V3 |
| 12 | AP_I2C5_SDA_3V3 |
| 13 | GND |
| 14 | LCD_VCC33 |
| 15 | LCD_VCC33 |

### 7.3 40pin Header

The development board supports a 40-pin dual-row header. The pin assignments are as follows:

![](./static/GPLWbgRYCoATDqxWtWOcDy49nTe.png)

| pin | Signal Name | Signal Name | pin |
|-----|----------|----------|-----|
| 1 | VCC3V3_SYS | VCC5V0_OUT | 2 |
| 3 | AP_I2C4_SDA_3V3 | VCC5V0_OUT | 4 |
| 5 | AP_I2C4_SCL_3V3 | GND | 6 |
| 7 | GPIO_70_3V3 | UART0_TXD_3V3 | 8 |
| 9 | GND | UART0_RXD_3V3 | 10 |
| 11 | GPIO_71_3V3 | GPIO_74_3V3 | 12 |
| 13 | GPIO_72_3V3 | GND | 14 |
| 15 | GPIO_73_3V3 | GPIO_91_3V3 | 16 |
| 17 | VCC3V3_SYS | GPIO_92_3V3 | 18 |
| 19 | SPI3_MOSI_3V3 | GND | 20 |
| 21 | SPI3_MISO_3V3 | GPIO_49_3V3 | 22 |
| 23 | SPI3_SCLK_3V3 | SPI3_CS_3V3 | 24 |
| 25 | GND | GPIO_50_3V3 | 26 |
| 27 | AP_I2C3_SDA_3V3 | AP_I2C3_SCL_3V3 | 28 |
| 29 | GPIO_51_3V3 | GND | 30 |
| 31 | GPIO_52_3V3 | GPIO_34_3V3 | 32 |
| 33 | GPIO_47_3V3 | GND | 34 |
| 35 | GPIO_48_3V3 | GPIO_35_3V3 | 36 |
| 37 | GPIO_33_3V3 | GPIO_46_3V3 | 38 |
| 39 | GND | GPIO_37_3V3 | 40 |

### 7.4 UART Debug Interface

Pins 6, 8, and 10 of the 40-pin header can be used for UART debugging. Their signals are GND, UART0_TXD, and UART0_RXD, respectively.

![](./static/Q0H1bvBILoAzVwxGIudczWwLn0g.png)

### 7.5 JTAG Debug Interface

The development board reserves a Primary JTAG debug channel on the 40-pin header with the following pin assignments:

| 40pin | Net Name        | JTAG Signal Name |
|-------|-----------------|------------------|
| 7     | GPIO_70_3V3     | PRI_TDI          |
| 11    | GPIO_71_3V3     | PRI_TMS          |
| 13    | GPIO_72_3V3     | PRI_TCK          |
| 15    | GPIO_73_3V3     | PRI_TDO          |

![](./static/pi_pro_jtag.png)

## 8. Frequently Asked Questions (FAQ)

For issues with firmware flashing, power supply, or Wi-Fi connections, refer to the [K1 FAQ](https://www.spacemit.com/community/document/info?lang=en&nodepath=software/SDK/bianbu/user_guide/LXQt/K1_FAQ.md).