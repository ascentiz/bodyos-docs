# C++ API Reference

[← Back to the BodyOS SDK Developer Guide](./README.en.md)

This module provides the C++ client interface (`BodyClient`, declared in `client.hpp`) for communicating with `bodyos-daemon`. It is intended for real-time control scenarios that require very high performance. The data types, enums, error codes, alarm helpers, and other public headers that the interface uses are listed in [Section 10](#10-public-header-overview).

```cpp
#include <bodyos/app/client.hpp>
#include <bodyos/ipc/ipc_protocol.hpp>
```

`client.hpp` already includes `csv_recorder.hpp`, `ibody.hpp`, `az_driver_config.hpp`, and `common/errors.hpp`, which in turn pull in `types.hpp`. Include the other headers from Section 10 only when you use their contents.

---

## 1. Initialization and Lifecycle

```cpp
explicit BodyClient(const std::string& sock_path);
BodyClient(const std::string& sock_path, const std::string& stream_sock_path);
~BodyClient();
```

- **Parameter**: `sock_path` is normally `bodyos::ipc::DEFAULT_SOCK_PATH` (`/run/bodyos/bodyos.sock`).
- **Streaming path**: The two-argument constructor accepts a streaming socket path; the existing constructor continues to use `/run/bodyos/bodyos_stream.sock`.
- **Exception**: A failed socket connection or socket creation throws `BodyOsError`.
- **Destructor**: `~BodyClient()` automatically stops the internal background streaming thread and safely closes the underlying socket handle.

---

## 2. System and Status

| Interface | Description |
| :--- | :--- |
| `bool link_is_connected() const` | Checks whether the underlying physical hardware, such as the STM32/controller, is online. `1.5 seconds` is the minimum floor (`LINK_TIMEOUT_MS`), not a single timeout applied to every module; each module times out after `max(3 * its configured report period, 1.5 seconds)`. With default periods, DRIVER/IMU (10 ms) and BAROMETER (20 ms) use 1.5 seconds, while BLE/BMS (1000 ms) use 3 seconds. Direct control mode (`gait_mode=1`) relaxes the floor to 5 seconds. The link is considered disconnected before the first valid report after startup, and when all expected modules have exceeded their individual timeouts. |
| `std::string get_device_model() const` | Returns the device model name from the BLE heartbeat `device_type`, for example `KIT_AZHL_AZHR`. It reads the local sensor cache (starting the stream on first use) and returns `UNKNOWN_BLE_DEV_TYPE` when no valid data is available or the device type is unknown. |
| `bool request_work_mode(WorkMode mode, uint32_t lease_ms = 0)` | Requests a control work-mode change. Data collection, storage, and read-only queries are allowed for multiple processes/clients in every mode without a mode request; control interfaces (assist level/mode, expert parameters, force-control passthrough) are usable by only one process at a time. Priority: `USER_CONTROL` > `AZ_CONTROL` > `NONE`; the daemon starts in `AZ_CONTROL` with control initially owned by the default key-response control process (physical keys work only when that process owns control in `AZ_CONTROL`).<br>• While the default key process owns control, a new process requesting `AZ_CONTROL`/`USER_CONTROL` is granted ownership<br>• While a non-default process owns control, requests from other processes are rejected (`false`)<br>• Any IPC request from the owner renews its lease (`lease_ms`; 0 uses 5000ms, clamped 100~600000ms); when the owner exits, disconnects, or its lease expires, control automatically returns to the default key process in `AZ_CONTROL` and BLE assist/expert defaults are reinitialized<br>• `NONE` is lowest priority and rejects control writes; an explicit `NONE` request from the owner releases control back to the default key process<br>• Returning control to `AZ_CONTROL` always sets the driver gait control mode (`gait_mode`) to 0 |
| `ErrorCode request_work_mode_status(WorkMode mode, uint32_t lease_ms = 0)` | Low-level work-mode request interface. It does not log or convert the result to `bool` and returns the daemon `ErrorCode`: `OK` = approved, `MODE_SWITCH_DENIED` = control is owned by another process or the priority is not allowed, `TIMEOUT` = physical link disconnected or daemon timeout, `INVALID_PARAM` = invalid mode/lease, `UNKNOWN` = empty/unknown response; IPC transport failures return their `BodyOsError` code. Useful when callers want to map error codes to their own messages. |
| `WorkMode get_work_mode() const` | Returns the daemon's current work mode. |
| `std::optional<DirectControlStatus> get_direct_control_status() const` | Read-only direct-control status query (does not change ownership; like any IPC request, a call from the current owner renews its lease): current `WorkMode`, link state, whether `USER_CONTROL` is still active, the latest exit reason/sequence (`exit_reason`/`exit_seq`), and the latest torque-clamp/angle-limit/speed-limit masks. Poll every 200ms in high-rate torque loops to detect daemon safety exits; returns `std::nullopt` when the daemon is unreachable. |

> **⚠️ Safety notice**: When `USER_CONTROL` or `AZ_CONTROL` is requested, the lower layer performs a forced safe stop, disables the motors, and switches gait-control ownership. If the link is unavailable, the daemon rejects the request and returns `false`. During `USER_CONTROL`, driver alarms, over-temperature, communication disconnect/timeout, or a stalled torque-command watchdog make the daemon output zero torque and exit direct control automatically; the mode request and enable flow must then be repeated.
>
> **Denial reason helper**: `bodyos::work_mode_denied_reason(ErrorCode)` returns the reason text for a code, and `bodyos::print_work_mode_denied_reason(client, requested, code)` prints the complete hint (both defined in `bodyos/common/errors.hpp`).

---

## 3. High-Frequency Motor Control

Torque, velocity, and position use non-blocking one-way transmission suitable for a high-frequency control loop. Motor enable waits synchronously for cached status confirmation and is not suitable for that loop.

| Interface | Description |
| :--- | :--- |
| `void set_motor_enable(bool enable, uint8_t node_mask = 0x0F)` | Requires `USER_CONTROL`. Sends a one-way command up to three times and confirms present nodes using cached status words updated by driver reports. The device type comes from a valid BLE heartbeat (timeout `max(3000ms, ble_ms*2+500ms)`), and commands are sent only to present nodes; an absent heartbeat, unsupported type, or failed confirmation raises an error. When disabling with an unknown device type, the command is still attempted once before reporting the error. `node_mask`: `0x01` left hip, `0x02` right hip, `0x04` left knee, `0x08` right knee; `0x0F` or `0x00` selects all. |
| `void set_torque(uint8_t node_mask, const float nm[4])` | Sends torque commands in Nm.<br>**SDK limit**: `[-2.0, 2.0]`; the daemon also clamps to the hardware profile's `direct_control.max_torque_nm` and rejects NaN/Inf.<br>**Direct-control protection**: if a joint angle leaves `[-40, 112.5]°` or its speed exceeds the direct-control speed limit, that joint's output is forced to 0; driver alarms, over-temperature, communication disconnect/timeout, or a stalled torque command stream send zero output and exit `USER_CONTROL` automatically, requiring the mode request/enable flow to be repeated. |
| `void set_velocity(uint8_t node_mask, const float turn_s[4])` | **Currently disabled**: always throws `BodyOsError` (`NOT_SUPPORTED`) and sends nothing. Originally sent velocity in revolutions per second. |
| `void set_position(uint8_t node_mask, const float turn[4])` | **Currently disabled**: always throws `BodyOsError` (`NOT_SUPPORTED`) and sends nothing. Originally sent position in revolutions. |

> **Left/right mirroring**: The motors are mounted symmetrically and all interfaces use the **right side** as the reference. Torque, velocity, and position values for nodes `m0` (left hip, `0x01`) and `m2` (left knee, `0x04`) are sign-inverted by the daemon before they are written into the driver payload, so callers simply supply right-side-reference values. `node_mask = 0x00` (same value for all nodes) is expanded into four per-node entries with their respective signs.

### Gait and Firmware

| Interface | Description |
| :--- | :--- |
| `void set_gait_mode(uint8_t mode)` | `0` = lower-level algorithm controls the system; `1` = direct user control. Reads back after each setting, up to 3 attempts; throws `BodyOsError` on failure. |
| `uint8_t get_gait_mode()` | Returns the gait-control mode: `0` = lower-level algorithm; `1` = direct user control. |
| `std::string get_firmware_version()` | Returns the firmware version of the lower-level controller. |

---

## 4. Fast Sensor Data Access

```cpp
std::optional<AllSensors> latest_sensors() const;
```

- **Behavior**: Returns in microseconds with **no IPC network overhead**. The implementation is lazy: the first call automatically starts the background streaming thread, synchronized with the lower-level 100 Hz data stream.
- **Return value**: Returns an `AllSensors` structure snapshot on success, or `std::nullopt` while disconnected or initializing.
- **Use case**: Suitable for a 1000 Hz main control loop because it reads the latest sensor cache directly from memory without blocking.
- **Note**: If `link_state == 0`, the physical hardware is offline and the returned data is the last valid snapshot.
- **Deduplication hint**: `AllSensors::module_seq[ModuleId]` increments each time the daemon accepts a sensor report for that module (index: 1=driver, 2=barometer, 3=IMU, 4=BLE, 5=BMS, 6=leg). Stream snapshots are produced on a fixed cadence, so use the module's `module_seq` entry to detect a new frame (one record per report frame); `stream_seq` is the stream snapshot sequence and increments on every broadcast.
- **Left/right mirroring**: Motor data uses the **right side** as the reference. For the left motors `motors[0]` (m0 left hip) and `motors[2]` (m2 left knee), the daemon has already sign-inverted `speed`, `angle_deg`, and `current`; `hall`, `bus_voltage`, `temperature`, and `status` keep their raw values.

---

## 5. Motor Configuration Read/Write

| Interface | Description |
| :--- | :--- |
| `void clear_error(uint8_t node_mask = 0x0F)` | Clears motor-controller fault states. |
| `void save_config()` | Saves the current configuration to the motor controller's flash memory. |
| `uint32_t read_config(DriverConfigIndex idx)` | Reads the raw 32-bit value of a motor-controller setting, such as `CONTROL_MODE`. |
| `void write_config_int(DriverConfigIndex idx, int32_t value)` | Writes an integer setting. **Note**: For safety, the SDK currently allows writes only to `CONTROL_MODE`. |
| `void write_config_float(DriverConfigIndex idx, float value)` | Writes a floating-point setting. **Note**: This interface is currently disabled for safety. |
| `void set_motor_control_mode(DriverControlMode mode)` | **Validated configuration**: Reads the current mode first, sends a change only when needed, and reads it back automatically for verification. Supports `CURRENT`, `VELOCITY`, `POSITION_FILTER`, and other modes. |

---

## 6. BLE Assist and Expert Control

The SDK provides two interface groups: **incremental interfaces** (recommended) and **full-structure interfaces**.

### 6.1 Incremental Interfaces (Strongly Recommended)

These interfaces are safer and do not require knowledge of the complete data structures.

| Interface | Description |
| :--- | :--- |
| `void update_ble_assist(mode, scene, level, pause, auto_recognize, ease_scene_bit_switch, acc_scene_bit_switch, train_scene_bit_switch)` | Incrementally updates assist parameters. The current lower-level heartbeat is used as the baseline; only supplied parameters are changed, while omitted parameters retain their original values. Supported fields include mode, scene, level, pause, auto-recognition, and the three scene bit switches. EASE/ACC masks range from `0x000F` to `0x07FF` with the low 4 bits fixed to `1`; the TRAIN mask ranges from `0x03` to `0x0F` with the low 2 bits fixed to `1`. |
| `void update_ble_boost(uint8_t active)` | Incrementally updates Boost mode (`0` = start, `1` = stop). |
| `void update_ble_expert(mode, smooth, base, speed...)` | Incrementally updates expert-mode parameters. |

### 6.2 Full-Structure Write Interfaces

These low-level pass-through interfaces are not recommended unless you understand the complete structures.

| Interface | Description |
| :--- | :--- |
| `std::optional<BleAsistSetReqAck> ble_set_assist(const BleAsistSetReqAck& req)` | Sends the complete assist-parameter structure and blocks until the hardware returns an ACK structure. |
| `std::optional<BleBoostModeReqAck> ble_set_boost(const BleBoostModeReqAck& req)` | Sends the complete Boost-parameter structure and blocks until the hardware returns an ACK structure. |
| `std::optional<BleExpertModeReqAck> ble_set_expert(const BleExpertModeReqAck& req)` | Sends the complete expert-mode structure and blocks until the hardware returns an ACK structure. |

### Full Read

| Interface | Description |
| :--- | :--- |
| `std::optional<BleExpertModeParamGetAck> ble_get_expert()` | Retrieves the complete set of expert parameters from the hardware. |

### 6.3 Cached Status Reads (Non-Blocking)

| Interface | Description |
| :--- | :--- |
| `std::optional<BleAsistSetReqAck> fetch_ble_assist_status()` | Reads the current cached assist-setting status without triggering a lower-level CAN transaction. |
| `std::optional<BleAsistSetReqAck> fetch_ble_boost_status()` | Reads the current cached Boost-setting status without triggering a lower-level CAN transaction. |
| `std::optional<BoostStartCheck> check_boost_start_conditions() const` | Checks Boost start conditions from the latest sensor cache (not in Boost mode, EASE/ACC, level > 80%, battery > 50%, heartbeat `alarm0 == 0`, cooldown > 60s) and returns per-condition results with current values; returns `std::nullopt` when no cache is available. The pure function `evaluate_boost_start_conditions(const AllSensors&)` can also be used directly with an existing snapshot. |
| `std::optional<BleAsistSetReqAck> fetch_ble_expert_status()` | Reads the current cached expert-mode status without triggering a lower-level CAN transaction. |

---

## 7. Alarm and Fault Monitoring

| Interface | Description |
| :--- | :--- |
| `uint32_t get_ble_alarms() const` | Returns the 32-bit alarm mask, including conditions such as CAN communication loss and motor overtemperature. |
| `std::string get_ble_alarms_string() const` | Converts the mask to human-readable alarm text, such as `L_HIP_OVER_TEMP \| DRIVER_PROTECT`. |
| `bool has_critical_alarms() const` | Checks for critical alarms. **Call this in the 1000 Hz control loop; if it returns `true`, execute emergency-stop logic immediately.** |
| `uint16_t get_motor_status(uint8_t motor_id) const` | Returns the 16-bit status word for motor 1–4. |
| `std::string get_motor_status_string(uint8_t motor_id) const` | Parses a motor status word into text such as `SWITCHED_ON \| TARGET_REACHED`. |
| `bool has_motor_fatal_error(uint8_t motor_id) const` | Checks whether the specified motor has a fatal fault such as encoder offline, overcurrent, or overvoltage. |

---

## 8. Communication Quality Statistics

```cpp
CommunicationStats stats = client.get_communication_stats();
client.reset_communication_stats();
```

`CommunicationStats` provides synchronous IPC round-trip time, timeout counts,
stream-frame sequence loss, stream interval jitter, per-sensor-module report
statistics and the latest link state. It does not add fields to the hardware protocol.

Statistics are maintained at two levels:

- Synchronous IPC request and timeout counts are aggregated by the daemon and
  published through POSIX shared memory. All SDK processes using the same
  daemon observe the same snapshot.
- IPC RTT, received stream frames, stream loss, stream jitter and per-module
  report statistics are maintained locally by each SDK client process.

The shared snapshot uses `/bodyos_communication_stats`; set
`BODYOS_COMM_SHM_PATH` to use another segment name. Reads use a seqlock and
do not block control or stream hot paths. Fire-and-forget control frames are
excluded from IPC request, timeout and RTT statistics.

Stream loss is inferred from daemon-broadcast `AllSensors::stream_seq` jumps.
It is not an exact physical CAN/SPI/serial link-loss measurement.

| Field | Meaning |
| :--- | :--- |
| `ipc_requests` | Synchronous IPC requests in the daemon shared snapshot; excludes control frames that do not wait for a reply. |
| `ipc_timeouts` | Synchronous IPC timeout, close or read/write failures in the daemon shared snapshot. |
| `ipc_rtt_avg_us` / `ipc_rtt_p95_us` | IPC round-trip average/P95 in microseconds. |
| `ipc_rtt_jitter_us` | IPC round-trip jitter estimate in microseconds. |
| `stream_frames_received` | Complete stream snapshots received by the client. |
| `stream_frames_expected` | Stream frames inferred from `stream_seq`. |
| `stream_frames_lost` | Stream frames inferred lost from `stream_seq` gaps. |
| `stream_loss_rate` | `lost / expected`, in the range `[0,1]`. |
| `stream_interval_avg_us` | Average stream frame interval in microseconds. |
| `stream_interval_jitter_avg_us` | Average adjacent interval jitter in microseconds. |
| `stream_interval_jitter_p95_us` | P95 adjacent interval jitter in microseconds. |
| `link_connected` | Latest stream snapshot link state. |
| `module_stats[8]` | Per-module report statistics indexed by `az::ModuleId`: `reports`, `rate_hz`, `interval_avg_us`, `interval_jitter_avg_us`, `interval_max_us`, `last_age_ms`, `seen`, derived from `AllSensors::module_seq` changes. |

`reset_communication_stats()` clears the client's local RTT and stream-receive
statistics and restarts the local stream sequence baseline. It does not reset
the daemon-aggregated shared counters. A daemon-side reset operation is required
to reset a process-shared measurement window.

---

## 9. Asynchronous Data Recording

| Interface | Description |
| :--- | :--- |
| `void start_record(const CsvRecordConfig& cfg)` | Starts background asynchronous recording. Supports file-size rotation, maximum file count, and duration limits, with Gzip compression during recording. |
| `void record_sensors(const AllSensors& s)` | Enqueues the current sensor snapshot without blocking. |
| `void stop_record()` | Stops recording and tells the background thread to flush queued data safely to disk. |

> **💡 Tip**: When a single file reaches `max_file_size`, or when `stop()` is called, `CsvRecorder` automatically converts `.csv` to compressed `.csv.gz` in the background, significantly reducing storage use.

---

## 10. Public Header Overview

All headers are installed under `<prefix>/include/bodyos/`. Linking `bodyos::bodyos_app` (see the [Developer Guide](./README.en.md)) puts them on your include path. The SDK provides only the public headers listed below.

### 10.1 Application Layer

| Header | Main contents | When to use |
| :--- | :--- | :--- |
| `bodyos/app/client.hpp` | `BodyClient`: IPC client for `bodyos-daemon` | Always; this is the main entry point |
| `bodyos/app/ibody.hpp` | `IBody`: abstract interface shared by direct and IPC modes | When you want code that does not depend on a concrete implementation |
| `bodyos/app/csv_recorder.hpp` | `CsvRecordConfig` (file prefix, directory, size rotation, file count, duration limit) and `CsvRecorder` | To configure `start_record()` (Section 9) |

### 10.2 Data Types and Constants

| Header | Main contents | When to use |
| :--- | :--- | :--- |
| `bodyos/common/types.hpp` | Sensor structures `AllSensors`, `SensorData`, `MotorStatus`, `ImuData`, `ImuQuaData`, `BaroStatus`, `BmsStatus`, `LegStatus`; BLE structures `BleHeartStatus`, `BleAsistSetReqAck`, `BleBoostModeReqAck`, `BleExpertModeReqAck`, `BleExpertModeParamGetAck`; `WorkMode` and `work_mode_to_string()`; `CommunicationStats`; `DirectControlStatus` and `DirectControlExitReason`; `LINK_TIMEOUT_MS` | Reading sensor data, setting work mode, BLE control, direct-control status query |
| `bodyos/az/az_driver_config.hpp` | `DriverControlMode`, `DriverConfigIndex`, `get_config_map()`, node masks `NODE_HIP_LEFT`, `NODE_HIP_RIGHT`, `NODE_KNEE_LEFT`, `NODE_KNEE_RIGHT`, `NODE_ALL` | Motor configuration read/write (Section 5) and `node_mask` arguments |
| `bodyos/common/errors.hpp` | `ErrorCode` and the `BodyOsError` exception (`code()` returns the error code) | Catching exceptions thrown by the interfaces |
| `bodyos/common/alarms.hpp` | Alarm bits in `bodyos::alarms` (for example `LEFT_HIP_CAN_COMMUNICATION_ERROR`), `CRITICAL_MASK`, `to_string()`, `has_critical_alarm()` | Decoding `get_ble_alarms()` and `BleHeartStatus::alarm0` yourself |
| `bodyos/common/motor_status.hpp` | `MOTOR_STATUS_*` bit masks, `motor_status_to_string()`, `has_motor_fatal_error()` | Decoding `MotorStatus::status` and `get_motor_status()` yourself |

### 10.3 Utilities and Low-Level Interfaces

| Header | Main contents | When to use |
| :--- | :--- | :--- |
| `bodyos/common/logger.hpp` | `Logger`, `LogConfig`, `LogLevel`, `BODYOS_LOG_*` macros (async logging, file rotation) | Application logging that must not block the control loop |
| `bodyos/ipc/ipc_protocol.hpp` | `DEFAULT_SOCK_PATH`, `STREAM_SOCK_PATH`, `MsgType`, and the frame header | Socket paths for the constructor; the message definitions are needed only if you implement your own IPC client |
| `bodyos/common/communication_shm.hpp` | Shared-memory reader for `SharedCommunicationStats` (`Reader`, `SegmentReader`) | Reading the daemon's communication statistics directly from another process (Section 8) |

Example: handling errors and decoding alarms.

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
            // Execute emergency-stop logic
        }
    }
} catch (const bodyos::BodyOsError& e) {
    // e.code() is a bodyos::ErrorCode
}
```