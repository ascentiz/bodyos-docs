# Python API Reference

[← 返回 BodyOS SDK 开发者手册](./README.zh.md)

`bodyos` 包提供零第三方依赖的 Socket 客户端，使用 `ctypes` 解析与 C++ 对应的底层内存结构，并提供增量控制、数据类型和工具类。公开接口总览见[第 10 节](#10)。

```python
from bodyos import BodyClient, WorkMode, ErrorCode, CsvRecordConfig
```

---

## 1. 初始化与生命周期

```python
client = BodyClient(sock_path="/run/bodyos/bodyos.sock",
                    stream_sock_path="/run/bodyos/bodyos_stream.sock")
```
*   **参数**：`sock_path` 默认为守护进程的本地控制 Socket 路径。
*   **推流路径**：`stream_sock_path` 可指定推流 Socket，默认值保持不变。
*   **异常**：如果连接失败，会抛出 `BodyOsError`。
*   **资源释放**：支持上下文管理器，推荐使用 `with BodyClient() as client:`，或者在使用完毕后调用 `client.close()`，以确保内部的后台推流线程被安全停止。

---

## 2. 系统与工作模式

| 接口签名 | 详细说明 |
| :--- | :--- |
| `bool link_is_connected()` | 检查底层物理硬件（如 STM32）是否在线。各模块超时为 `max(3*配置周期, 1.5秒)`，直控模式下限放宽到 5 秒；当所有期望模块都没有新上报时判定为断开。 |
| `str get_device_model()` | 从 BLE 心跳的 `device_type` 获取设备型号名称，例如 `KIT_AZHL_AZHR`；内部读取本地传感器缓存（首次调用会自动启动推流），未收到有效数据或设备类型未知时返回 `UNKNOWN_BLE_DEV_TYPE`。 |
| `bool request_work_mode(mode: WorkMode, lease_ms: int = 0)` | 申请切换控制工作模式。数据采集、存储与只读查询在任何模式下都允许多进程/多客户端执行，无需先申请模式；控制接口（助力挡位/模式、专家参数、力控透传）同时仅允许一个进程使用。模式优先级：`USER_CONTROL` > `AZ_CONTROL` > `NONE`；daemon 启动默认进入 `AZ_CONTROL`，控制权初始归属默认按键响应控制进程（物理按键仅在该进程拥有控制权且模式为 `AZ_CONTROL` 时可用）。<br>• 控制权属于默认按键进程时，新进程申请 `AZ_CONTROL`/`USER_CONTROL` 可获得控制权<br>• 控制权属于非默认进程时，其他进程申请一律拒绝（返回 `False`）<br>• owner 任意 IPC 请求续租 lease（`lease_ms`，0 默认 5000ms，限制 100~600000ms）；owner 进程退出、断联或 lease 过期时，控制权自动归还默认按键进程并回退 `AZ_CONTROL`，同时重新初始化 BLE 助力/专家默认参数<br>• `NONE` 最低优先级，控制写入拒绝；当前 owner 显式申请 `NONE` 会释放控制权并归还默认按键进程<br>• 控制权回到 `AZ_CONTROL` 时始终将驱动器步态控制模式（`gait_mode`）置 0 |
| `ErrorCode request_work_mode_status(mode: WorkMode, lease_ms: int = 0)` | 底层工作模式申请接口，不打印日志、不转换为 `bool`，直接返回 `ErrorCode`：`OK`=申请通过，`MODE_SWITCH_DENIED`=控制权被其他进程占用或优先级不允许，`TIMEOUT`=物理链路断开或 daemon 超时，`INVALID_PARAM`=模式/lease 参数非法，`UNKNOWN`=响应为空/未知；IPC 传输失败返回对应的 `BodyOsError` 错误码。适合调用方按错误码自行解析提示。 |
| `WorkMode get_work_mode()` | 查询当前守护进程所处的工作模式。 |
| `get_direct_control_status()` | 只读查询直控状态（不改变控制权；owner 调用会按现有规则续租），返回 `DirectControlStatus` 或 `None`：当前 `work_mode`、`link_connected`、`direct_control_active`、最近退出原因 `exit_reason`/递增序号 `exit_seq`，以及 `torque_clamped_mask`、`angle_limited_mask`、`speed_limited_mask`。适合在高频力矩循环中每 200ms 轮询。 |

> **⚠️ 安全提示**：如果底层物理链路断连（`link_state = 0`），申请切换模式可能会被 daemon 拒绝并返回 `False`。`USER_CONTROL` 期间如果检测到驱动器报警、高温、通信断开/超时或力矩指令看门狗超时，daemon 会自动零力矩并退出直控，随后必须重新执行模式申请与使能流程。
>
> **拒绝原因解析**：`work_mode_denied_reason(code)` 返回错误码对应的原因文本，`print_work_mode_denied_reason(client, requested, code)` 打印完整提示，均从 `bodyos` 导出。

---

## 3. 驱动器高频控制

所有传入的 `list` 长度如果不足 4 个，SDK 会自动补齐为 `0.0`。力矩、速度和位置采用非阻塞发送；电机使能同步等待缓存状态确认，不适合在高频循环中调用。

| 接口签名 | 详细说明 |
| :--- | :--- |
| `set_motor_enable(enable: bool, node_mask: int = 0x0F)` | 仅限 `USER_CONTROL`。单向发送指令，最多尝试 3 次，通过驱动器自动上报更新的缓存状态字确认实际存在节点。节点由有效的 BLE 心跳设备类型确定（心跳超时 `max(3000ms, ble_ms*2+500ms)`），仅向存在的节点下发；心跳无效、设备类型不支持或确认失败时抛出 `BodyOsError`。失能时若无法确定设备类型，仍会尝试发送一次后报错。`node_mask` 的低 4 位分别对应左髋、右髋、左膝、右膝；`0x0F` 或 `0x00` 表示全部。 |
| `set_torque(node_mask: int, torques: List[float])` | 下发力矩 (Nm)。<br>**SDK 限幅**：`[-2.0, 2.0]`；daemon 侧还会按硬件档案 `direct_control.max_torque_nm` 再次限幅并过滤 NaN/Inf。<br>**直控保护**：关节角度超出 `[-40, 112.5]°` 或转速超出直控速度限值时，该关节输出强制为 0；驱动器报警、高温、通信断开/超时或力矩指令停止超过看门狗时间时，daemon 自动零输出并退出 `USER_CONTROL`，需要重新执行模式申请/使能流程。 |
| `set_velocity(node_mask: int, speeds: List[float])` | **当前关闭**：直接抛出 `BodyOsError`（code=15，`NOT_SUPPORTED`），不发送任何请求。原语义为下发速度 (圈/秒)。 |
| `set_position(node_mask: int, positions: List[float])` | **当前关闭**：直接抛出 `BodyOsError`（code=15，`NOT_SUPPORTED`），不发送任何请求。原语义为下发位置 (圈)。 |

> **左右镜像**：电机左右对称安装，接口统一以**右侧**为基准。节点 `m0`（左髋，`0x01`）、`m2`（左膝，`0x04`）的力矩、速度、位置由 daemon 在写入驱动器载荷前取反，调用方按右侧基准传值即可；`node_mask = 0`（所有节点同值）会展开为 4 个节点分别下发。

### 步态与固件
| 接口签名 | 详细说明 |
| :--- | :--- |
| `set_gait_mode(mode: int)` | 0 = 底层算法接管，1 = 用户直接接管。每次设置后回读确认，最多尝试 3 次；失败时抛出 `BodyOsError`。 |
| `int get_gait_mode()` | 读取底层步态模式控制方式，0 = 底层算法接管，1 = 用户直接接管。 |
| `str get_firmware_version()` | 获取底层控制器的固件版本号。 |

---

## 4. 传感器读取与断线重连

```python
sensors = client.latest_sensors()
if sensors and sensors.link_state == 1:
    print(f"IMU Yaw: {sensors.data.imu.yaw}")
```

*   **读取快照**：推流正常时，`latest_sensors()` 从本地缓存读取；启动中或没有有效数据时返回 `None`。
*   **推流懒加载**：首次调用时，客户端在调用线程中连接推流 Socket，成功后启动后台线程更新缓存。连接或重置推流时该调用可能阻塞，不应假设每次调用都无 I/O。
*   **断线恢复**：推流断开后，后台接收线程停止；后续调用 `latest_sensors()` 时会尝试重新建立推流连接，而不是后台每秒自动重连。若控制 Socket 也因 daemon 重启而断开，需要关闭旧客户端并重新创建 `BodyClient`；推流恢复不代表控制连接已恢复。
*   **数据结构**：返回的 `AllSensors` 对象中的 `data` 字段是一个嵌套的 `dataclass`，您可以直接使用 `.data.imu.yaw`、`.data.motors[0].speed` 等符合直觉的属性访问。
*   **左右镜像**：电机数据统一以**右侧**为基准，左侧电机 `motors[0]`（m0 左髋）与 `motors[2]`（m2 左膝）的 `speed`、`angle_deg`、`current` 已由 daemon 取反；`hall`、`bus_voltage`、`temperature`、`status` 保持原值。
*   **去重提示**：`AllSensors.module_seq[ModuleId]` 在 daemon 每收到一帧对应模块的有效上报时递增（索引：1=驱动器、2=气压计、3=IMU、4=BLE、5=BMS、6=腿板）；推流快照本身是固定节拍，若要“一个上报帧记一行”，请用对应模块的 `module_seq` 判断新帧（`stream_seq` 是推流快照序号，每推一帧都会递增）。

---

## 5. 驱动器配置读写
| 接口签名 | 详细说明 |
| :--- | :--- |
| `clear_error(node_mask: int = 0x0F)` | 清除驱动器故障状态。 |
| `save_config()` | 将当前配置保存到驱动器 Flash。 |
| `int read_config(idx: DriverConfigIndex)` | 读取驱动器配置的 32 位原始值（如读取 `CONTROL_MODE`）。 |
| `write_config_int(idx: DriverConfigIndex, value: int)` | 写入整型配置。**注**：目前 SDK 出于安全考虑，仅开放写入 `CONTROL_MODE`。 |
| `write_config_float(DriverConfigIndex idx, value: float)` | 写入浮点型配置。**注**：目前 SDK 出于安全考虑，未开放。 |
| `set_motor_control_mode(mode: DriverControlMode)` | **智能配置**：先读取当前模式，不一致才下发，下发后自动回读验证。支持 `CURRENT`、`VELOCITY`、`POSITION_FILTER` 等。 |

---

## 6. BLE 高级增量控制（特色接口）

Python 提供增量接口，可只指定需要修改的字段；C++ 也提供增量接口。Python 客户端会尝试先同步已有状态，再合并未传入的字段。

### 6.1 增量下发（强烈推荐，安全且无需了解结构体）
| 接口签名 | 详细说明 |
| :--- | :--- |
| `update_ble_assist(mode, scene, level, active, auto_recognize, ease_scene_bit_switch, acc_scene_bit_switch, train_scene_bit_switch)` | 增量更新助力参数。例如：`update_ble_assist(level=50)` 仅改变挡位，其他参数保留。`active` 为 `0/1`（运行/暂停），`auto_recognize` 为 `0/1`（关闭/开启）。EASE/ACC 位图范围 `0x000F~0x07FF`（低 4 位固定为 1），TRAIN 位图范围 `0x03~0x0F`（低 2 位固定为 1）。 |
| `update_ble_boost(active: int)` | 增量更新 Boost 模式（0=启动，1=关闭）。 |
| `update_ble_expert(mode, smooth, base, speed, freq, resp, coeff)` | 增量更新专家模式参数。`mode` 为 0 或 1；`smooth`、`base`、`speed`、`freq`、`resp` 范围为 -200~200；`coeff` 范围为 -20~20。非法参数在同步或下发前抛出 `BodyOsError`。每次调用都会尝试同步底层专家参数作为基准。 |

### 6.2 状态读取

这些方法可能等待推流数据；专家状态还会发起同步 IPC 请求，不适合高频或实时循环。

| 接口签名 | 详细说明 |
| :--- | :--- |
| `fetch_ble_assist_status()` | 尝试从推流同步助力状态，返回 `BleAsistSetReqAck` 或 `None`。 |
| `fetch_ble_boost_status()` | 尝试从推流同步 Boost 状态，返回 `BleBoostModeReqAck` 或 `None`。 |
| `check_boost_start_conditions()` | 根据最新传感器缓存检查 Boost 启动条件（不在 Boost 模式、EASE/ACC、档位 > 80%、电池 > 50%、心跳 `alarm0 == 0`、冷却 > 60s），返回 `BoostStartCheck` 或 `None`；模块函数 `evaluate_boost_start_conditions(sensors)` 可直接用于已有传感器快照。 |
| `fetch_ble_expert_status()` | 同步推流并通过 IPC 请求专家参数，返回 `BleExpertModeReqAck` 或 `None`；请求失败可能抛出异常。 |

### 6.3 全量下发（不推荐使用，需了解详细结构体细节）
| 接口签名 | 详细说明 |
| :--- | :--- |
| `Optional[BleAsistSetReqAck] ble_set_assist(req: BleAsistSetReqAck)` | 全量下发助力参数，会阻塞等待硬件回 ACK 结构体。 |
| `Optional[BleBoostModeReqAck] ble_set_boost(req: BleBoostModeReqAck)` | 全量下发Boost参数，会阻塞等待硬件回 ACK 结构体。 |
| `Optional[BleExpertModeReqAck] ble_set_expert(req: BleExpertModeReqAck)` | 全量下发专家模式参数，会阻塞等待硬件回 ACK 结构体。 |

### 全量拉取
| 接口签名 | 详细说明 |
| :--- | :--- |
| `ble_get_expert()` | 主动向底层硬件发起 CAN 事务，拉取一次全量专家参数。 |

---

## 7. 报警与电机状态监控

| 接口签名 | 详细说明 |
| :--- | :--- |
| `get_ble_alarms() -> int` | 获取 32 位报警掩码。 |
| `get_ble_alarms_string() -> str` | 将掩码转为可读字符串（如 `L_HIP_CAN_ERR | R_KNEE_OVER_TEMP`）。 |
| `has_critical_alarms() -> bool` | 检查是否存在高危报警。**建议在主控循环中调用，若为 true 应立即执行急停。** |
| `get_motor_status(motor_id: int) -> int` | 获取指定电机（1~4）的 16 位状态字。 |
| `get_motor_status_string(motor_id: int) -> str` | 解析电机状态字（如 `SWITCHED_ON | TARGET_REACHED`）。 |
| `has_motor_fatal_error(motor_id: int) -> bool` | 检查指定电机是否包含编码器离线、过流、过压等致命故障。 |

---

## 8. 底层通信质量统计

```python
stats = client.get_communication_stats()
client.reset_communication_stats()
```

`CommunicationStats` 提供同步 IPC 往返时间、超时次数、推流帧序号丢包、
推流间隔抖动、各类传感器模块上报统计及最近链路状态，不增加硬件协议字段。

统计分为两级维护：

- 同步 IPC 请求数和超时数由 daemon 聚合并通过 POSIX 共享内存发布，
  所有连接到同一 daemon 的 SDK 进程读取相同快照。
- IPC RTT、推流接收帧数、推流丢包、流抖动和各模块上报统计由各 Python 客户端进程本地维护。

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
| `ipc_rtt_jitter_us` | IPC 往返时间抖动估计，单位微秒。 |
| `stream_frames_received` | SDK 接收到的完整流帧数。 |
| `stream_frames_expected` | 独立流序号推断的预期流帧数。 |
| `stream_frames_lost` | 独立流序号跳变推断的丢失流帧数。 |
| `stream_loss_rate` | 流丢包率，`lost / expected`，范围 `[0,1]`。 |
| `stream_interval_avg_us` | 流帧间隔平均值，单位微秒。 |
| `stream_interval_jitter_avg_us` | 相邻流帧间隔抖动平均值，单位微秒。 |
| `stream_interval_jitter_p95_us` | 相邻流帧间隔抖动 P95，单位微秒。 |
| `link_connected` | 最近一次流快照是否在线。 |
| `modules[8]` | 按模块索引的 `ModuleCommunicationStats`：`reports`、`rate_hz`、`interval_avg_us`、`interval_jitter_avg_us`、`interval_max_us`、`last_age_ms`、`seen`，由 `AllSensors.module_seq` 变化计算。 |

`reset_communication_stats()` 会清零客户端本地的 RTT 与流接收统计，
并重新建立本地流序号基准。当前 daemon 聚合计数不会由此客户端调用
原地清零；若需要重置进程共享窗口，应由 daemon 提供独立重置流程。

---

## 9. 异步 CSV 压缩录制

录制器使用后台线程和有界队列，将数据直接写入 `.csv.gz` 文件。`record_sensors()` 以非阻塞方式入队；队列满时新数据会被丢弃。启动录制会创建目录和文件，不应在高频循环中调用。

```python
from bodyos import CsvRecordConfig

# 1. 配置录制参数
cfg = CsvRecordConfig(
    dir_path="/tmp/bodyos_data",
    file_prefix="sensor_log",
    max_file_size=10 * 1024 * 1024, # 单文件 10MB 滚动
    max_files=5,                    # 最多保留 5 个文件
    duration_sec=60                 # 处理数据行时检查是否已达到 60 秒
)

# 2. 开始录制
client.start_record(cfg)

# 3. 在主循环中投递数据（非阻塞入队）
client.record_sensors(sensors)

# 4. 停止录制（等待后台线程并关闭文件）
client.stop_record()
```

`stop_record()` 最多等待后台线程 2 秒，然后关闭文件；超时情况下不能保证队列中的数据全部写完。文件滚动使用每行约 50 字节的估算值，而不是精确文件大小；时长限制在处理数据行时检查。

---

## 10. 公开接口总览

以下名称均可直接通过 `from bodyos import ...` 导入：

| 类别 | 公开名称 | 用途 |
| :--- | :--- | :--- |
| 客户端与异常 | `BodyClient`、`BodyOsError` | 连接 daemon；异常的 `code` 属性提供错误码。 |
| 工作模式与配置 | `WorkMode`、`ErrorCode`、`DriverConfigIndex`、`DriverControlMode`、`work_mode_to_string` | 工作模式、错误码、驱动器配置及模式名称。 |
| 传感器与统计 | `AllSensors`、`SensorData`、`ImuData`、`ImuQuaData`、`MotorStatus`、`BaroStatus`、`BmsStatus`、`LegStatus`、`BleHeartStatus`、`CommunicationStats`、`DirectControlStatus`、`DirectControlExitReason` | 传感器快照、通信统计和直控状态的数据类型。 |
| BLE 数据 | `BleAsistSetReqAck`、`BleBoostModeReqAck`、`BleExpertModeReqAck`、`BleExpertModeParamGetAck` | BLE 全量参数和应答的数据类型。 |
| 录制 | `CsvRecordConfig`、`CsvRecorder` | 配置录制，或直接向录制器提交数据行。 |
| 状态解析 | `Alarms`、`MotorStatusBits` | 解析报警掩码和电机状态字。 |

例如，独立解析报警与电机状态：

```python
from bodyos import Alarms, MotorStatusBits

alarm = Alarms.LEFT_HIP_CAN_COMMUNICATION_ERROR
print(Alarms.to_string(alarm), Alarms.has_critical_alarm(alarm))
print(MotorStatusBits.to_string(MotorStatusBits.SWITCHED_ON))
```
