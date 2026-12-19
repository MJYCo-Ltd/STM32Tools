# STM32Tools

STM32Tools 是面向 STM32 项目的可复用嵌入式组件库。仓库提供协议解析、存储算法、传感器/通信模组驱动、显示驱动、按键状态机、Bootloader 核心逻辑和产品工程边界说明。

## 代码边界

放入 STM32Tools 的代码应满足以下原则：

- 不依赖具体产品名称、服务器 Topic、业务流程或 Flash 分区地址；
- 不硬编码具体板卡引脚、UART/SPI/I2C 实例；
- 板级资源通过参数、上下文、回调或 Port 层注入；
- 核心状态机和协议逻辑可在宿主机上独立测试。

具体产品的引脚、时钟、分区、硬件能力、看门狗策略和业务流程应保留在产品仓库，例如 `Agriculture_Hardware`。

## 目录

```text
STM32Tools/
├── Inc/                    自有公共接口及旧路径兼容转发头
├── Src/                    自有实现及旧路径兼容转发源
├── Test/                   宿主测试
├── ThirdParty/             coreMQTT、nanopb、TraceRecorder、SEGGER_RTT、monocypher
├── Drivers/                按需 Camera、Radio、STM32L0 EEPROM、EPD 驱动
├── Examples/BootloaderSTM32F411/  Bootloader 参考工程
├── Examples/LegacyF103/    旧 STM32F103 整板示例，不属于库源码
├── LICENSE
└── README.md
```

## 主要模块

- `AT/`：AT 文本编解码、分行/长度帧解析、通用 AT 通道恢复状态机；
- [ML307](Inc/ML307/README.md)、[EWM103](Inc/EWM103/README.md)：通信模组命令组包和响应解析，不直接决定产品业务；
  ML307 SSL transaction 的 Inspect/Consume 可传 `NULL, 0` 省去证书回读副本：
  仍校验完整长度帧、最终响应、复位边界、证书长度及逐字节内容，直接比较响应内的只读数据。
  响应与独立的预期证书须在调用期间保持有效且不变，不保留响应指针；原复制接口兼容。
- `Net/`：统一通信适配器能力契约与有界下载 transport 接口；产品仓库负责注册具体承载和切换策略；
- `Flash/`：NOR Backend、分区、掉电安全记录、DualBank、固件槽、签名验证；
- `Protocol/`：Modbus、HTTP Range、MQTT 行收集等协议组件；
- `Bus/`：I2C、RS485、Modbus 队列等总线抽象和 STM32 Port；
- [Display](Inc/Display/README.md)：显示控制器、统一 SPI 显示和绘图接口；
- [Camera](Inc/Camera/README.md)：OV5640/OV2640 驱动的板级资源与移植说明；
- `Button`：双边沿 EXTI、软件消抖及短按/长按/超长按状态机；
- `Bootloader`：安装、试运行、回滚和看门狗策略组件；
- `Time/`、`Common`、`ValueFormat`：通用工具。

### 长度帧与同步通信事件

`ModuleFrameParser` 的数字字段结构保持兼容；带引号的 topic 使用同模块内独立描述，由型号解析器声明 link、topic、长度和严格尾部。`MqttLineCollector_FeedFrames` 使用现有缓冲处理分片和合并帧：长度一旦成立，正文内的换行、NUL、OK/ERROR 或 URC 文本不再参与 AT/链路判定。超出缓冲的合法帧按声明长度排空，非法头按行恢复。产品仅在完整回调后决定能否接受文本，不能分发截断前缀。

`Net/CommAdapter.h` 提供同步 `CommAdapterEvents`，消息跨度借用驱动缓冲，只在回调返回前有效。型号层报告消息、发布完成、信号、诊断和配网事件；产品注册入口注入消费方，库不依赖服务器 Topic、UI 或业务状态。事件不转移 broker ACK 的权威性；受管命令完成仍沿既有令牌/ACK 关联，普通发布的 consumed 结果由调用方保留。

通用/型号解析回归覆盖二进制正文、长度与尾部不完整、溢出恢复、控制 ACK 和适配契约。实际串口、RTOS 和硬件恢复仍需消费方产品实测。产品绑定、构建和发布证据归消费方主文档；本库不记录设备已安装状态。

### W25Q 等待与存储准备

`W25Q_Device.wait_yield` 是可选调度回调，必须由产品判断当前上下文能否阻塞。驱动在 CS 高电平且仍持有芯片所有权时调用；返回 1 表示已让出，0 表示保持轮询。擦除 BUSY 每轮可让出，页编程先进行最多 128 次短轮询。驱动不依赖 RTOS；未绑定回调的裸机调用保留轮询和原超时，`wait_poll` 的看门狗服务保持独立。

修改命令发出后，`needs_ready` 一直保留到读到真实就绪。SPI 失败或 BUSY 超时不证明芯片空闲，后续读、ID 查询和修改先确认就绪，避免忙时读取被忽略却误判全空；原失败不因此改报成功。SPI 仍为同步 HAL 访问，没有新增 DMA 或擦除挂起协议。

`StorageBank_PrepareSector` 检查一个 4 KiB 扇区，全空跳过擦除；需要擦除时在破坏性边界调用可选资格回调，擦后验证失败不能形成空白证明。调用方必须证明该扇区可以丢弃，并持有覆盖整个调用的事务；此函数不判断业务记录生命周期。128 字节缓冲仅在调用栈中使用，不建立另一套扇区池。

`DualBankStore_PrepareStep/SavePrepared` 是严格模式的可选接口。由唯一写入 owner 持有 32 位准备前缀，初始化/重启后清零，所有保存均使用配套入口，不与普通 Save 混用旧证明。背景每步检查最多一个非活动扇区；必须切换时补齐未准备部分，验证新提交后同步退休旧首扇区，尾部留待准备。失败可能晚于新记录提交，调用方须停止使用旧 RAM 事实并重新严格扫描。部分旧首扇区擦除仍可能失败关闭；不得修改扫描器去恢复较旧快照。普通 `DualBankStore_Save` 及 `StorageBank_Switch` 保持原行为。

`DurableRecordQueue_PrepareOne` 复用原扇区摘要与缓存；`keep_spare=1` 尝试维持两扇区可用槽，`keep_spare=0` 只维持一扇区，供准备停止时排空必要工作。不预留或减少记录容量。完全空白扇区不反复擦除；较高水位只处理全 USED 扇区，低于一扇区时才考虑混合 FREE/USED。未确认、已提交但损坏、隔离及 ACK 尚待复核的扇区不可回收，候选在擦前重新读取验证。`ReclaimOne` 保留一扇区水位。调度、OTA 屏障、分区和产品准备游标由消费方负责。

回归入口为 `strict_snapshot_recovery_test`、`durable_record_queue_test` 和 `dual_bank_transaction_test`；产品还须验证驱动绑定、实际调用方、停止/恢复、真实掉电和芯片时序。主机 NOR 故障注入不代表所有硬件故障都能自动恢复。

## 快速接入

1. 用 STM32CubeMX 生成产品工程；
2. 仅选择产品实际使用的 STM32Tools 源文件或 CMake Target；
3. 在产品 Board/BSP 层绑定 SPI、I2C、UART、GPIO、RTC、Flash 分区和看门狗；
4. 在产品任务中调用通用模块，不要把业务规则写回驱动层；
5. 运行 `Test/` 中对应的宿主测试，再进行交叉编译和上板验证。

## Bootloader 说明

可复用的 Bootloader 逻辑库，供产品工程链接；它不包含完整 CubeMX 工程，产品侧应建裸机工程并链入本库源码。

### 示例 Flash 布局

下表仅为示例。产品工程必须通过 `STM32TOOLS_BOOT_CONFIG_HEADER` 或显式宏定义提供 `BOOTLOADER_FLASH_BASE`、`BOOTLOADER_FLASH_SIZE`、`BOOTLOADER_APP_FLASH_BASE`、`BOOTLOADER_APP_FLASH_SIZE`、`BOOTLOADER_SRAM_BASE` 和 `BOOTLOADER_SRAM_SIZE`，不得隐式沿用另一块板的默认地址。

| 区 | 地址 | 大小 | 扇区 |
|---|---|---|---|
| Bootloader | `0x08000000` | 128 KB | 0–4 |
| Application | `0x08020000` | 384 KB | 5–7 |

### 目录与作用

| 路径 | 作用 |
|---|---|
| `Inc/Bootloader/bootloader.h` | `Bootloader_Run` / `JumpToApp` / `InstallSlot` |
| `Inc/Bootloader/bootloader_flash.h` | 内部 Flash 擦写端口（按扇区擦除 + 喂狗钩子） |
| `Inc/Bootloader/bootloader_iwdg.h` | IWDG 启动 / 喂狗 / 复位原因 / SafeHold |
| `Inc/Bootloader/bootloader_policy.h` | 可宿主测试的安装 / 试运行 / 风暴回退策略 |
| `Src/Bootloader/bootloader.c` | 读升级日志 → 持久化 → 装 Candidate / 回滚 → 跳 App |
| `Src/Bootloader/bootloader_flash_stm32f4.c` | F4 HAL 擦写实现 |
| `Src/Bootloader/bootloader_iwdg.c` | STM32 IWDG（prescaler 128 / reload 4095 ≈ 16 s） |
| `Src/Bootloader/bootloader_policy.c` | 复位原因与阶段尝试次数决策 |
| `Examples/BootloaderSTM32F411/STM32F411xx_BOOT.ld` | Bootloader 链接脚本 |
| `Examples/BootloaderSTM32F411/example_main.c` | 产品侧 `main` 骨架（`#if 0`） |

依赖：`Flash/storage_*`、`W25Q`、`Common`、STM32 HAL Flash。

### 产品侧接入要求（以下地址仅对应上述 F411 示例）

按实际 MCU 和产品分区调整链接脚本、向量偏移和 Manifest 目标地址，不要求其他产品使用 F411 文件或此布局。配置头也接受 `BOOTLOADER_CONFIG_HEADER` 别名，与 `STM32TOOLS_BOOT_CONFIG_HEADER` 不可同时定义。

1. App 链接脚本 `STM32F411xx_FLASH.ld`：`FLASH ORIGIN=0x08020000, LENGTH=384K`；
2. `system_stm32f4xx.c`：开启 `USER_VECT_TAB_ADDRESS`，`VECT_TAB_OFFSET=0x20000`；
3. Bootloader 目标必须单独使用 `STM32F411xx_BOOT.ld`（`ORIGIN=0x08000000`）；
4. 下载镜像到 W25Q Candidate，写 Manifest（`target_address=0x08020000`），状态置 `INSTALLING` 后复位；
5. App 可用后调用 `UpgradeControl_OnHealthyBoot()`，不要在 `main()` 一开始就确认升级。

### IWDG 与策略常量

| 宏 | 默认 | 含义 |
|---|---|---|
| IWDG prescaler / reload | 128 / 4095 | 典型超时约 16.4 s，只覆盖单个 128 KB 扇区擦除 |
| `BOOTLOADER_MAX_TRIAL_BOOTS` | 3 | 未健康确认的试运行次数 |
| `BOOTLOADER_MAX_PHASE_ATTEMPTS` | 3 | 同一安装/回滚阶段允许擦写次数 |
| `BOOTLOADER_MAX_WATCHDOG_STORM` | 8 | 已确认镜像连续 IWDG 次数，超限回滚或 SafeHold |

`UpgradeStatePayload` 还含 `reset_reason`、`watchdog_resets`、`phase_attempts`。`persist` 为真时必须先写入外部 Flash，再擦内部 Flash 或跳 App。

### 状态机简述

```text
INSTALLING / CANDIDATE_VALID
  → 先写入阶段计数
  → 按扇区擦除 App Flash，再编程
  → TRIAL_BOOT(count=1) → Jump（App 接管 IWDG）
  → 擦写被 IWDG 打断：下次仍 INSTALLING；attempts 用尽 → ROLLBACK

TRIAL_BOOT（App 未 Confirm / OnHealthyBoot）
  → count++；超限 → ROLLBACK_PENDING
  → 否则 Jump 当前 App

ROLLBACK_PENDING / ROLLING_BACK
  → 先持久化状态，再回滚
  → 成功 ROLLED_BACK → Jump
  → attempts 用尽或无回滚包：FAILED

CONFIRMED / IDLE + 连续 IWDG 达到 max_watchdog_storm
  → ROLLBACK；无回滚包则 SafeHold
```

### 烧录顺序（以下地址仅对应上述 F411 示例）

1. 先烧 Bootloader 到 `0x08000000`；
2. 再烧 Application 到 `0x08020000`（或合并 bin）；
3. OTA：仅写外部 Flash Candidate，复位后由 Bootloader 换槽。

宿主测试：`Test/storage_test` 中包含 `TestBootloaderPolicy`，覆盖安装 attempts、IWDG+PIN 不误清、风暴回滚、POR 清 `watchdog_resets` 等场景。

## 典型边界示例

- `Button.c` 负责按键消抖和事件分类；具体按键引脚与菜单动作属于产品工程。
- `W25Q` 负责 SPI NOR 指令；具体 SPI/CS、电压门限、互斥锁和分区属于产品工程。
- `SignedFirmware` 负责验签算法；公钥、产品身份、候选槽和安装授权属于产品工程。
- `AtChannelRecovery` 负责恢复状态推进；具体重启命令、Ready URC、硬件 Reset 和退避策略由模组/产品适配。

## 旧整板示例

原根目录 `main.c`、`Src/freertos.c` 和 `stm32f103_c8t6.resc` 已移到 [Examples/LegacyF103](Examples/LegacyF103/README.md)。它们只用于历史硬件参考，不应被应用工程自动收集，也不代表公共库支持该整板工程。

## 文档入口

- [接口与迁移索引](Inc/README.md)：按现有模块查阅接口、驱动接入和可编译示例。
- [工程契约](Inc/ENGINEERING_CONTRACTS.md)：Auxiliary、UART owner/丢帧、公用类型与 ABI、按键、MQTT 长度帧及 Bootloader 产品配置。
- [宿主验证](Test/README.md)：现有 CMake/CTest、非默认 UART 预算与审计回归、CI 证据及实机边界。
- [分页显示与有界日志流](docs/FLASH_BACKED_RAM.md)：ST7305 分页绘制、帧缓冲及日志传输边界；不把 SPI NOR 映射为 CPU RAM。

## 测试

```bash
cmake -S Test -B build/test
cmake --build build/test
ctest --test-dir build/test --output-on-failure
```

关键测试包括按键状态机、AT 通道恢复、MQTT 行收集、DualBank 事务和存储/Bootloader 策略。

## 可选代码布局、来源与许可证

2026-11-13 复核确认：第三方源码和其他板型驱动混排在 `Inc/` / `Src/`，
根许可证说明没有区分第三方条款。这是维护与来源追踪问题。本次把 98 个文件的
唯一实现迁到 `ThirdParty/` / `Drivers/`，旧路径只保留转发文件，不复制算法。
`cmake/source-layout.json` 保存逐文件映射和 SHA-256；97 个实现文件保持字节不变；OV2640 头中唯一相对 include 改为 `<Common/camera.h>`，
让消费方补入的公共相机头仍可经原 include 根解析。
不会伪称这些历史副本是未经修改的完整上游发行版，也没有顺带升级依赖。

| 组件 | 唯一实现位置 | 可确认来源 / 版本 | 许可证与待核实边界 |
|---|---|---|---|
| coreMQTT | `ThirdParty/coreMQTT/{Inc,Src}/MQTT` | [FreeRTOS/coreMQTT](https://github.com/FreeRTOS/coreMQTT)，源码标记 v2.1.1，配置头标记 v2.1.0 | 文件内 MIT 全文保留；配置包含示例 NetworkContext，产品须自选配置/transport，非直接接网实现 |
| nanopb | `ThirdParty/nanopb/{Inc,Src}/pb` | [nanopb 0.4.9.1](https://github.com/nanopb/nanopb/tree/0.4.9.1)，`pb.h` 版本；本地使用 `pb/` include 前缀 | [zlib 许可证](ThirdParty/nanopb/LICENSE.txt) 已补齐，取自该上游 tag；不使用根 MIT 替代 |
| Trace Recorder | `ThirdParty/TraceRecorder/{Inc,Src}/Tracealzer` | [Percepio TraceRecorderSource](https://github.com/percepio/TraceRecorderSource)，文件标记 v4.8.0.hotfix1，带 FreeRTOS/config/stream port | 文件 SPDX 为 Apache-2.0；[许可证全文](ThirdParty/TraceRecorder/LICENSE.md) 补自上游 LICENSE.md（blob 261eeb9e9f8b2b4b0d119366dda99c6fd7d35c64）。历史拼写 Tracealzer 仅为兼容；上游精确提交仍未证明 |
| SEGGER RTT | `ThirdParty/SEGGER_RTT/{Inc,Src}/Tracealzer` | 原文件标记 SEGGER RTT 6.00e | 原文件的专有条款原样保留：限 J-Link 通信，修改版本分发有额外限制；不是 MIT，也不被 Trace Recorder 的 Apache 许可覆盖 |
| Monocypher | `ThirdParty/monocypher` | [现有来源记录](ThirdParty/monocypher/PROVENANCE.md)，4.0.2 | 原 `LICENCE.md`：BSD-2-Clause OR CC0-1.0，未移动/升级 |
| OV2640/OV5640 | `Drivers/Camera/{Inc,Src}/Camera` | 原文件标记 STMicroelectronics / MCD Application Team，含本地改写 | 头部要求组件自身 LICENSE；历史副本没有可证明对应版本的许可证记录，不能由根 MIT 代替。发布/复用前须补证来源及对应许可；本次不杜撰授权 |
| RF24L01、L051C8T6 EEPROM、UC8253 EPD | `Drivers/Radio`、`Drivers/STM32L0`、`Drivers/EPD` | 仓库历史驱动；EEPROM/EPD 带本地作者信息，RF24L01 作者栏为空 | 仓库自有代码适用根 [LICENSE](LICENSE)，不能据此断言所有历史素材的上游来源已审计；继续保留原标记 |

### 构建选择与兼容迁移

- 新工程可显式链接 `STM32Tools::CoreMQTT` / `STM32Tools::Nanopb`，它们选用
  canonical 源码，不自动引入 HAL、相机、RTT 或其他外围驱动。
- 既有工程显式列出的 `Src/MQTT/*.c`、`Src/pb/*.c` 等旧源路径及旧头文件路径仍存在，
  通过转发编译唯一实现。**同一目标只能选择旧源路径或 canonical 源路径之一**；
  不要递归 glob 整个仓库，否则会重复定义符号。修改实现只编辑 canonical 文件，
  同步更新清单摘要，并运行 `source_layout_test` 防止旧路径再次长出实现副本。
- Trace Recorder、RTT 和外围驱动保留供按需集成，不列入默认公共组件聚合。
  这次目录整理不是这些历史驱动的移植或实板认证。例如 OV2640 原来就依赖未随仓库
  提供的 `Common/camera.h`；L051 EEPROM 要 STM32L0 HAL/EEPROM 地址宏，RF24L01 要
  SPI/板级绑定，EPD 要对应显示后端和 GPIO/RTOS 配置。不能因未被某产品链接就删除，
  也不能据宿主测试声称它们均可上板。
- 当前 Agriculture_Hardware 的显式 CMake 清单使用 ML307/EWM103 模组 MQTT、手写
  `TaskProtoDecoder`、ST7305，不选择 coreMQTT、nanopb、Trace Recorder、RTT、Camera、
  RF24L01、L051 EEPROM 或 EPD。本库保留这些通用/其他板型组件，不扩大该产品的固件输入。
- 新增两个独立可执行测试，分别从 canonical target 和旧源路径编译/链接全部
  coreMQTT/nanopb 源码，并验证 MQTT PINGREQ 编码/小缓冲拒绝、nanopb varint 往返。
  清单测试校验全部 98 个转发及实现摘要。这些测试不代表真实网络、相机、射频或探针测试。


## Consolidated correctness and component contracts

See [ENGINEERING_CONTRACTS](Inc/ENGINEERING_CONTRACTS.md) for checked Auxiliary,
UART loss/fairness, bounded button history, text and binary length-frame MQTT boundaries, HealthMonitor
and named CMake targets. These changes are source/ABI migrations, not an
automatic hardware or low-power port for every STM32 family.
