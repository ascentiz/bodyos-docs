# C++ API Reference

[← 返回 BodyOS SDK 开发者手册](./README.zh.md)

本模块提供与 `bodyos-daemon` 通信的 C++ 客户端接口（`BodyClient`，声明在 `client.hpp`）。适用于需要极高性能的实时控制场景。接口用到的数据类型、枚举、错误码、报警解析等其他公开头文件见[第 10 节](#10)。

```cpp
#include <bodyos/app/client.hpp>
#include <bodyos/ipc/ipc_protocol.hpp>
```

`client.hpp` 已包含 `csv_recorder.hpp`、`ibody.hpp`、`az_driver_config.hpp` 和 `common/errors.hpp`，其中又包含 `types.hpp`。只有用到第 10 节其他头文件的内容时，才需要额外包含它们。

---

## 1. 初始化与生命周期

```cpp
explicit BodyClient(const std::string& sock_path);
BodyClient(const std::string& sock_path, const std::string& stream_sock_path);
~BodyClient();
```

*   **参数**：`sock_path` 通常为 `bodyos::ipc::DEFAULT_SOCK_PATH`（即 `/run/bodyos/bodyos.sock`）。
*   **推流路径**：双参数构造函数允许指定推流 Socket；单参数构造函数继续使用 `/run/bodyos/bodyos_stream.sock`。
*   **异常**：如果 Socket 连接失败或创建失败，会抛出 `BodyOsError` 异常。
*   **析构**：`~BodyClient()` 会自动停止内部的后台推流线程，并安全关闭底层 Socket 句柄。

---

## 2. 系统与状态

| 接口签名 | 详细说明 |
| :--- | :--- |
| `bool link_is_connected() const` | 检查底层物理硬件（如 STM32/驱动器）是否在线。`1.5 秒` 是保底最短超时（`LINK_TIMEOUT_MS`），并非所有模块统一只等 1.5 秒；每个模块超时为 `max(3 * 该模块配置上报周期, 1.5秒)`。默认周期下 DRIVER/IMU（10ms）和气压计（20ms）按 1.5 秒判定，BLE/BMS（1000ms）按 3 秒判定。直控模式（`gait_mode=1`）下保底超时放宽到 5 秒。启动后收到第一帧有效周期上报前视为断开；所有期望模块都超过各自超时仍无新上报时判定物理链路断开。 |
| `std::string get_device_model() const` | 从 BLE 心跳的 `device_type` 获取设备型号名称，例如 `KIT_AZHL_AZHR`；内部读取本地传感器缓存（首次调用会自动启动推流），未收到有效数据或设备类型未知时返回 `UNKNOWN_BLE_DEV_TYPE`。 |
| `bool request_work_mode(WorkMode mode, uint32_t lease_ms = 0)` | 申请切换控制工作模式。数据采集、存储与只读查询在任何模式下都允许多进程/多客户端执行，无需先申请模式；控制接口（助力挡位/模式、专家参数、力控透传）同时仅允许一个进程使用。模式优先级：`USER_CONTROL` > `AZ_CONTROL` > `NONE`；daemon 启动默认进入 `AZ_CONTROL`，控制权初始归属默认按键响应控制进程（物理按键仅在该进程拥有控制权且模式为 `AZ_CONTROL` 时可用）。<br>• 控制权属于默认按键进程时，新进程申请 `AZ_CONTROL`/`USER_CONTROL` 可获得控制权<br>• 控制权属于非默认进程时，其他进程申请一律拒绝（返回 `false`）<br>• owner 任意 IPC 请求续租 lease（`lease_ms`，0 默认 5000ms，限制 100~600000ms）；owner 进程退出、断联或 lease 过期时，控制权自动归还默认按键进程并回退 `AZ_CONTROL`，同时重新初始化 BLE 助力/专家默认参数<br>• `NONE` 最低优先级，控制写入拒绝；当前 owner 显式申请 `NONE` 会释放控制权并归还默认按键进程<br>• 控制权回到 `AZ_CONTROL` 时始终将驱动器步态控制模式（`gait_mode`）置 0 |
| `ErrorCode request_work_mode_status(WorkMode mode, uint32_t lease_ms = 0)` | 底层工作模式申请接口，不打印日志、不转换为 `bool`，直接返回 `ErrorCode`：`OK`=申请通过，`MODE_SWITCH_DENIED`=控制权被其他进程占用或优先级不允许，`TIMEOUT`=物理链路断开或 daemon 超时，`INVALID_PARAM`=模式/lease 参数非法，`UNKNOWN`=响应为空/未知；IPC 传输失败返回对应的 `BodyOsError` 错误码。适合调用方按错误码自行解析提示。 |
| `WorkMode get_work_mode() const` | 查询当前守护进程所处的工作模式。 |
| `std::optional<DirectControlStatus> get_direct_control_status() const` | 只读查询直控状态（不改变控制权；owner 调用会按现有规则续租）：当前 `WorkMode`、链路状态、`USER_CONTROL` 是否仍激活、最近一次退出原因 `exit_reason`/递增序号 `exit_seq`，以及最近力矩限幅、角度越限、速度越限掩码。可在高频力矩循环中每 200ms 轮询，及时发现 daemon 安全退出；daemon 不可达时返回 `std::nullopt`。 |

> **⚠️ 安全提示**：申请 `USER_CONTROL` 或 `AZ_CONTROL` 模式时，底层会强制进行安全停机（失能电机）并切换步态控制权。如果链路不通，申请会被 daemon 拒绝并返回 `false`。`USER_CONTROL` 期间如果检测到驱动器报警、高温、通信断开/超时或力矩指令看门狗超时，daemon 会自动零力矩并退出直控，随后必须重新执行模式申请与使能流程。
>
> **拒绝原因解析**：`bodyos::work_mode_denied_reason(ErrorCode)` 返回错误码对应的原因文本，`bodyos::print_work_mode_denied_reason(client, requested, code)` 打印完整提示（均定义在 `bodyos/common/errors.hpp`）。

---

## 3. 驱动器高频控制

力矩、速度和位置接口采用非阻塞单向发送，适用于高频控制循环。电机使能接口同步等待缓存状态确认，不适合在高频循环中调用。

| 接口签名 | 详细说明 |
| :--- | :--- |
| `void set_motor_enable(bool enable, uint8_t node_mask = 0x0F)` | 仅限 `USER_CONTROL`。单向发送指令，最多尝试 3 次，通过驱动器自动上报更新的缓存状态字确认实际存在节点。节点由有效的 BLE 心跳设备类型确定（心跳超时 `max(3000ms, ble_ms*2+500ms)`），仅向存在的节点下发；心跳无效、设备类型不支持或确认失败时抛出异常。失能时若无法确定设备类型，仍会尝试发送一次后报错。`node_mask`：`0x01`左髋、`0x02`右髋、`0x04`左膝、`0x08`右膝，`0x0F` 或 `0x00` 表示全部。 |
| `void set_torque(uint8_t node_mask, const float nm[4])` | 下发力矩 (Nm)。<br>**SDK 限幅**：`[-2.0, 2.0]`；daemon 侧还会按硬件档案 `direct_control.max_torque_nm` 再次限幅并过滤 NaN/Inf。<br>**直控保护**：关节角度超出 `[-40, 112.5]°` 或转速超出直控速度限值时，该关节输出强制为 0；驱动器报警、高温、通信断开/超时或力矩指令停止超过看门狗时间时，daemon 自动零输出并退出 `USER_CONTROL`，需要重新执行模式申请/使能流程。 |
| `void set_velocity(uint8_t node_mask, const float turn_s[4])` | **当前关闭**：直接抛出 `BodyOsError`（`NOT_SUPPORTED`），不下发任何请求。原语义为下发速度 (圈/秒)。 |
| `void set_position(uint8_t node_mask, const float turn[4])` | **当前关闭**：直接抛出 `BodyOsError`（`NOT_SUPPORTED`），不下发任何请求。原语义为下发位置 (圈)。 |

> **左右镜像**：电机左右对称安装，接口统一以**右侧**为基准。节点 `m0`（左髋，`0x01`）、`m2`（左膝，`0x04`）的力矩、速度、位置值由 daemon 在写入驱动器载荷前取反，调用方按右侧基准提供数值即可；`node_mask = 0x00`（所有节点同值）会展开为 4 个节点按各自符号下发。

### 步态与固件
| 接口签名 | 详细说明 |
| :--- | :--- |
| `void set_gait_mode(uint8_t mode)` | 0 = 底层算法接管，1 = 用户直接接管。每次设置后回读确认，最多尝试 3 次；失败时抛出 `BodyOsError`。 |
| `uint8_t get_gait_mode()` | 读取底层步态模式控制方式，0 = 底层算法接管，1 = 用户直接接管。 |
| `std::string get_firmware_version()` | 获取底层控制器的固件版本号。 |

---

## 4. 传感器数据获取（极速）

```cpp
std::optional<AllSensors> latest_sensors() const;
```

*   **特性**：**微秒级返回，无 IPC 网络开销**。内部采用懒加载机制，首次调用会自动拉起后台推流线程（与底层 100Hz 数据同步）。
*   **返回**：成功返回 `AllSensors` 结构体快照，断线或初始化中返回 `std::nullopt`。
*   **使用场景**：完美契合 1000Hz 主控循环，直接在内存中读取最新的传感器缓存，不阻塞。
*   **注意**：如果你发现读取到的 `link_state == 0`，说明物理硬件掉线，此时返回的数据是最后一次的有效快照。
*   **去重提示**：`AllSensors::module_seq[ModuleId]` 在 daemon 每收到一帧对应模块的有效上报时递增（索引：1=驱动器、2=气压计、3=IMU、4=BLE、5=BMS、6=腿板）；推流快照本身是固定节拍，若要“一个上报帧记一行”，请用对应模块的 `module_seq` 判断新帧（`stream_seq` 是推流快照序号，每推一帧都会递增）。
*   **左右镜像**：电机数据统一以**右侧**为基准，左侧电机 `motors[0]`（m0 左髋）与 `motors[2]`（m2 左膝）的 `speed`、`angle_deg`、`current` 已由 daemon 取反；`hall`、`bus_voltage`、`temperature`、`status` 保持原值。

---

## 5. 驱动器配置读写

| 接口签名 | 详细说明 |
| :--- | :--- |
| `void clear_error(uint8_t node_mask = 0x0F)` | 清除驱动器故障状态。 |
| `void save_config()` | 将当前配置保存到驱动器 Flash。 |
| `uint32_t read_config(DriverConfigIndex idx)` | 读取驱动器配置的 32 位原始值（如读取 `CONTROL_MODE`）。 |
| `void write_config_int(DriverConfigIndex idx, int32_t value)` | 写入整型配置。**注**：目前 SDK 出于安全考虑，仅开放写入 `CONTROL_MODE`。 |
| `void write_config_float(DriverConfigIndex idx, float value)` | 写入浮点型配置。**注**：目前 SDK 出于安全考虑，未开放。 |
| `void set_motor_control_mode(DriverControlMode mode)` | **智能配置**：先读取当前模式，不一致才下发，下发后自动回读验证。支持 `CURRENT`、`VELOCITY`、`POSITION_FILTER` 等。 |

---

## 6. BLE 助力与专家控制

SDK 提供了两套接口：**增量接口**（推荐）与**全量结构体接口**。

### 6.1 增量接口（强烈推荐，安全且无需了解结构体）
| 接口签名 | 详细说明 |
| :--- | :--- |
| `void update_ble_assist(mode, scene, level, pause, auto_recognize, ease_scene_bit_switch, acc_scene_bit_switch, train_scene_bit_switch)` | 增量更新助力参数。内部拉取当前底层心跳作为基准，只修改传入的参数，未传参数保留原值。支持模式、场景、挡位、暂停状态、自动识别及三组场景位图；EASE/ACC 位图范围 `0x000F~0x07FF`（低 4 位固定为 1），TRAIN 位图范围 `0x03~0x0F`（低 2 位固定为 1）。 |
| `void update_ble_boost(uint8_t active)` | 增量更新 Boost 模式（0=启动，1=关闭）。 |
| `void update_ble_expert(mode, smooth, base, speed...)` | 增量更新专家模式参数。 |

### 6.2 全量下发结构体接口（底层透传，不推荐，需了解详细结构体细节）
| 接口签名 | 详细说明 |
| :--- | :--- |
| `std::optional<BleAsistSetReqAck> ble_set_assist(const BleAsistSetReqAck& req)` | 全量下发助力参数，会阻塞等待硬件回 ACK 结构体。 |
| `std::optional<BleBoostModeReqAck> ble_set_boost(const BleBoostModeReqAck& req)` | 全量下发Boost参数，会阻塞等待硬件回 ACK 结构体。 |
| `std::optional<BleExpertModeReqAck> ble_set_expert(const BleExpertModeReqAck& req)` | 全量下发专家模式参数，会阻塞等待硬件回 ACK 结构体。 |

### 全量拉取
| 接口签名 | 详细说明 |
| :--- | :--- |
| `std::optional<BleExpertModeParamGetAck> ble_get_expert()` | 从硬件拉取全量的专家参数。 |

### 6.3 状态缓存读取（非阻塞）
| 接口签名 | 详细说明 |
| :--- | :--- |
| `std::optional<BleAsistSetReqAck> fetch_ble_assist_status()` | 极速读取当前缓存的助力设置状态，不触发底层 CAN 事务。 |
| `std::optional<BleAsistSetReqAck> fetch_ble_boost_status()` | 极速读取当前缓存的Boost设置状态，不触发底层 CAN 事务。 |
| `std::optional<BoostStartCheck> check_boost_start_conditions() const` | 根据最新传感器缓存检查 Boost 启动条件（不在 Boost 模式、EASE/ACC、档位 > 80%、电池 > 50%、心跳 `alarm0 == 0`、冷却 > 60s），返回逐项结果与当前值；无缓存数据返回 `std::nullopt`。纯函数 `evaluate_boost_start_conditions(const AllSensors&)` 也可直接用于已有快照。 |
| `std::optional<BleAsistSetReqAck> fetch_ble_expert_status()` | 极速读取当前缓存的专家模式设置状态，不触发底层 CAN 事务。 |

---

## 7. 报警与故障监控

| 接口签名 | 详细说明 |
| :--- | :--- |
| `uint32_t get_ble_alarms() const` | 获取 32 位报警掩码（如 CAN 通信断开、电机过温等）。 |
| `std::string get_ble_alarms_string() const` | 将掩码转为人类可读的报警文本（如 `L_HIP_OVER_TEMP | DRIVER_PROTECT`）。 |
| `bool has_critical_alarms() const` | 检查是否存在高危报警。**建议在 1000Hz 控制循环中调用，若为 true 应立即执行急停逻辑**。 |
| `uint16_t get_motor_status(uint8_t motor_id) const` | 获取指定电机（1~4）的 16 位状态字。 |
| `std::string get_motor_status_string(uint8_t motor_id) const` | 解析电机状态字（如 `SWITCHED_ON | TARGET_REACHED`）。 |
| `bool has_motor_fatal_error(uint8_t motor_id) const` | 检查指定电机是否包含编码器离线、过流、过压等致命故障。 |

---

## 8. 底层通信质量统计

```cpp
CommunicationStats stats = client.get_communication_stats();
client.reset_communication_stats();
```

`CommunicationStats` 提供同步 IPC 往返时间、超时次数、推流帧序号丢包、
推流间隔抖动、各类传感器模块上报统计及最近链路状态，不增加硬件协议字段。

统计分为两级维护：

- 同步 IPC 请求数和超时数由 daemon 聚合并通过 POSIX 共享内存发布，
  所有连接到同一 daemon 的 SDK 进程读取相同快照。
- IPC RTT、推流接收帧数、推流丢包、流抖动和各模块上报统计由各 SDK 客户端进程本地维护。

共享快照使用 `/bodyos_communication_stats`；可通过
`BODYOS_COMM_SHM_PATH` 环境变量指定其他段名。读取采用 seqlock，
不会阻塞控制或推流热路径。不等待应答的控制帧不计入 IPC 请求、超时或 RTT。

推流丢包通过 daemon 广播时的独立 `AllSensors.stream_seq` 跳变计算，
不等同于精确的物理 CAN/SPI/串口链路丢包。

| 字段 | 含义 |
| :--- | :--- |
| `ipc_requests` | daemon 共享快照中的同步 IPC 请求数，不包含不等待应答的控制帧。 |
| `ipc_timeouts` | daemon 共享快照中的同步 IPC 超时、关闭或读写失败次数。 |
| `ipc_rtt_avg_us` / `ipc_rtt_p95_us` | 同步 IPC 往返平均值/P95，单位微秒。 |
| `ipc_rtt_jitter_us` | IPC 往返时间相对平均值的抖动估计，单位微秒。 |
| `stream_frames_received` | SDK 接收到的完整流帧数。 |
| `stream_frames_expected` | 由独立流序号推断的预期流帧数。 |
| `stream_frames_lost` | `stream_seq` 跳变推断的丢失流帧数。 |
| `stream_loss_rate` | 流丢包率，`lost / expected`，范围 `[0,1]`。 |
| `stream_interval_avg_us` | 流帧间隔平均值，单位微秒。 |
| `stream_interval_jitter_avg_us` | 相邻流帧间隔抖动平均值，单位微秒。 |
| `stream_interval_jitter_p95_us` | 相邻流帧间隔抖动 P95，单位微秒。 |
| `link_connected` | 最近一次流快照是否在线。 |
| `module_stats[8]` | 按 `az::ModuleId` 索引的模块上报统计：`reports`、`rate_hz`、`interval_avg_us`、`interval_jitter_avg_us`、`interval_max_us`、`last_age_ms`、`seen`，由 `AllSensors::module_seq` 变化计算。 |

`reset_communication_stats()` 会清零客户端本地的 RTT 与流接收统计，
并重新建立本地流序号基准。当前 daemon 聚合计数不会由此客户端调用
原地清零；若需要重置进程共享窗口，应由 daemon 提供独立重置流程。

---

## 9. 异步数据录制

| 接口签名 | 详细说明 |
| :--- | :--- |
| `void start_record(const CsvRecordConfig& cfg)` | 启动后台异步录制。支持文件大小滚动、最大文件数限制、录制时长限制。内部边写边用 Gzip 压缩。 |
| `void record_sensors(const AllSensors& s)` | 将当前传感器快照推入队列（非阻塞）。 |
| `void stop_record()` | 停止录制，通知后台线程将队列数据安全落盘。 |

> **💡 提示**：`CsvRecorder` 在写入单文件达到 `max_file_size` 或调用 `stop()` 时，会自动在后台将 `.csv` 转码为 `.csv.gz` 压缩文件，大幅节省设备存储空间。

---

## 10. 公开头文件总览

所有头文件安装在 `<prefix>/include/bodyos/` 下，链接 `bodyos::bodyos_app`（见[开发者手册](./README.zh.md)）后即可直接包含。SDK 只提供下面这些公开头文件。

### 10.1 应用层

| 头文件 | 主要内容 | 使用场景 |
| :--- | :--- | :--- |
| `bodyos/app/client.hpp` | `BodyClient`：`bodyos-daemon` 的 IPC 客户端 | 必用，主要入口 |
| `bodyos/app/ibody.hpp` | `IBody`：直连与 IPC 两种模式共用的抽象接口 | 希望代码不依赖具体实现时 |
| `bodyos/app/csv_recorder.hpp` | `CsvRecordConfig`（文件前缀、目录、大小滚动、文件数、时长限制）和 `CsvRecorder` | 配置 `start_record()`（第 9 节） |

### 10.2 数据类型与常量

| 头文件 | 主要内容 | 使用场景 |
| :--- | :--- | :--- |
| `bodyos/common/types.hpp` | 传感器结构体 `AllSensors`、`SensorData`、`MotorStatus`、`ImuData`、`ImuQuaData`、`BaroStatus`、`BmsStatus`、`LegStatus`；BLE 结构体 `BleHeartStatus`、`BleAsistSetReqAck`、`BleBoostModeReqAck`、`BleExpertModeReqAck`、`BleExpertModeParamGetAck`；`WorkMode` 与 `work_mode_to_string()`；`CommunicationStats`；`DirectControlStatus` 与 `DirectControlExitReason`；`LINK_TIMEOUT_MS` | 读取传感器数据、设置工作模式、BLE 控制、直控状态查询 |
| `bodyos/az/az_driver_config.hpp` | `DriverControlMode`、`DriverConfigIndex`、`get_config_map()`，以及节点掩码 `NODE_HIP_LEFT`、`NODE_HIP_RIGHT`、`NODE_KNEE_LEFT`、`NODE_KNEE_RIGHT`、`NODE_ALL` | 驱动器配置读写（第 5 节）和 `node_mask` 参数 |
| `bodyos/common/errors.hpp` | `ErrorCode` 和异常 `BodyOsError`（`code()` 返回错误码） | 捕获接口抛出的异常 |
| `bodyos/common/alarms.hpp` | `bodyos::alarms` 中的报警位（如 `LEFT_HIP_CAN_COMMUNICATION_ERROR`）、`CRITICAL_MASK`、`to_string()`、`has_critical_alarm()` | 自行解析 `get_ble_alarms()` 或 `BleHeartStatus::alarm0` |
| `bodyos/common/motor_status.hpp` | `MOTOR_STATUS_*` 位掩码、`motor_status_to_string()`、`has_motor_fatal_error()` | 自行解析 `MotorStatus::status` 或 `get_motor_status()` |

### 10.3 工具与底层接口

| 头文件 | 主要内容 | 使用场景 |
| :--- | :--- | :--- |
| `bodyos/common/logger.hpp` | `Logger`、`LogConfig`、`LogLevel`、`BODYOS_LOG_*` 宏（异步日志、文件滚动） | 应用日志，且不能阻塞控制循环 |
| `bodyos/ipc/ipc_protocol.hpp` | `DEFAULT_SOCK_PATH`、`STREAM_SOCK_PATH`、`MsgType` 和帧头 | 构造函数需要 socket 路径；只有自行实现 IPC 客户端时才需要消息定义 |
| `bodyos/common/communication_shm.hpp` | `SharedCommunicationStats` 的共享内存读取（`Reader`、`SegmentReader`） | 在其他进程中直接读取 daemon 通信统计（第 8 节） |

示例：错误处理与报警解析。

```cpp
#include <bodyos/app/client.hpp>
#include <bodyos/common/alarms.hpp>
#include <bodyos/common/errors.hpp>

try {
    bodyos::BodyClient client(bodyos::ipc::DEFAULT_SOCK_PATH);
    client.request_work_mode(bodyos::WorkMode::USER_CONTROL);
    if (auto s = client.latest_sensors()) {
        uint32_t alarm = s->data.ble_heart.alarm0;
        if (bodyos::alarms::has_critical_alarm(alarm)) {
            // 执行急停逻辑
        }
    }
} catch (const bodyos::BodyOsError& e) {
    // e.code() 为 bodyos::ErrorCode
}
```
