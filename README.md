# 简易信号源与示波器系统

> 基于 STM32G474VET6 的软硬件联合项目 —— 上位机示波器 + 下位机信号源 + 单片机模拟器

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![STM32](https://img.shields.io/badge/MCU-STM32G474VET6-03234B.svg)](https://www.st.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 项目介绍

本项目是 **北京交通大学 电子信息工程学院 通信 2302 班** 的课程设计项目。基于 STM32G474VET6 微控制器，借助 **Trae（DeepSeek-V4）** AI 编程助手，实现了完整的软硬件联调闭环。

系统由三部分构成：

| 组件 | 文件名 | 技术栈 | 功能 |
|:---|:---|:---|:---|
| **上位机** | `host_app.py` | Python + PyQt5 + pyqtgraph | 串口控制、波形设置指令发送、ADC 数据接收与实时波形显示 |
| **下位机固件** | `Core/Src/main.c` | C (HAL 库) | ADC 采集、DAC 波形输出、UART 收发、正弦波查表 |
| **单片机模拟器** | `mcu_simulator.py` | Python + pyserial | 无需真实硬件即可调试上位机，模拟波形数据生成与指令响应 |

> 该项目使用 AI 助手完成从协议设计、代码编写到文档生成的全流程开发。

### 通信协议

系统采用 极简 帧头-帧尾 协议，双向链路互为正反：

| 方向 | 帧头 | 有效载荷 | 帧尾 | 帧长 |
|:---|:---:|:---|:---:|:---:|
| 上位机 → 下位机 | `0x55` | 波形类型(1B) + 频率(2B) | `0xAA` | 5 Bytes |
| 下位机 → 上位机 | `0xAA` | ADC采样值(2B, 12-bit) | `0x55` | 4 Bytes |

---

## 目录结构

```
oscilloscope/
├── README.md                 # 本文件
├── mcu_simulator.py          # 下位机单片机模拟器
├── host_app.py               # 上位机示波器与信号源软件
├── Core/
│   └── Src/
│       └── main.c            # STM32 下位机固件（修改后）
└── screenshot.png            # 软件运行截图（需自行添加）
```

> 完整工程为 STM32CubeIDE 项目结构，此处仅展示核心源码文件。

---

## 环境依赖

### 上位机 & 模拟器（Python）

```bash
pip install pyserial pyqt5 pyqtgraph numpy
```

| 包 | 用途 |
|:---|:---|
| `pyserial` | 串口通信 |
| `PyQt5` | GUI 框架 |
| `pyqtgraph` | 高速波形渲染 |
| `numpy` | 数值计算 |

### 下位机（STM32）

- STM32CubeIDE（编译烧录）
- STM32G4xx HAL 库
- ST-Link 或串口下载器

---

## 使用方法

### 方式一：虚拟串口联调（无需硬件）

适用于纯软件调试。使用虚拟串口工具（如 [com0com](https://sourceforge.net/projects/com0com/) 或 [Virtual Serial Port Driver](https://www.virtual-serial-port.org/)）创建一对互连虚拟串口（如 `COM2 ↔ COM3`）。

1. **安装虚拟串口工具**，创建一对互连的虚拟 COM 口（例如 `COM2` 和 `COM3`）。

2. **启动单片机模拟器**（连接到 `COM2`）：

   ```bash
   python mcu_simulator.py COM2
   ```

   模拟器启动后将输出状态信息，等待上位机指令。

   ![软件运行截图](screenshot_simulator.png)

3. **启动上位机**（连接到 `COM3`）：

   ```bash
   python host_app.py
   ```

   在界面中选择 `COM3`，点击 **打开串口**。选择波形类型和频率（如正弦波 1000 Hz），点击 **发送波形设置**。

   - 右上角绘图区将动态显示模拟器发回的 ADC 采样波形
   - 模拟器终端将打印收到的波形设置指令

   ![软件运行截图](screenshot_host.png)

### 方式二：真实硬件运行

1. **烧录固件**：

   使用 STM32CubeIDE 打开项目，编译后通过 ST-Link 烧录到 STM32G474VET6 开发板。

2. **硬件连线**：

   > ⚠️ **关键步骤**：将 DAC 输出引脚与 ADC 输入引脚短接，形成信号自闭环。

   | 引脚 | 功能 | 连接 |
   |:---|:---|:---|
   | `PA4` | DAC1 通道 1 输出 | ──── 杜邦线短接 ──── |
   | `PA0` | ADC1 通道 1 输入 | ──── 杜邦线短接 ──── |
   | `PA9` | USART1 TX | 连接 USB-TTL 模块 RX |
   | `PA10` | USART1 RX | 连接 USB-TTL 模块 TX |
   | `GND` | 共地 | 连接 USB-TTL 模块 GND |

3. **连接 USB-TTL 模块到 PC**，确认串口号。

4. **启动上位机**：

   ```bash
   python host_app.py
   ```

   选择 USB-TTL 对应的串口号，波特率保持 **115200**，打开串口后发送波形设置即可。

---

## 测试结果

经过软硬件联调测试，系统运行稳定，各项指标均达到设计要求：

| 测试项目 | 结果 | 说明 |
|:---|:---:|:---|
| 串口收发 | ✅ 通过 | USB-TTL 115200bps，帧同步稳定，无误码 |
| 波形设置指令下发 | ✅ 通过 | 上位机可实时切换正弦波/方波并修改频率 |
| ADC 采样上传 | ✅ 通过 | 下位机每 ~1ms 发送一帧 ADC 数据，上位机正确解析并绘图 |
| 正弦波显示 | ✅ 通过 | 上位机实时绘制出平滑的正弦波形 |
| 方波显示 | ✅ 通过 | 方波跳变沿清晰，高/低电平准确 |
| 模拟器联调 | ✅ 通过 | 虚拟串口模式下，模拟器与上位机通信正常 |

### 已知限制 & 后续改进方向

- 主循环使用 `HAL_Delay(1)` 控制速率，约 1kHz 采样率。后续可改用定时器中断实现精确等间隔采样。
- 当前仅支持 USART1，多通道扩展可后续实现。
- 上位机 Y 轴固定 0~4096，后续可支持自动量程。
- DAC 输出不使用 DMA，高频率波形输出时可能引入软件抖动。

---

## 软件运行截图

> 请在项目根目录添加截图文件后，取消下方对应的注释。

<!--
### 上位机主界面
![上位机示波器界面](screenshot_host.png)

### 单片机模拟器终端
![模拟器运行截图](screenshot_simulator.png)

### 硬件实物连接
![硬件连线图](screenshot_hardware.jpg)

### 正弦波测试效果
![正弦波测试](screenshot_sine.png)

### 方波测试效果
![方波测试](screenshot_square.png)
-->

---

## 许可证

本项目采用 [MIT License](LICENSE) 开源。

---

<p align="center">
  <sub>北京交通大学 电子信息工程学院 通信 2302 班 — 2026</sub>
</p>
