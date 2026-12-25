# BodyOS SDK Developer Guide

Welcome to BodyOS SDK, the developer toolkit provided by BodyOS. It enables applications on B-core Pi 1 to obtain exoskeleton data, send control requests, and integrate third-party sensors and external devices.

## 🌟 Core Architecture

BodyOS uses a **daemon + dual client socket** architecture to eliminate resource contention between high-frequency control and high-volume data streaming:

- **bodyos-daemon**: Exclusively owns the underlying physical buses (UART/CAN/SPI) and maintains the 1000 Hz high-frequency control loop, hardware-state cache, health monitoring, and physical-button response. An internal **asynchronous transmit queue** prevents high-frequency control commands from blocking the IPC processing thread.
- **Application layer (SDK)**: Communicates with the daemon through local Unix domain sockets and supports both C++ and Python. Control commands are enqueued instantly and non-blockingly, while 100 Hz sensor streams are received passively without blocking. Control and data channels are completely isolated, and an **independent background transmit thread** inside the client prevents interleaving of socket streams.

## ⚡ Core Features

- **Dual-socket isolation**: Control commands do not block streaming. High-frequency streaming actively drops data for slow clients to protect low-level real-time performance.
- **End-to-end asynchronous transmission**: The client `tx_worker` thread works with the daemon-side `CanFdTransport` transmit queue. At 1000 Hz, the main thread only enqueues control commands in microseconds and never blocks.
- **Bounded-queue protection**: When a client or daemon control queue builds up, the oldest **control** commands are discarded automatically while configuration commands are retained, ensuring that the robot always acts on the latest command.
- **Synchronized request validation**: Requests that require synchronous replies, such as configuration reads, validate both `req_id` and `msg_type`. Stale packets remaining in the socket are discarded automatically to prevent timing mismatches.
- **Safe mode switching**: Provides three mutually exclusive modes—data collection only, AZ closed-loop control, and direct user control—to prevent conflicting control ownership.
- **Fast cached reads**: `latest_sensors()` returns an in-memory snapshot in microseconds, making it suitable for a 1000 Hz main control loop.
- **Physical-button integration**: Supports external GPIO buttons for physical mode and level switching in an independent thread that is not blocked by CAN bus timeouts.
- **Asynchronous recording**: Includes a Gzip CSV recorder with a background thread and a bounded queue; data may be dropped when the queue is full.
- **Hardware-failure fallback**: If the underlying hardware does not respond, the daemon retries automatically (three times by default, with an 800 ms timeout per attempt) and eventually returns a safe default such as `0` to the application, preventing an upper-layer crash.

## 🔌 Power On/Off

- **Power on/off**: The compute box can be powered on and off by applying or removing power. You can also power it off by long-pressing the compute box power button.
- **Soft shutdown**: The current hardware version does not include a dedicated soft power-off button. Before removing power, run `sudo poweroff` in a Linux terminal to shut down the system cleanly and wait for the system to power off completely. This reduces SD card wear and lowers the risk of filesystem corruption.

## 🚀 Quick Start

### 1. One-Click SDK Deployment
- Refer to the 📘 **[BodyOS SDK Deployment Guide](./Packaging.en.md)**.

- **Program Startup:** `bodyos-daemon` is automatically started by `bodyos-daemon.service`. Use `journalctrl -u bodyos-daemon.service -f` to view log output in real time. Runtime logs are saved by default to `/var/log/bodyos/bodyos.log`, with automatic rotation and Gzip compression supported.

### 2. Integrate a C++ Project

The SDK is installed to `/opt/bodyos` by default, where `current` is a symlink to the active version directory (for example `v2.0.0`). The installed integration files are:

```text
/opt/bodyos/current/
├── include/bodyos/          # Public headers: app/, common/, ipc/, az/az_driver_config.hpp
├── lib/                     # Static libraries: libbodyos_app.a, libbodyos_az.a, libbodyos_common.a, ...
└── lib/cmake/bodyos/        # CMake package files: bodyosConfig.cmake, bodyosTargets.cmake
```

`/opt/bodyos/current` is not one of the default CMake search prefixes, so point CMake at it in one of two ways:

- Pass `CMAKE_PREFIX_PATH` when configuring:

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/opt/bodyos/current
cmake --build build
```

- Or append it before `find_package` in `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.16)
project(your_app CXX)

set(CMAKE_CXX_STANDARD 17)                        # The SDK uses C++17
list(APPEND CMAKE_PREFIX_PATH "/opt/bodyos/current")

find_package(bodyos REQUIRED)                     # A minimum version also works: find_package(bodyos 2.0 REQUIRED)
add_executable(your_app main.cpp)
target_link_libraries(your_app PRIVATE bodyos::bodyos_app)
```

Linking `bodyos::bodyos_app` adds `/opt/bodyos/current/include` to the include path automatically, so plain `#include <bodyos/...>` works without a manual `-I`:

```cpp
#include <bodyos/app/client.hpp>
#include <bodyos/ipc/ipc_protocol.hpp>

int main() {
    bodyos::BodyClient client(bodyos::ipc::DEFAULT_SOCK_PATH);
    // Data collection/read-only queries are allowed in every WorkMode; no mode request needed
    auto sensors = client.latest_sensors();
    // ...
}
```

Notes:

- `bodyosConfig.cmake` checks `Threads`, `ZLIB`, and `libsystemd` (pkg-config), so the build machine needs: `sudo apt install cmake g++ pkg-config zlib1g-dev libsystemd-dev`.
- Only public headers are shipped (`bodyos/app/{client,ibody,csv_recorder}.hpp`, `bodyos/common/{alarms,boost_start_check,communication_shm,errors,logger,motor_status,types}.hpp`, `bodyos/ipc/ipc_protocol.hpp`, `bodyos/az/az_driver_config.hpp`); daemon, driver-internal, and daemon-internal safety/LED headers are not part of the SDK. See section 10 of the [C++ API Reference](./C++_API_Reference.en.md) for the full list.
- Without CMake: add `/opt/bodyos/current/include` to the header search path and link `bodyos_app`, `bodyos_az`, `bodyos_driver_canfd`, and `bodyos_common` from `lib/`, plus `-lz` and `-lpthread`.
- SDK upgrades only switch the `/opt/bodyos/current` symlink, so always reference `current` in your build configuration instead of a hard-coded `vX.Y.Z`.
- A minimal integration example is `examples/find_package_smoke` in the source repository (`bash verify.sh` on the device runs `cmake -DCMAKE_PREFIX_PATH=/opt/bodyos/current` to verify build, link, and connection).
- The `examples/` directory in the SDK package (installed at `/opt/bodyos/current/examples/`) includes a standalone `CMakeLists.txt` for building all C++ examples from the package root or `/opt/bodyos/current/`:
  ```sh
  cmake -S examples -B build-examples -DCMAKE_PREFIX_PATH=/opt/bodyos/current
  cmake --build build-examples -j
  ```

### 3. Integrate a Python Project

The SDK installer decrypts the Python SDK on the target and compiles it to `.pyc` files directly into the system `python3` site-packages. There is no source to copy and no third-party dependency (standard library + `ctypes` only).

```python
from bodyos import BodyClient

client = BodyClient()
# Data collection/read-only queries are allowed in every WorkMode; no mode request needed
sensors = client.latest_sensors()
if sensors:
    print(f"IMU Yaw: {sensors.data.imu.yaw}")
```

Notes:

- Verify the install location with `python3 -c "import bodyos; print(bodyos.__file__)"`; `from bodyos import ...` works from any directory.
- The `.pyc` files are compiled by the `python3` available at install time, so keep using that interpreter. Inside a virtual environment, create the venv with `--system-site-packages`, or copy that `bodyos` directory into the venv's site-packages.
- Example scripts are shipped at `/opt/bodyos/current/python/examples/`, for example `python3 /opt/bodyos/current/python/examples/sensor_read_record.py -t 10 -i 100`.
- `bodyos-daemon` must be running, and the current user must be able to access `/run/bodyos/bodyos.sock` and `/run/bodyos/bodyos_stream.sock` (`/run/bodyos` is owned by group `bodyos` with mode 0770, so non-root users need to join the `bodyos` group).

## 📚 Detailed Documentation

The core API descriptions and example code are split into the following documents:

- 📘 **[Complete C++ API Reference (`BodyClient` and public headers)](./C++_API_Reference.en.md)**
    - Covers work modes, high-frequency motor control (torque/velocity/position), configuration read/write operations, BLE parameter updates, and other low-level interfaces.
- 📗 **[Complete Python API Reference](./Python_API_Reference.en.md)**
    - Covers incremental interfaces, asynchronous recording, stream recovery, public data types, and memory-aligned parsing.
- 🚀 **[Official Example Guide](./Examples_Guide.en.md)**
    - Provides detailed explanations and safety mechanisms for four core demos, including C++ and Python versions of `sensor_read_record` and `body_assist_control`.

## ❓ Frequently Asked Questions

**Q: Why does requesting a work mode return `BodyOS Error: Daemon returned error code: 1`?**

A: This usually means the underlying physical hardware link is unavailable (`link_state = 0`). Check the CAN bus or serial cable, or wait for the hardware heartbeat to stabilize after power-on before requesting a mode from the daemon.

**Q: Why does the main program remain responsive while sending high-frequency control commands?**

A: The SDK implements an **end-to-end asynchronous transmit queue**. When the C++ or Python client calls a high-frequency interface such as `set_torque()`, it only performs an in-memory enqueue operation that takes microseconds. Actual socket I/O is handled by an independent background `tx_worker` thread. Even if the daemon or underlying bus is congested, the main control loop does not block.

**Q: Why did older versions hang or raise `IPC response mismatch` during exit, for example after pressing Ctrl+C?**

A: This issue has been fixed. The client `request()` function now filters stale packets, automatically discarding historical ACK packets left in the socket buffer, and applies a three-second timeout. The stop command during shutdown waits for a real daemon reply; if the underlying hardware is unresponsive, the program still exits safely after three seconds rather than hanging indefinitely.

**Q: Why was the data not compressed into `.csv.gz`?**

A: The Python recorder writes `.csv.gz` directly; the C++ recorder writes `.csv` first and compresses it in a background thread. Check the output directory, write permissions, and program logs, and call `stop_record()` before exiting. Python waits at most 2 seconds for its worker, so queued data is not guaranteed to be fully written after a timeout.

**Q: What happens if the underlying CAN hardware becomes completely unresponsive?**

A: The daemon's low-level `transact_raw` retries three times by default, with an 800 ms timeout per attempt. If all attempts fail, the daemon catches the exception and returns a fallback value to the client—for example, `0` when a configuration read fails. A synchronous client read exits and retries after a three-second timeout, while high-frequency control commands are protected by the bounded queue, which automatically discards failed or accumulated old commands. The overall system does not hang.