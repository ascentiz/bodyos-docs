# C++ API Reference (`client.hpp`)

[← Back to the BodyOS SDK Developer Guide](./README.en.md)

This module provides the C++ client interface for communicating with `bodyos-daemon`. It is intended for real-time control scenarios that require very high performance.

```cpp
#include <bodyos/app/client.hpp>
#include <bodyos/ipc/ipc_protocol.hpp>
```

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
| `bool link_is_connected() const` | Checks whether the underlying physical hardware, such as the STM32/controller, is online. The link is considered disconnected if no module heartbeat is received for 1.5 consecutive seconds. |
| `bool request_work_mode(WorkMode mode)` | Requests a work-mode change.<br>• `NONE`: Initial state; all reads and writes are rejected<br>• `DATA_COLLECT`: Data collection only; control writes are rejected<br>• `AZ_CONTROL`: AZ device takes control (`gait_mode=0`)<br>• `USER_CONTROL`: Direct user control (`gait_mode=1`) |
| `WorkMode get_work_mode() const` | Returns the daemon's current work mode. |

> **⚠️ Safety notice**: When `USER_CONTROL` or `AZ_CONTROL` is requested, the lower layer performs a forced safe stop, disables the motors, and switches gait-control ownership. If the link is unavailable, the daemon rejects the request and returns `false`.

---

## 3. High-Frequency Motor Control

Torque, velocity, and position use non-blocking one-way transmission suitable for a high-frequency control loop. Motor enable waits synchronously for cached status confirmation and is not suitable for that loop.

| Interface | Description |
| :--- | :--- |
| `void set_motor_enable(bool enable, uint8_t node_mask = 0x0F)` | Requires `USER_CONTROL`. Sends a one-way command up to three times and confirms present nodes using cached status words updated by driver reports. The device type comes from a BLE heartbeat received within 1.5 seconds; an absent heartbeat, unsupported type, or failed confirmation raises an error. When disabling with an unknown device type, the command is still attempted once before reporting the error. `node_mask`: `0x01` left hip, `0x02` right hip, `0x04` left knee, `0x08` right knee; `0x0F` or `0x00` selects all. |
| `void set_torque(uint8_t node_mask, const float nm[4])` | Sends torque commands in Nm.<br>**Limit**: `[-2.0, 2.0]`. |
| `void set_velocity(uint8_t node_mask, const float turn_s[4])` | Sends velocity commands in revolutions per second.<br>**Limit**: `[-40.0, 40.0]`. |
| `void set_position(uint8_t node_mask, const float turn[4])` | Sends position commands in revolutions.<br>**Limit**: `[-32.0, 32.0]`. |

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
| `std::optional<BleBootModeReqAck> ble_set_boost(const BleBootModeReqAck& req)` | Sends the complete Boost-parameter structure and blocks until the hardware returns an ACK structure. |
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
stream-frame sequence loss, stream interval jitter and the latest link state.
It does not add fields to the hardware protocol.

Statistics are maintained at two levels:

- Synchronous IPC request and timeout counts are aggregated by the daemon and
  published through POSIX shared memory. All SDK processes using the same
  daemon observe the same snapshot.
- IPC RTT, received stream frames, stream loss and stream jitter are maintained
  locally by each SDK client process.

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