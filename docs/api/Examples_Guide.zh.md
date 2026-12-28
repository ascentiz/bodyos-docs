# 官方示例代码详解 (Examples)

[← 返回 BodyOS SDK 开发者手册](./README.zh.md)

本指南详细讲解 SDK 交付包中 `bin/`（C++）和 `python/examples/` 目录下的 5 个官方 Demo，帮助您快速理解 BodyOS SDK 的最佳实践与安全机制。示例源码位于 [bodyos-sdk](https://github.com/ascentiz/bodyos-sdk) 仓库的 [examples/cpp](https://github.com/ascentiz/bodyos-sdk/tree/main/examples/cpp) 和 [examples/python](https://github.com/ascentiz/bodyos-sdk/tree/main/examples/python)。

> **📌 通用提示**：
> *   **C++ 示例**：编译后输出在 SDK 包的 `bin/` 目录中（安装后位于 `/opt/bodyos/current/bin/`）。
> *   **Python SDK**：为了防止源码泄露，安装包内提供的是加密的 `bodyos.enc`。SDK 安装脚本会在目标机上自动解密、编译为 `.pyc` 并部署到 `site-packages`。因此您可以正常 `from bodyos import ...`，但无法在系统中看到源码。
> *   **Python 示例**：源码位于 SDK 包的 `python/examples/` 目录中，保持全量 `.py` 源码可见，方便您参考和修改。
> *   **安全警告**：运行任何控制类 Demo（助力、电机控制等）前，请确保底层物理硬件（CM5、CAN 总线、控制板）已上电且通讯正常。

---

## 1. `sensor_read_record` (传感器读取与异步录制)

**功能**：演示如何直接拉取传感器数据（数据采集在任何 `WorkMode` 下都允许），并利用后台线程写入压缩的 `.csv.gz`。适合做数据采集与离线算法分析。

### 运行方式
```bash
# C++ 版本
/opt/bodyos/current/bin/sensor_read_record -t 10 -i 100

# Python 版本
python3 /opt/bodyos/current/python/examples/sensor_read_record.py -t 10 -i 100
```
*   `-t 10`: 运行 10 秒后自动退出。
*   `-i 100`: 录制间隔为 100ms（内部利用 `module_seq[1]`/驱动器序号去重，避免重复写相同驱动器帧）。

### 核心逻辑与安全机制
1.  **无需申请工作模式**：数据采集/只读查询在任何 `WorkMode` 下都被允许，脚本不会申请控制模式，也不会下发任何控制或写指令。
2.  **数据去重**：主循环以 1ms 周期轮询，但内部利用 `module_seq[1]`（驱动器，`az::ModuleId::DRIVER`）去重（daemon 每收到一帧该模块的报告就递增，与 100Hz 推流快照解耦）。其它模块也可用各自序号判断新帧：`module_seq[2]`=气压计、`[3]`=IMU、`[4]`=BLE、`[5]`=BMS、`[6]`=腿板。
3.  **异步落盘**：`client.record_sensors(sensors)` 操作仅将数据放入内存队列（微秒级），真正的磁盘 IO 与 Gzip 压缩在独立后台线程中完成，**绝不影响 1000Hz 的推流接收与主循环**。
4.  **优雅退出**：退出时，脚本包含一个短暂的延时，用于等待后台 Gzip 线程完成最终的 `.csv` 到 `.csv.gz` 转换，防止数据丢失。

---

## 2. `body_assist_control` (助力模式控制)

**功能**：控制 BLE 控制盒的助力模式（EASE / ACC / TRAIN）、运动场景与助力挡位。这是用户交互最常用的功能之一。

### 运行方式
```bash
# C++ (切换为 EASE 模式，场景 2，挡位 50%)
/opt/bodyos/current/bin/body_assist_control -m 0 -s 2 -l 50

# Python
python3 /opt/bodyos/current/python/examples/body_assist_control.py -m 0 -s 2 -l 50
```
*   `-m` (mode): 0=EASE, 1=ACC, 2=TRAIN
*   `-s` (scene): 运动场景序号（不同模式有不同范围限制）
*   `-l` (level): 助力挡位 0~100%
*   `-p` (pause): 0=运行，1=暂停
*   `-a` (auto): 场景自动识别开关，0=关闭，1=开启
*   `-e` (ease): EASE 场景位图，范围 `0x000F~0x07FF`；低 4 位固定为 `1`，其余位 0=关、1=开
*   `-c` (acc): ACC 场景位图，范围 `0x000F~0x07FF`；低 4 位固定为 `1`，其余位 0=关、1=开
*   `-t` (train): TRAIN 场景位图，范围 `0x03~0x0F`；低 2 位固定为 `1`，其余位 0=关、1=开
*   `-r` (read): 仅读取当前状态并退出

### 核心逻辑与安全机制
1.  **权限接管**：脚本启动后，首先会检测 `gait_mode`。如果发现当前不由算力盒接管（不为 0），会先强制切换并**回读验证**，确保掌控了控制权后再下发助力指令。
2.  **增量更新（防误触）**：调用 `update_ble_assist` 接口时，SDK 内部会先同步一次底层当前的心跳状态作为基准。**仅覆盖您传入的参数**（如只传了 `-l`，则只改挡位），其余参数（如自动识别开关、场景位图、灯光模式）保留原值，防止意外清零。
3.  **参数合法性拦截**：在指令到达 daemon 之前，SDK 会拦截非法场景值（如 TRAIN 模式下传入场景 5）、越界挡位以及超出运动场景范围的位图。EASE/ACC 位图只允许低 11 位且低 4 位固定为 1，TRAIN 位图只允许低 4 位且低 2 位固定为 1。

---

## 3. `body_expert_control` (专家参数调整)

**功能**：微调助力算法底层的物理参数（如平滑度、基础助力、步频、响应等级等）。提供给高级调试人员或算法工程师使用。

### 运行方式
```bash
# C++ (修改平滑系数为 50，基础助力 10)
/opt/bodyos/current/bin/body_expert_control --smooth 50 --base 10

# Python
python3 /opt/bodyos/current/python/examples/body_expert_control.py --smooth 50 --base 10
```
*   `-r` (read): 从本地缓存读取全量专家参数并打印。
*   `--mode`, `--smooth`, `--base`, `--speed`, `--freq`, `--resp`, `--coeff`: 分别修改不同的物理参数。

### 核心逻辑与安全机制
1.  **静默同步（保护机制）**：专家模式参数多达十几个（且分为 Easy 和 Acc 两套）。如果直接下发极易造成未传参数的清零。SDK 内部的 `update_ble_expert` 会在首次调用时，先**静默执行一次全量参数读取**拉取设备当前状态作为基准缓存，随后仅替换传入的参数，最后打包下发。
2.  **边界检查**：不同参数允许的范围不同（如系数是 `-20~20`，其他是 `-200~200`），SDK 会在内存中提前进行边界拦截，避免发到底层被拒。

---

## 4. `body_boost_control` (Boost 模式控制)

**功能**：向 BLE 控制盒下发 Boost 模式请求，或读取当前 Boost 状态。

### 运行方式
```bash
# C++ (开始 Boost)
/opt/bodyos/current/bin/body_boost_control --start

# C++ (停止 Boost)
/opt/bodyos/current/bin/body_boost_control --stop

# C++ (检查 Boost 启动条件)
/opt/bodyos/current/bin/body_boost_control --check

# Python
python3 /opt/bodyos/current/python/examples/body_boost_control.py --start
python3 /opt/bodyos/current/python/examples/body_boost_control.py --stop
python3 /opt/bodyos/current/python/examples/body_boost_control.py --check
```
*   `--start`: 开始执行 Boost（下发 `boost_mode=0`）。
*   `--stop`: 停止 Boost（下发 `boost_mode=1`）。
*   `-c, --check`: 检查 Boost 启动条件并逐项打印是否满足。
*   `-r` (read): 仅从本地缓存读取当前 Boost 状态并退出。
*   `--start` 后 2 秒内未观察到 `turbo_mode=1` 时，会自动打印未满足的启动条件。

### 核心逻辑与安全机制
1.  **权限接管**：写入前先申请 `AZ_CONTROL` 并检测 `gait_mode`，不为 0 时先切换并**回读验证**。
2.  **增量更新**：`update_ble_boost` 先同步心跳状态作为基准，仅修改 `boost_mode`。
3.  **启动条件检查**：`--check` 调用 SDK 通用接口 `BodyClient::check_boost_start_conditions()`，逐项检查当前不是 Boost 模式（`turbo_mode == 0`）、助力模式为 EASE/ACC、助力档位 `> 80%`、电池电量 `> 50%`、心跳错误码为空（`alarm0 == 0`）、冷却时间 `> 60s`（`turbo_time > 60`）。
4.  **异步下发**：请求为单向发送，示例等待心跳确认最终 `turbo_mode` 状态；未观察到状态变化时会打印检查结果帮助定位原因。

---

## 5. `direct_motor_control` (底层电机直接控制)

**功能**：绕过所有上层步态算法，直接向 4 个驱动器发送力矩、速度或位置指令。包含软硬件级别的极限安全保护，常用于电机产线测试或自研算法验证。

### 运行方式
```bash
# C++ (力矩模式，控制 4 个电机，输出 1.0 Nm)
/opt/bodyos/current/bin/direct_motor_control -m 0 -n 0x0F -v 1.0

# Python
python3 /opt/bodyos/current/python/examples/direct_motor_control.py -m 0 -n 0x0F -v 1.0
```
*   `-m`: 0=力矩，1=速度，2=位置
*   `-n`: 节点掩码 (15 或 0x0F 代表全部四个电机)
*   `-v`: 目标值，默认为 `0.1`（左右电机对称安装，统一以右侧为基准：`m0` 左髋、`m2` 左膝在 daemon 下发前自动取反，因此四个节点填同一数值时左右实际转向相反）
*   `-t`: 控制持续时间，单位秒，默认为 `5.0`
*   `-f`: 控制频率，单位 Hz，默认为 `100`，范围为 `100~500`（例如 `-f 250`）
*   `-c`: 可选 CPU 亲和性，例如 `--cpu 2` 或 `--cpu 2,3`（仅在 Linux 生效）
*   `-r`: 仅读取当前控制模式并退出

控制循环默认以 100Hz（10ms 周期）定时发送力矩指令（可通过 `-f/--freq` 调整，范围 100~500Hz），并每 200ms 调用 `get_direct_control_status()` 检查 daemon 是否仍在 `USER_CONTROL`、链路是否在线；若 daemon 因安全保护退出，则立即停止控制循环并打印退出原因和限幅/越限掩码。

### 核心逻辑与安全机制
1.  **运行前确认**：非只读模式启动后会显示安全警告并要求输入 `y` 确认后才继续。
2.  **强制接管**：先申请 `USER_CONTROL` 模式（daemon 在切换模式时已将 `gait_mode` 置 1），示例随后**回读验证**确认接管成功后，才下发使能指令。
3.  **物理安全限幅**：在把值发送给驱动器前，代码强制进行安全范围限制（力矩 ±2.0Nm，速度 ±40 turn/s，位置 ±32 圈），越界直接拒绝。daemon 侧也会按硬件档案 `direct_control` 参数再次限幅；关节角度超出 `[-40, 112.5]°` 或速度越限时，该关节输出强制为 0；驱动器报警、高温、通信断开/超时或力矩指令看门狗超时时自动零输出并退出 `USER_CONTROL`，需要重新执行打开流程。
4.  **退出保护**：示例在交还控制前发送零速度并请求失能。失能指令单向发送，但会等待驱动器自动上报更新缓存以确认状态；失败时会报错，不能保证电机已停止。使能失败时，示例也会尝试失能。
