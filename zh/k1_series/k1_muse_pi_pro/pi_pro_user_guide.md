---
sidebar_position: 2
---

# K1 MUSE Pi Pro 用户使用指南

## 1. 产品简介

K1 MUSE Pi Pro 单板计算机将 RISC-V 8 核处理器、板载存储器、通用接口和扩展接口集成在同一块电路板上，支持 UEFI 启动以及多种操作系统和应用，是一款完整的计算机系统。K1 MUSE Pi Pro 采用 1.8 寸单板设计，适用于大语言模型应用、机器人、教育科研和物联网等对低功耗和紧凑尺寸有要求的场景，并提供丰富的接口扩展能力。

## 2. 硬件描述

### 2.1 资源概览

![MUSE Pi Pro Board](./static/pi_pro_board.png)

> **备注**：主板外观可能因为硬件版本不同而有细微的差别

### 2.2 指示灯和按键

**指示灯**

| 指示灯 | 状态说明 |
|--------|----------|
| **状态指示灯 STAT** | - 熄灭：未连接电源或异常<br>- 绿色常亮：系统启动完成，正常运行；<br>- 绿色常亮3s后闪烁1次：Boot异常，代表SPI FLASH内容或通讯异常；<br>- 绿色常亮3s后闪烁2次：外部RAM异常，代表DDR通讯异常或内存损坏；<br>- 绿色常亮3s后闪烁3次：Kernel异常，代表烧写镜像有误或介质损坏；<br>- 绿色常亮3s后闪烁4次：Grub异常，代表引导内容有误或不适配； |

**按键**

| 按键 | 使用说明 |
|------|----------|
| **电源按键 PWR** | - 关机状态：按下约 1 秒后松开以开机<br>- 待机状态：按下约 1 秒后松开以唤醒系统<br>- 正常运行状态：按住约 3 秒以强制关机 |
| **复位按键 RST** | - 短按：电源复位，系统强制重启 |
| **固件烧录 FDL** | - 按住：插入电源或电源复位，进入烧录模式 |

![图片](./static/pi_pro_buttons.jpg)

### 2.3 接口说明

#### 电源和烧录接口 PWR

- 类型：USB Type-C；
- 支持 USB-PD 协议供电，支持 5V/3A、9V/3A 和 12V/3A；
- 进入烧录模式时，接口同时接受电源和USB device，通过USB Type-C与上位机连接，可被扫描和识别到设备，支持烧录升级操作。

> **注意**：烧录时，USB线缆须为数据通讯线缆，仅支持充电USB线缆无法烧录，为了系统升级过程稳定，请确保USB有10W及以上的供电功率

![图片](./static/pi_pro_typec.png)

#### 存储扩展接口 M.2-M key

- 类型：3.2mm高度M.2连接器；
- 支持NVMe协议，尺寸为2230，PCIe2.0 x2带宽。

> **注意**：不可热插拔SSD，移除或安装请在下电状态下进行。

![图片](./static/pi_pro_m2m.png)

#### 显示接口 HDMI

- 类型：HDMI Type-A；
- HDMI为UEFI启动配置界面显示接口，桌面操作系统显示界面支持1080P@60Hz，支持热插拔。

#### 显示接口 DISPLAY

- 类型：15pin，1mm间距软排线连接器；
- 接口为MIPI DSI-2lanes，带I2C通道，支持触控；
- 显示接口仅连接MIPI屏幕时，MIPI屏幕为主显示屏；
- 当MIPI屏与HDMI屏同时连接时，默认主屏幕为MIPI屏，HDMI为副屏扩展；如需将HDMI屏设置为主屏，可在操作系统内修改；

> **注意**：不可热插拔MIPI设备，移除或安装请在下电状态下进行。

![图片](./static/pi_pro_display.png)

#### 摄像输入接口 CAMERA0

- 类型：22pin，0.5mm间距软排线连接器；
- 摄像模组兼容列表，详见 [K1关键物料AVL](https://cdn-resource.spacemit.com/file/%E8%8A%AF%E7%89%87/K1/K1_Key_Parts_AVL-V2.6-20251119.xlsm)。

![图片](./static/pi_pro_cam0.png)

> 注：有关 MIPI 摄像头的连接方法及常见问题，请参阅 [MIPI 相机使用及常见问题](https://www.spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/bianbu/user_guide/LXQt/Camera_FAQ.md)。

#### 摄像输入接口 CAMERA1

- 类型：15pin，1mm间距软排线连接器；
- 摄像模组兼容列表，详见[K1 关键物料AVL](https://cdn-resource.spacemit.com/file/%E8%8A%AF%E7%89%87/K1/K1_Key_Parts_AVL-V2.6-20251119.xlsm)。

![图片](./static/pi_pro_cam1.png)

#### 音频耳机接口 AUDIO

- 类型：标准3.5mm耳机接口；
- 对应音频编解码芯片为 ES8326，可在操作系统设置中选择该接口并测试音频效果。

#### 有线以太网接口 1G ETH

- 类型：RJ45，带黄绿指示灯；
- 支持1000M/100M速率，自适应切换；
- 网口绿色LED为LINK SPEED指示灯，指示链接情况和链接速率：
  1）LINK SPEED绿色常亮，链路建立且为最高速率状态；  
  2）LINK SPEED熄灭，链路建立但处于非最高速率状态；  
  3）链路未建立时，LINK SPEED不点亮，保持熄灭状态；
- 网口黄色LED为ACTIVE指示灯，指示链路活跃状态：
  1）ACT灯熄灭，链路无数据传输；  
  2）ACT灯黄色闪烁，链路有数据传输，处于活跃状态，越活跃闪烁频次越快；  
  3）链路未建立时，ACT不点亮，保持熄灭状态；

#### 通用串行总线接口 USB3

- 类型：USB Type-A；
- 即插即用，支持USB3.0 host协议；
- 可同时连接键盘、鼠标、硬盘、USB 摄像头和 USB 计算棒等多个设备。USB 设备兼容列表请参阅 [K1 关键物料 AVL](https://cdn-resource.spacemit.com/file/%E8%8A%AF%E7%89%87/K1/K1_Key_Parts_AVL-V2.6-20251119.xlsm)。

#### 高速扩展接口 miniPCIe

- 类型：9.9mm高miniPCIe 连接器；
- 同时支持USB2.0和PCIe2.0 x1，USB和PCIe设备兼容列表，详见[K1 关键物料AVL](https://cdn-resource.spacemit.com/file/%E8%8A%AF%E7%89%87/K1/K1_Key_Parts_AVL-V2.6-20251119.xlsm)；
- 可安装标准miniPCIe全宽尺寸模组。

> **注意**：不可热插拔miniPCIe设备，移除或安装请在下电状态下进行。

![图片](./static/pi_pro_pcie.png)

#### 通用输入输出接口 GPIO

- 类型：2.54mm间距，2*20排针；
- PIN2、PIN4为5V，可作为散热风扇，扩展板供电使用，最大输出电流为1A；
- PIN6、PIN8、PIN10 分别为 GND、debugUART_TX（主机侧发送端）和 debugUART_RX（主机侧接收端），可用作调试串口；
- GPIO 接口使用方法请参阅 [GPIO 使用指南](https://www.spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/buildroot/k1_buildroot/device/peripheral_driver/02-GPIO.md)。
- MUSE Pi / MUSE Pi Pro 扩展 I/O 定义请参阅 [扩展 I/O 引脚定义](https://www.spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/bianbu/user_guide/LXQt/MUSEPi_and_MUSEPiPro_expansion_IO_pinout.md)。
- GPIO电平域为3.3V，支持多功能复用，引脚定义和资源如下图；
![图片](./static/pi_pro_gpio.png)

### 2.4 产品规格

| 模块 | 描述  |
| --- | --- |
| 处理器 | SpacemiT M1，8 核 64 位 RISC-V 处理器，融合 2.0 TOPS AI 算力 |
| 显示 | - HDMI 1.4 Type-A 接口，最高支持 1080p @ 60 Hz<br>- 2-lane MIPI DSI FPC 接口，最高支持 1080p @ 60 Hz |
| 内存 | LPDDR4X，2400MT/s 速率，可选配 8GB/16GB 容量 |
| 本地存储 | eMMC5.1，可选配 64GB/128GB 容量 |
| 扩展存储 | - M.2 M-Key 连接器，可装配 2230 尺寸 NVMe SSD<br>- Micro SD 卡接口，支持 UHS-II 模式存储卡 |
| 无线通讯 | 板载 WiFi6&BT5.2，并支持通过 M.2/mPCIe 连接器，扩展为双无线通讯 |
| 有线网络 | 支持一路以太网，RJ45 接口，1000M/100M 自适应速率 |
| 音频接口 | 3.5mm 音频耳麦接口 |
| USB 接口 | 4 路 USB3.0 Type-A host 接口，1 路 USB2.0 Type-C device 接口 |
| 调试接口 | UART 串行 TTL 调试接口，附带 3 个侧边按键，用于硬件复位、开关机和烧录升级 |
| IO 扩展接口 | - 标准 M.2 M-Key 定义的连接器卡槽，可安装 2230 长度的 M.2 板卡，支持 SSD、PCIe 转SATA、PCIe 通讯板卡等<br>- 标准 miniPCIe 定义的连接器卡槽，可安装全宽 miniPCIe 板卡，支持 4G/5G 模块、PCIe 无线通讯模块和 PCIe 网络模块<br>- 40Pin 标准 GPIO 接口 |
| MIPI接口 | - 1 路 2lanes MIPI DSI FPC 15p 接口<br>- 1 路 4lanes MIPI CSI FPC 22p 接口，1 路 2lanes MIPI CSI FPC 15p 接口 |
| 外观形态 | 单板计算机，遵循 FEMTO-ITX 定义尺寸，85 mm × 56 mm，约为信用卡大小 |
| 操作系统 | 支持 Bianbu Desktop、Ubuntu、OpenKylin、Deepin、Fedora 等操作系统 |
| 电源输入 | 支持 USB-PD 协议供电，支持 5V/3A、9V/3A 和 12V/3A |
| 可靠性 | - 外设接口 ESD 可防护接触 ±4kV，空气 ±8kV；满足 CE、FCC 等电磁兼容认证标准<br>- 可选消费级 -20℃~70℃ 或工业级 -40℃~85℃ |
| 结构 | - 可选配被动或主动风冷散热器 <br>- 可选配钣金机箱或亚克力外壳<br>- 可选配触摸屏或工业接线端子多种配置 |

### 2.5 逻辑框图

![图片](./static/pi_pro_block.png)

## 3. 快速上手

### 3.1 使用前准备

MUSE Pi Pro 是单板计算机，使用前需要连接必要的外设：

- 一个电源
- 一台显示器
- 一根 HDMI 线缆
- 一个键盘
- 一个鼠标

![图片](./static/pi_pro_start.png)

### 3.2 开机启动

连接所需外设并接通电源，MUSE Pi Pro 即可启动。首次启动时，请按照 [3.3 首次启动配置](#33-首次启动配置) 完成系统设置。

### 3.3 首次启动配置

K1 MUSE Pi Pro 支持 UEFI 启动和配置。开机后 3 秒内按下 F2 键可进入 UEFI 设置界面。您可以在此选择启动介质并配置启动选项。

![图片](./static/pi_pro_uefi1.png)

#### UEFI 配置指引：

   按 F2 键进入 UEFI 设置界面后，可使用以下功能：

- **启动管理 Boot Manager**  
   通过 Boot Manager 菜单中的 ↑ 和 ↓ 键选择 eMMC、SSD、USB 硬盘或 SD 卡启动，也可选择进入 UEFI Shell。

   ![图片](./static/pi_pro_boot0.png)

- **启动维护 Boot Maintenance Manager**  
   在 Boot Maintenance Manager 菜单中进入 Boot Options，选择 Change Boot Order 设置启动介质优先级。按 + 或 - 调整顺序，再按 Enter，选择 Commit Change and Exit 提交更改并返回主菜单，最后按 F10 保存设置。

   ![图片](./static/pi_pro_boot1.png)

- **交互命令行 UEFI Interactive Shell**  
   首次进入 UEFI Interactive Shell（支持 V2.2 版本）时，系统会显示检测到的存储设备。按任意键（Esc 除外）或等待 5 秒后，即可输入命令。输入 `help` 可查看支持的命令及其说明。

   ![图片](./static/pi_pro_uefi2.jpg)

**进迭时空开源UEFI源码仓库**：  
  - [edk2](https://gitee.com/bianbu-linux/edk2)
  - [edk2-platforms](https://gitee.com/bianbu-linux/edk2-platforms)

参考 **[基于MUSE Pi Pro的UEFI固件制作](https://mp.weixin.qq.com/s/s7S3pQesObrmAF_56Cq9Lg)**

#### Bianbu 操作系统配置指引

如果您的 MUSE Pi Pro 在开机后 3 秒内未按下 F2 键，系统将默认从板载存储介质启动，进入预装的 Bianbu 操作系统。首次启动时，系统会运行配置向导。您需要连接显示器、键盘和鼠标来完成设置。

1. 系统语言

   此页面帮助您配置系统的语言，默认显示 English 和中文，如需更多语言，可点击下方三个点，弹出更多选项

   ![图片](./static/bianbu_desk0.png)

2. 输入法

   此页面帮助您配置系统的键盘布局和输入法

   ![图片](./static/bianbu_desk1.png)

3. 无线上网
   此页面帮助您连接到 WiFi 网络，从列表中选择您的网络并进行连接；如暂未有合适 WiFi 网络，可在左上角选择跳过该设置

   ![图片](./static/bianbu_desk2.png)

4. 位置服务  
   页面可选择是否打开位置服务，如打开位置服务可便捷您的使用体验，但相应的可能会带来位置隐私泄露的风险

   ![图片](./static/bianbu_desk3.png)

5. 时区
   此页面帮助配置您所在时区信息，联网状态下系统能够自动同步相应时区时间，可以搜索城市来添加设置

   ![图片](./static/bianbu_desk4.png)

6. 设置您的用户名和密码
   该页面帮助您设置用户名和密码，请牢记您的密码

   ![图片](./static/bianbu_desk5.png)  
   ![图片](./static/bianbu_desk6.png)

7. 配置完成
   配置完成后，点击“开始使用 Bianbu”即可进入桌面。

   ![图片](./static/bianbu_desk7.png)

## 4. 安装调试指引

### 4.1 安装操作系统

#### Type-C 数据线烧录

- **设备未上电，处于关机状态时**
  1）按住 “固件烧录FDL按键” 不松开  
  2）插上Type-C 数据线，与上位机电脑连接，并供电给设备开机  
  3）松开 “固件烧录FDL按键”  
  4）通过进迭时空官方刷机工具 Titan 或者 fastboot 命令即可进行操作

- **设备已插上 USB Type-C 数据线供电，并处于开机状态时**
  1）按住 “固件烧录FDL按键”不松开  
  2）短按“复位按键RST按键”  
  3）松开 “固件烧录FDL按键”  
  4）通过进迭时空官方刷机工具 Titan 或者 fastboot 命令即可进行操作

> **备注**：进迭时空官方刷机工具使用手册请访问链接：[刷机工具使用手册](https://www.spacemit.com/community/document/info?lang=zh&nodepath=tools/user_guide/flasher_user_guide.md)
>
> 镜像下载地址：[K1 Bianbu](https://www.spacemit.com/community/resources-download/Images%20Collects/K1/Bianbu)

![图片](./static/pi_pro_button2.png)

### 4.2 串口调试

#### 接口连接

上位机经 USB 转 TTL 设备与 MUSE Pi Pro主板接口的 TX、RX、GND 正常连接。接口信号如图：

![图片](./static/pi_pro_debug.png)

#### Windows 系统调试

以 MobaXterm 为例。请先正确连接硬件串口，并在设备管理器的“端口（COM 和 LPT）”中确认已识别到 COM 端口。

![图片](./static/debug1.jpg)

打开 MobaXterm，选择“Sessions”→“New Session”，在弹出的对话框中选择“Serial”。在“Serial port”中选择上一步识别到的 COM 端口，将“Speed”设为 115200，然后点击“OK”进入串口终端。

![](./static/FPsyb2sIMoIdMtxUFHvcysLinq9.png)

## 5. 注意事项

K1 MUSE Pi Pro 可用于家居、办公或工业环境。操作前请阅读以下注意事项：

1）任何情况下均不可对屏幕接口、CSI 接口及扩展板进行热插拔操作。
2）拆封或安装单板计算机前，请采取必要的防静电措施，避免静电放电（ESD）损坏硬件。
3）搬运单板计算机时请握持板边，避免触碰板上裸露的金属部分，以免静电损坏元器件。
4）请将单板计算机放置在干燥、平整的表面，并远离热源、电磁干扰源、辐射源及对电磁辐射敏感的设备（如医疗设备）。
5）请将单板计算机放置在通风良好的环境中。若需连续满载运行 72 小时或以上，请安装原厂散热器或采取有效的散热方案。

## 6. 开源资料

**结构尺寸图**：

![图片](./static/pi_pro_dimen.png)

## 7. 附录——接口线序

### 7.1 MIPI CSI 高速连接器

MUSE Pi Pro上配备了1路 4lanes MIPI CSI FPC 22p接口与1路 2lanes MIPI CSI FPC 15p接口。

![图片](./static/pi_pro_mipi.png)

**15pin高速连接器接口线序如下**：

| pin | 信号名称 |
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

![图片](./static/pi_pro_mipi1.png)

**22pin高速连接器接口线序如下**：

| pin | 信号名称 |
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

### 7.2 MIPI DSI屏连接座

MUSE Pi Pro上配备了1路 2lanes MIPI DSI FPC 15p接口。

![图片](./static/pi_pro_mipi2.png)

**MIPI DSI FPC 15pin高速连接器接口线序如下**：

| pin | 信号名称 |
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

### 7.3 40pin 接口

开发板支持40pin双排插针，线序如下：

![图片](./static/pi_pro_pins.png)

| 引脚 | 信号名称 | 信号名称 | 引脚 |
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

### 7.4 UART 调试接口

40-pin 双排插针的 pin 6、8、10 可用于 UART 调试，对应 GND、UART0_TXD 和 UART0_RXD。

![图片](./static/pi_pro_connect.png)

### 7.5 JTAG 调试接口

开发板在 40pin 接口中预留 Primary JTAG 调试通道，线序如下：

| 40pin | 网络名称        | JTAG 信号名称 |
|-------|-----------------|--------------|
| 7     | GPIO_70_3V3     | PRI_TDI      |
| 11    | GPIO_71_3V3     | PRI_TMS      |
| 13    | GPIO_72_3V3     | PRI_TCK      |
| 15    | GPIO_73_3V3     | PRI_TDO      |

![图片](./static/pi_pro_jtag.png)

## 8. 常见问题解答（FAQ）

如在烧录、供电或 Wi-Fi 连接过程中遇到问题，请参阅 [K1 常见问题解答](https://www.spacemit.com/community/document/info?lang=zh&nodepath=software/SDK/bianbu/user_guide/LXQt/K1_FAQ.md)。