# STM32安全 OTA 升级系统设计方案总结

## 1. 系统概述
本方案实现了一个基于 **STM32F411CE** 的高可靠性 OTA（Over-The-Air）固件升级系统。
- **传输协议**：Ymodem (支持断点续传)
- **安全机制**：AES-256 加密传输 + 静态存储加密
- **存储机制**：外部 SPI Flash (W25Q64) 暂存与备份
- **核心特性**：**掉电保护**、**双备份区**、**失败自动回滚 (Rollback)**

---

## 2. 硬件与存储架构

### 2.1 硬件环境
| 项目           | 描述                                         |
| :------------- | :------------------------------------------- |
| **MCU**        | STM32F411CE (Cortex-M4)                      |
| **外部 Flash** | W25Q64 (SPI 接口, 8MB)                       |
| **EEPROM**     | AT24C02 (I2C 接口, 2KB)                      |
| **通信接口**   | USART1 (115200 bps, DMA + IDLE 空闲中断接收) |

### 2.2 内存映射 (Memory Map)
系统将存储空间划分为以下关键区域：

| 存储介质       | 区域名称                  | 地址/标识       | 用途说明                                                     |
| :------------- | :------------------------ | :-------------- | :----------------------------------------------------------- |
| **内部 Flash** | **Bootloader**            | `0x0800 0000`   | 启动引导程序，负责管理升级、解密、回滚和跳转。               |
| **内部 Flash** | **APP 运行区**            | `0x0800 8000`   | 当前正在运行的用户应用程序。                                 |
| **W25Q64**     | **Block A** (备份/下载区) | `BLOCK_1`       | 1. **暂存**下载下来的加密固件包<br>2. **备份**从内部 Flash 读取的旧版固件 |
| **W25Q64**     | **Block B** (解密/缓冲区) | `BLOCK_2`       | 存放经 AES 解密后的**明文固件**，准备写入内部 Flash。        |
| **EEPROM**     | **标志位区**              | `0x00` ~ `0x05` | 掉电不丢失存储区，保存 OTA 状态 (`ota_state`) 和固件大小。   |

---

## 3. 软件架构设计

### 3.1 APP 端 (User Application)
基于 **FreeRTOS** 操作系统，业务与升级逻辑分离。

* **核心任务**：`OTA_task` (优先级 Normal)
* **通信机制**：
    * **队列 (Queue)**：`Queue_AppDataBuffer`，用于将串口中断接收的数据异步传输给处理任务。
    * **互斥量 (Mutex)**：`Semaphore_ExtFlashState`，确保 OTA 写入 Flash 时不与其他任务冲突。
* **状态机 (`s_e_Ota_State`)**：
    1.  `WaitReqDownload`: 等待握手指令 (`0x11 0x22 0x33`)。
    2.  `otaDownload`: Ymodem 接收数据 -> 写入外部 Flash (Block A) -> 写 EEPROM 标记。
    3.  `waitReqUpload`: 等待校验或上传指令（可选）。
    4.  `otaend`: 结束流程，调用 `SoftReset()` 复位进入 Bootloader。

### 3.2 Bootloader 端
裸机程序，系统上电的唯一入口。

* **核心逻辑 (`OTA_StateManager`)**：
    * 读取 EEPROM 中的 `ota_state` 标志位。
    * **`NO_APP_UPDATE (0x00)`**：无更新，直接跳转 APP。
    * **`APP_DOWNLOADING (0x11)`**：下载中断（异常），视为失败，尝试回滚或跳转旧 APP。
    * **`APP_DOWNLOAD_COMPLETE (0x22)`**：下载完成，进入**解密与更新**流程。
* **安全跳转 (`JumpToApp`)**：
    1.  检查栈顶指针合法性 (掩码 `0x2FFE0000`)。
    2.  关闭全局中断。
    3.  重设中断向量表偏移 (SCB->VTOR)。
    4.  设置主堆栈指针 (MSP)。
    5.  跳转至 APP 复位中断服务函数。

---

## 4. OTA 升级核心流程 (三步走)

### 阶段一：下载 (APP Side)
1.  **握手**：上位机发送握手序列，APP 进入下载模式。
2.  **传输**：通过 Ymodem 协议接收**加密**的 `.bin` 固件。
3.  **落盘**：数据直接写入外部 Flash **Block A**。
4.  **标记**：
    * EEPROM `0x00` 写入状态 `0x22` (APP_DOWNLOAD_COMPLETE)。
    * EEPROM `0x01` 写入固件大小。
5.  **复位**：系统软复位。

### 阶段二：解密与更新 (Bootloader Side) [核心]
Bootloader 检测到状态为 `0x22` 后，执行原子操作：

1.  **解密 (Decrypt)**：
    * 操作：`ExA_TO_ExB_AES()`
    * 逻辑：读取 Block A (密文) -> **AES-256 解密** -> 写入 Block B (明文)。
    * 密钥：硬编码在 Bootloader 代码中。
2.  **备份 (Backup)**：
    * 操作：`APP_TO_ExA()`
    * 逻辑：读取内部 Flash (旧 APP) -> 写入 Block A。
    * *作用：覆盖掉刚下载的密文包，Block A 变为“旧固件备份区”。*
3.  **更新 (Update)**：
    * 操作：`ExB_TO_APP()`
    * 逻辑：读取 Block B (新 APP 明文) -> 擦除内部 Flash -> 写入内部 Flash。
4.  **跳转**：执行 `JumpToApp()`。

### 阶段三：失败回滚 (Rollback) [安全保障]
如果在“更新”写入过程中断电，或新固件校验失败/无法启动：

1.  Bootloader 启动时检测到异常（或看门狗复位）。
2.  触发回滚函数 `ExA_TO_APP()`。
3.  **恢复操作**：将 Block A 中的**旧固件**重新刷回内部 Flash。
4.  **结果**：设备恢复到升级前的版本，避免“变砖”。

---

## 5. 关键技术点

### 5.1 安全性 (Security)
* **全程加密**：固件在网络传输、外部 Flash 存储时均为 **AES-256 密文**。
* **物理隔离**：明文只存在于 MCU 内部 RAM（解密过程）和 内部 Flash（运行区），外部无法直接读取到明文固件。

### 5.2 可靠性 (Reliability)
* **协议保障**：Ymodem 协议自带 CRC16 校验、包序号管理，防止数据错乱。
* **状态记忆**：利用 EEPROM 记录状态机，支持**断电续传**（指 Bootloader 阶段的断电恢复，上电后根据标志位继续操作）。
* **双区机制**：
    * `Block A` = 下载缓存 / 灾难备份
    * `Block B` = 解密中转
    * 确保任何时候都有一份可用的固件代码。

### 5.3 调试支持
* **SEGGER RTT**：集成 EasyLogger 和 RTT，通过 J-Link 调试器输出高速日志，不占用串口，支持彩色打印，便于排查 OTA 流程中的死锁或错误。

---

## 6. 项目文件结构映射
* **Bootloader 工程**:
    * `Boot_Manager.c`: 核心状态机，管理升级、备份、回滚。
    * `AES.c`: AES 解密算法实现。
    * `AT24Cxx_Driver.c`: EEPROM 读写驱动。
    * `w25qxx_Handler.c`: 外部 Flash 读写驱动。
* **APP 工程**:
    * `SWC_OTA.c`: FreeRTOS 任务，处理 Ymodem 交互。
    * `ymodem.c`: 协议解析库。
    * `AES.c`: (可选) 用于测试加密或数据加密上传。



- **图像总结/**

![OTA](assets/OTA.png)