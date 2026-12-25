# BodyOS SDK 开发者手册

欢迎使用 BodyOS SDK。它是 BodyOS 面向开发者提供的开发工具包，支持通过 B-core Pi 1 获取外骨骼数据、下发控制请求，并集成第三方传感器与外部设备。

## 🌟 核心架构
BodyOS 基于 **“守护进程 + 客户端双 Socket”** 架构，彻底解决高频控制与大数据推流之间的资源竞争问题：
*   **bodyos-daemon**：独占底层物理总线（UART/CAN/SPI），负责维持 1000Hz 的高频控制循环、硬件状态缓存、健康监控与物理按键响应。内部采用**异步发送队列**，高频控制指令不阻塞 IPC 处理线程。
*   **应用层 (SDK)**：通过本地 Unix Domain Socket 与 daemon 通信，支持 C++ 与 Python。实现了控制指令的**瞬间入队非阻塞下发**与 100Hz 的高频传感器推流（非阻塞被动接收）。控制通道与数据通道完全隔离，客户端内部通过**独立后台发送线程**保障 Socket 流不被交错。

## ⚡ 核心特性
*   **双 Socket 隔离**：控制指令不阻塞推流，高频推流采用“慢客户端主动丢弃”机制，保护底层实时性。
*   **全链路异步发送**：客户端 `tx_worker` 线程与 daemon 侧 `CanFdTransport` 发送队列协同工作，高频控制（1000Hz）在主线程仅触发“入队”操作（微秒级），绝不阻塞。
*   **防爆队列机制**：无论客户端还是 daemon，当控制队列积压时，自动丢弃最旧的**控制类**指令（保留配置指令），确保机器人永远执行最新指令。
*   **同步请求防错乱**：对于读配置等需要同步应答的请求，内部通过 `req_id` 与 `msg_type` 双重校验，自动丢弃 Socket 中残留的旧包（Stale Packet），防止时序错乱。
*   **安全模式切换**：提供“只读采集”、“AZ闭环控制”、“用户直控”三种模式，互斥访问，防止飞车。
*   **极速缓存读取**：`latest_sensors()` 直接从内存获取快照，微秒级返回，完美契合 1000Hz 主控循环。
*   **物理按键联动**：支持外接 GPIO 按键，实现模式与档位的物理切换（独立线程，不被 CAN 总线超时阻塞）。
*   **异步录制**：内置 Gzip CSV 录制器，使用后台线程和有界队列；队列满时数据可能丢失。
*   **硬件异常兜底**：底层硬件无响应时，daemon 自动重试（默认 3 次，每次 800ms），最终向应用层返回安全默认值（如 `0`），防止上层业务崩溃。

## 🔌 开关机说明

* **开关机方式**：设备可通过上下电开关机，也可长按算力盒开关机按钮关机。
* **软关机建议**：当前版本硬件暂未设计软关机按钮。建议关机前在 Linux 终端执行 `sudo poweroff` 进行软关机，等待系统完全关闭后再断电，以减少对 SD 卡寿命的影响并降低文件系统损坏的风险。

## 🚀 快速开始

### 1. SDK一键布署
* 参考 📘 **[BodyOS SDK 部署指南](./Packaging.zh.md)**
* **程序启动：** bodyos-daemon通过bodyos-daemon.service自动拉起，
 `journalctrl -u bodyos-daemon.service -f`实时查看日志输出，
运行日志默认保存在 `/var/log/bodyos/bodyos.log`，支持自动轮转与 Gzip 压缩。

### 2. C++ 项目集成
SDK 默认安装到 `/opt/bodyos`，`current` 是指向当前版本目录（如 `v2.0.0`）的软链。随包发布的内容如下：

```text
/opt/bodyos/current/
├── include/bodyos/          # 公开头文件：app/、common/、ipc/、az/az_driver_config.hpp
├── lib/                     # 静态库：libbodyos_app.a、libbodyos_az.a、libbodyos_common.a 等
└── lib/cmake/bodyos/        # CMake 包配置：bodyosConfig.cmake、bodyosTargets.cmake
```

`/opt/bodyos/current` 不在 CMake 默认搜索前缀中，需要显式告诉 CMake 去哪里找 `bodyos` 包，二选一：

* 配置时传入 `CMAKE_PREFIX_PATH`：

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/opt/bodyos/current
cmake --build build
```

* 或者在 `CMakeLists.txt` 的 `find_package` 之前追加：

```cmake
cmake_minimum_required(VERSION 3.16)
project(your_app CXX)

set(CMAKE_CXX_STANDARD 17)                        # SDK 使用 C++17
list(APPEND CMAKE_PREFIX_PATH "/opt/bodyos/current")

find_package(bodyos REQUIRED)                     # 也可以指定最低版本：find_package(bodyos 2.0 REQUIRED)
add_executable(your_app main.cpp)
target_link_libraries(your_app PRIVATE bodyos::bodyos_app)
```

链接 `bodyos::bodyos_app` 后，`/opt/bodyos/current/include` 会自动加入 include 搜索路径，直接 `#include <bodyos/...>` 即可，无需手动 `-I`：

```cpp
#include <bodyos/app/client.hpp>
#include <bodyos/ipc/ipc_protocol.hpp>

int main() {
    bodyos::BodyClient client(bodyos::ipc::DEFAULT_SOCK_PATH);
    // 数据采集/只读查询在任何 WorkMode 下都允许，无需申请工作模式
    auto sensors = client.latest_sensors();
    // ...
}
```

注意事项：

* `bodyosConfig.cmake` 会检查 `Threads`、`ZLIB` 与 `libsystemd`（pkg-config），构建机需先安装：`sudo apt install cmake g++ pkg-config zlib1g-dev libsystemd-dev`。
* SDK 只发布公开头文件（`bodyos/app/{client,ibody,csv_recorder}.hpp`、`bodyos/common/{alarms,boost_start_check,communication_shm,errors,logger,motor_status,types}.hpp`、`bodyos/ipc/ipc_protocol.hpp`、`bodyos/az/az_driver_config.hpp`），daemon、驱动层以及 daemon 内部安全/LED 逻辑头文件不随包发布，完整清单见 [C++ API 完整参考](./C++_API_Reference.zh.md) 第 10 节。
* 不使用 CMake 的工程：把 `/opt/bodyos/current/include` 加入头文件搜索路径，并链接 `lib/` 下的 `bodyos_app`、`bodyos_az`、`bodyos_driver_canfd`、`bodyos_common` 及 `-lz`、`-lpthread`。
* SDK 升级只切换 `/opt/bodyos/current` 软链，构建配置里请始终使用 `current`，不要硬编码 `vX.Y.Z`。
* 最小接入示例见源码仓库的 `examples/find_package_smoke`（设备上 `bash verify.sh` 即执行 `cmake -DCMAKE_PREFIX_PATH=/opt/bodyos/current` 验证编译、链接与连接）。
* SDK 交付包中的 `examples/`（安装后位于 `/opt/bodyos/current/examples/`）自带独立 `CMakeLists.txt`，可在交付包根目录或 `/opt/bodyos/current/` 下直接编译全部 C++ 示例：
  ```sh
  cmake -S examples -B build-examples -DCMAKE_PREFIX_PATH=/opt/bodyos/current
  cmake --build build-examples -j
  ```

### 3. Python 项目集成
Python SDK 由安装脚本在目标机上解密并编译为 `.pyc`，直接部署到系统 `python3` 的 site-packages，无需拷贝源码，也没有第三方依赖（仅标准库 + `ctypes`）：
```python
from bodyos import BodyClient

client = BodyClient()
# 数据采集/只读查询在任何 WorkMode 下都允许，无需申请工作模式
sensors = client.latest_sensors()
if sensors:
    print(f"IMU Yaw: {sensors.data.imu.yaw}")
```

注意事项：

* 可用 `python3 -c "import bodyos; print(bodyos.__file__)"` 确认安装位置；`from bodyos import ...` 在任意目录都可直接使用。
* `.pyc` 由安装时的 `python3` 编译：请继续使用同一个解释器。若在虚拟环境中使用，请加 `--system-site-packages` 创建 venv，或把该 `bodyos` 目录复制到 venv 的 site-packages。
* 示例脚本随包发布在 `/opt/bodyos/current/python/examples/`，例如 `python3 /opt/bodyos/current/python/examples/sensor_read_record.py -t 10 -i 100`。
* 运行时要求 `bodyos-daemon` 已启动，且当前用户能访问 `/run/bodyos/bodyos.sock` 与 `/run/bodyos/bodyos_stream.sock`（`/run/bodyos` 属 `bodyos` 组、权限 0770，非 root 用户需加入 `bodyos` 组）。

## 📚 详细文档导航
为了实现更好的阅读体验，核心接口说明与示例代码已拆分至以下独立文档，请点击查阅：

*   📘 **[C++ API 完整参考（BodyClient 与公开头文件）](./C++_API_Reference.zh.md)**
    *   包含工作模式、电机高频控制（力矩/速度/位置）、配置读写、BLE 参数下发等底层接口。
*   📗 **[Python API 完整参考](./Python_API_Reference.zh.md)**
    *   包含增量接口、异步录制、推流恢复、公开数据类型与内存对齐解析机制。
*   🚀 **[官方示例代码详解 (Examples)](./Examples_Guide.zh.md)**
    *   包含 C++ 与 Python 双版本的 `sensor_read_record`、`body_assist_control` 等 4 个核心 Demo 的深入解析与安全机制讲解。

## ❓ 常见问题 (FAQ)

**Q: 申请工作模式时报错 `BodyOS Error: Daemon returned error code: 1`？**
A: 这通常意味着底层物理硬件链路不通（`link_state = 0`）。请检查 CAN 总线或串口线是否接好，或者等待底层硬件心跳上电稳定后再向 daemon 申请。

**Q: 高频下发控制指令时，为什么主程序不会卡死？**
A: SDK 内部实现了**全链路异步发送队列**。C++/Python 客户端调用 `set_torque()` 等高频接口时，仅执行“微秒级”的内存入队操作，真正的 Socket I/O 由后台独立线程（`tx_worker`）完成。即使 daemon 或底层总线拥堵，主控制循环也绝不会被阻塞。

**Q: 程序在退出时（如按 Ctrl+C）发生卡死或抛出 `IPC response mismatch`？**
A: 这是旧版的问题，现已彻底修复。客户端 `request()` 函数引入了**陈旧包过滤机制**，会自动丢弃 Socket 缓冲区中历史残留的 ACK 包，并带有 3 秒超时保护。退出阶段的停车指令会真实等待 daemon 回应，若底层硬件死机，也会在 3 秒后安全兜底退出，绝不会无限卡死。

**Q: 为什么数据没有压缩成 .csv.gz？**
A: Python 录制器直接写入 `.csv.gz`；C++ 录制器先写入 `.csv`，再由后台线程压缩。请检查输出目录、写入权限及程序日志，并在退出前调用 `stop_record()`。Python 的停止操作最多等待后台线程 2 秒，超时后不能保证队列全部写完。

**Q: 如果底层 CAN 硬件彻底死机，程序会怎样？**
A: daemon 底层的 `transact_raw` 默认进行 3 次重试（每次超时 800ms），若依然失败，daemon 会捕获异常并向客户端返回兜底值（例如读取配置失败时返回 `0`）。客户端的同步读操作会在 3 秒超时后退出重试，而高频控制指令则因为有防爆队列保护，会自动丢弃发送失败或积压的旧指令，系统绝不会发生整体卡死。
