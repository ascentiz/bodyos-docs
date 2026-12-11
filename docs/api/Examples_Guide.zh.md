# 官方示例代码详解 (Examples)

[← 返回 BodyOS SDK 开发者手册](./README.zh.md)

本指南详细讲解 SDK 交付包中 `bin/`（C++）和 `python/examples/` 目录下的 5 个官方 Demo，帮助您快速理解 BodyOS SDK 的最佳实践与安全机制。

> **📌 通用提示**：
> *   **C++ 示例**：编译后输出在 SDK 包的 `bin/` 目录中（安装后位于 `/opt/bodyos/current/bin/`）。
> *   **Python SDK**：为了防止源码泄露，安装包内提供的是加密的 `bodyos.enc`。SDK 安装脚本会在目标机上自动解密、编译为 `.pyc` 并部署到 `site-packages`。因此您可以正常 `from bodyos import ...`，但无法在系统中看到源码。
> *   **Python 示例**：源码位于 SDK 包的 `python/examples/` 目录中，保持全量 `.py` 源码可见，方便您参考和修改。
> *   **安全警告**：运行任何控制类 Demo（助力、电机控制等）前，请确保底层物理硬件（CM5、CAN 总线、控制板）已上电且通讯正常。

---

## 1. `sensor_read_record` (传感器读取与异步录制)

**功能**：演示如何申请只读模式（`DATA_COLLECT`），高频拉取传感器数据，并利用后台线程写入压缩的 `.csv.gz`。适合做数据采集与离线算法分析。

### 运行方式
```bash
# C++ 版本
/opt/bodyos/current/bin/sensor_read_record -t 10 -i 100

# Python 版本
python3 /opt/bodyos/current/share/bodyos/python/examples/sensor_read_record.py -t 10 -i 100
```
*   `-t 10`: 运行 10 秒后自动退出。
*   `-i 100`: 录制间隔为 100ms（内部利用 `seq` 去重，避免重复写相同帧）。

### 核心逻辑与安全机制
1.  **模式申请**：脚本首先会申请 `DATA_COLLECT` 模式。这是**绝对只读模式**，底层会强制切断一切电机使能指令，保证硬件绝对安全。
2.  **数据去重**：主循环以 1ms 周期轮询，但内部利用 `seq` 帧序号进行去重，只有发现新帧才进行处理。这保证了硬件 100Hz 的推流频率不会导致重复写入。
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
python3 /opt/bodyos/current/share/bodyos/python/examples/body_assist_control.py -m 0 -s 2 -l 50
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
python3 /opt/bodyos/current/share/bodyos/python/examples/body_expert_control.py --smooth 50 --base 10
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
# C++ (开始执行 Boost)
/opt/bodyos/current/bin/body_boost_control -m 0

# Python
python3 /opt/bodyos/current/share/bodyos/python/examples/body_boost_control.py -m 0
```
*   `-m` (mode): `boost_mode` 取值，0=开始执行 Boost，1。
*   `-r` (read): 仅从本地缓存读取当前 Boost 状态并退出。

### 核心逻辑与安全机制
1.  **权限接管**：写入前先申请 `AZ_CONTROL` 并检测 `gait_mode`，不为 0 时先切换并**回读验证**。
2.  **增量更新**：`update_ble_boost` 先同步心跳状态作为基准，仅修改 `boost_mode`。
3.  **异步下发**：请求为单向发送，示例仅提示"请求已发送"，不代表设备已确认。

---

## 5. `direct_motor_control` (底层电机直接控制)

**功能**：绕过所有上层步态算法，直接向 4 个驱动器发送力矩、速度或位置指令。包含软硬件级别的极限安全保护，常用于电机产线测试或自研算法验证。

### 运行方式
```bash
# C++ (力矩模式，控制 4 个电机，输出 1.0 Nm)
/opt/bodyos/current/bin/direct_motor_control -m 0 -n 0x0F -v 1.0

# Python
python3 /opt/bodyos/current/share/bodyos/python/examples/direct_motor_control.py -m 0 -n 0x0F -v 1.0
```
*   `-m`: 0=力矩，1=速度，2=位置
*   `-n`: 节点掩码 (15 或 0x0F 代表全部四个电机)
*   `-v`: 目标值
*   `-r`: 仅读取当前控制模式并退出

### 核心逻辑与安全机制
1.  **强制接管**：先申请 `USER_CONTROL` 模式，然后调用 `set_gait_mode(1)` 踢掉底层算法，并**回读验证**确认接管成功后，才下发使能指令。
2.  **物理安全限幅**：在把值发送给驱动器前，代码强制进行安全范围限制（力矩 ±2.0Nm，速度 ±40 turn/s，位置 ±32 圈），越界直接拒绝。
3.  **退出保护**：示例在交还控制前发送零速度并请求失能。失能指令单向发送，但会等待驱动器自动上报更新缓存以确认状态；失败时会报错，不能保证电机已停止。使能失败时，示例也会尝试失能。
