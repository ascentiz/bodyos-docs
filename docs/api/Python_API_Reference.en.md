# Python API Reference

[← Back to the BodyOS SDK Developer Guide](./README.en.md)

The `bodyos` package provides a socket client with no third-party dependencies. It uses `ctypes` to parse the corresponding C++ memory layout and provides incremental controls, data types, and utilities. See the [public API overview](#10-public-api-overview).

```python
from bodyos import BodyClient, WorkMode, ErrorCode, CsvRecordConfig
```

---

## 1. Initialization and Lifecycle

```python
client = BodyClient(sock_path="/run/bodyos/bodyos.sock",
                    stream_sock_path="/run/bodyos/bodyos_stream.sock")
```

- **Parameter**: `sock_path` defaults to the daemon's local control socket path.
- **Streaming path**: `stream_sock_path` selects the streaming socket and retains the existing default.
- **Exception**: A failed connection raises `BodyOsError`.
- **Resource cleanup**: The client supports context management. Use `with BodyClient() as client:` when possible, or call `client.close()` after use to stop the background streaming thread safely.

---

## 2. System and Work Modes

| Interface | Description |
| :--- | :--- |
| `bool link_is_connected()` | Checks whether the underlying physical hardware, such as the STM32, is online. Each module uses `max(3 * configured report period, 1.5 seconds)`; direct control mode relaxes the minimum to 5 seconds. The link is considered disconnected when no expected module has a fresh heartbeat. |
| `str get_device_model()` | Returns the device model name from the BLE heartbeat `device_type`, for example `KIT_AZHL_AZHR`. It reads the local sensor cache (starting the stream on first use) and returns `UNKNOWN_BLE_DEV_TYPE` when no valid data is available or the device type is unknown. |
| `bool request_work_mode(mode: WorkMode, lease_ms: int = 0)` | Requests a control work-mode change. Data collection, storage, and read-only queries are allowed for multiple processes/clients in every mode without a mode request; control interfaces (assist level/mode, expert parameters, force-control passthrough) are usable by only one process at a time. Priority: `USER_CONTROL` > `AZ_CONTROL` > `NONE`; the daemon starts in `AZ_CONTROL` with control initially owned by the default key-response control process (physical keys work only when that process owns control in `AZ_CONTROL`).<br>• While the default key process owns control, a new process requesting `AZ_CONTROL`/`USER_CONTROL` is granted ownership<br>• While a non-default process owns control, requests from other processes are rejected (`False`)<br>• Any IPC request from the owner renews its lease (`lease_ms`; 0 uses 5000ms, clamped 100~600000ms); when the owner exits, disconnects, or its lease expires, control automatically returns to the default key process in `AZ_CONTROL` and BLE assist/expert defaults are reinitialized<br>• `NONE` is lowest priority and rejects control writes; an explicit `NONE` request from the owner releases control back to the default key process<br>• Returning control to `AZ_CONTROL` always sets the driver gait control mode (`gait_mode`) to 0 |
| `ErrorCode request_work_mode_status(mode: WorkMode, lease_ms: int = 0)` | Low-level work-mode request interface. It does not print or convert the result to `bool` and returns the daemon `ErrorCode`: `OK` = approved, `MODE_SWITCH_DENIED` = control is owned by another process or the priority is not allowed, `TIMEOUT` = physical link disconnected or daemon timeout, `INVALID_PARAM` = invalid mode/lease, `UNKNOWN` = empty/unknown response; IPC transport failures return their `BodyOsError` code. Useful when callers want to map error codes to their own messages. |
| `WorkMode get_work_mode()` | Returns the daemon's current work mode. |
| `get_direct_control_status()` | Read-only direct-control status query (does not change ownership; like any IPC request, a call from the current owner renews its lease), returning `DirectControlStatus` or `None`: current `work_mode`, `link_connected`, `direct_control_active`, latest `exit_reason`/monotonic `exit_seq`, and `torque_clamped_mask`, `angle_limited_mask`, `speed_limited_mask`. Suitable for polling every 200ms in a high-rate torque loop. |

> **⚠️ Safety notice**: If the underlying physical link is disconnected (`link_state = 0`), the daemon may reject a mode-change request and return `False`. During `USER_CONTROL`, driver alarms, over-temperature, communication disconnect/timeout, or a stalled torque-command watchdog make the daemon output zero torque and exit direct control automatically; the mode request and enable flow must then be repeated.
>
> **Denial reason helper**: `work_mode_denied_reason(code)` returns the reason text for a code, and `print_work_mode_denied_reason(client, requested, code)` prints the complete hint; both are exported from `bodyos`.

---

## 3. High-Frequency Motor Control

If an input `list` contains fewer than four values, the SDK pads it with `0.0`. Torque, velocity, and position use non-blocking transmission; motor enable waits synchronously for cached status confirmation and is not suitable for a high-frequency loop.

| Interface | Description |
| :--- | :--- |
| `set_motor_enable(enable: bool, node_mask: int = 0x0F)` | Requires `USER_CONTROL`. Sends a one-way command up to three times and confirms present nodes using cached status words updated by driver reports. The device type comes from a valid BLE heartbeat (timeout `max(3000ms, ble_ms*2+500ms)`), and commands are sent only to present nodes; an absent heartbeat, unsupported type, or failed confirmation raises `BodyOsError`. When disabling with an unknown device type, the command is still attempted once before reporting the error. The low four `node_mask` bits select left hip, right hip, left knee, and right knee; `0x0F` or `0x00` selects all. |
| `set_torque(node_mask: int, torques: List[float])` | Sends torque commands in Nm.<br>**SDK limit**: `[-2.0, 2.0]`; the daemon also clamps to the hardware profile's `direct_control.max_torque_nm` and rejects NaN/Inf.<br>**Direct-control protection**: if a joint angle leaves `[-40, 112.5]°` or its speed exceeds the direct-control speed limit, that joint's output is forced to 0; driver alarms, over-temperature, communication disconnect/timeout, or a stalled torque command stream send zero output and exit `USER_CONTROL` automatically, requiring the mode request/enable flow to be repeated. |
| `set_velocity(node_mask: int, speeds: List[float])` | **Currently disabled**: always raises `BodyOsError` (code=15, `NOT_SUPPORTED`) and sends nothing. Originally sent velocity in revolutions per second. |
| `set_position(node_mask: int, positions: List[float])` | **Currently disabled**: always raises `BodyOsError` (code=15, `NOT_SUPPORTED`) and sends nothing. Originally sent position in revolutions. |

> **Left/right mirroring**: The motors are mounted symmetrically and all interfaces use the **right side** as the reference. Torque, velocity, and position values for nodes `m0` (left hip, `0x01`) and `m2` (left knee, `0x04`) are sign-inverted by the daemon before they are written into the driver payload, so callers supply right-side-reference values. `node_mask = 0` (same value for all nodes) is expanded into four per-node entries.

### Gait and Firmware

| Interface | Description |
| :--- | :--- |
| `set_gait_mode(mode: int)` | `0` = lower-level algorithm controls the system; `1` = direct user control. Reads back after each setting, up to 3 attempts; raises `BodyOsError` on failure. |
| `int get_gait_mode()` | Returns the gait-control mode: `0` = lower-level algorithm; `1` = direct user control. |
| `str get_firmware_version()` | Returns the firmware version of the lower-level controller. |

---

## 4. Sensor Reads and Reconnection

```python
sensors = client.latest_sensors()
if sensors and sensors.link_state == 1:
    print(f"IMU Yaw: {sensors.data.imu.yaw}")
```

- **Snapshot reads**: When streaming is working, `latest_sensors()` reads the local cache; it returns `None` during startup or when no valid data is available.
- **Lazy streaming**: On the first call, the client connects to the streaming socket on the calling thread, then starts a background receiver on success. Starting or resetting the stream can block, so not every call is free of I/O.
- **Recovery**: When the stream disconnects, the receiver stops. A subsequent `latest_sensors()` call attempts to reconnect; the background thread does not retry every second. If a daemon restart also disconnects the control socket, close the old client and create a new `BodyClient`; a recovered stream does not mean the control connection has recovered.
- **Data structure**: The `data` field of the returned `AllSensors` object is a nested `dataclass`. Access values directly through intuitive properties such as `.data.imu.yaw` and `.data.motors[0].speed`.
- **Left/right mirroring**: Motor data uses the **right side** as the reference. For the left motors `motors[0]` (m0 left hip) and `motors[2]` (m2 left knee), the daemon has already sign-inverted `speed`, `angle_deg`, and `current`; `hall`, `bus_voltage`, `temperature`, and `status` keep their raw values.
- **Deduplication hint**: `AllSensors.module_seq[ModuleId]` increments each time the daemon accepts a sensor report for that module (index: 1=driver, 2=barometer, 3=IMU, 4=BLE, 5=BMS, 6=leg). Stream snapshots are produced on a fixed cadence, so use the module's `module_seq` entry to detect a new frame (one record per report frame); `stream_seq` is the stream snapshot sequence and increments on every broadcast.

---

## 5. Motor Configuration Read/Write

| Interface | Description |
| :--- | :--- |
| `clear_error(node_mask: int = 0x0F)` | Clears motor fault status. |
| `save_config()` | Saves the current configuration to the motor controller's flash memory. |
| `int read_config(idx: DriverConfigIndex)` | Reads a raw 32-bit motor configuration value, such as `CONTROL_MODE`. |
| `write_config_int(idx: DriverConfigIndex, value: int)` | Writes an integer configuration value. **Note**: For safety, the SDK currently allows writes only to `CONTROL_MODE`. |
| `write_config_float(DriverConfigIndex idx, value: float)` | Writes a floating-point configuration value. **Note**: This interface is currently disabled for safety. |
| `set_motor_control_mode(mode: DriverControlMode)` | **Validated configuration**: Reads the current mode first, sends a change only when needed, and reads it back automatically for verification. Supports `CURRENT`, `VELOCITY`, `POSITION_FILTER`, and other modes. |

---

## 6. Advanced Incremental BLE Control

The Python client provides incremental operations that let users specify only the fields to change; C++ also provides incremental interfaces. The Python client attempts to synchronize existing state before merging unspecified fields.

### 6.1 Incremental Updates (Strongly Recommended)

These interfaces are safer and do not require knowledge of the complete data structures.

| Interface | Description |
| :--- | :--- |
| `update_ble_assist(mode, scene, level, active, auto_recognize, ease_scene_bit_switch, acc_scene_bit_switch, train_scene_bit_switch)` | Incrementally updates assist parameters. For example, `update_ble_assist(level=50)` changes only the assist level while preserving the other parameters. `active` is `0/1` (running/paused) and `auto_recognize` is `0/1` (off/on). EASE/ACC masks range from `0x000F` to `0x07FF` with the low 4 bits fixed to `1`; the TRAIN mask ranges from `0x03` to `0x0F` with the low 2 bits fixed to `1`. |
| `update_ble_boost(active: int)` | Incrementally updates Boost mode (`0` = start, `1` = stop). |
| `update_ble_expert(mode, smooth, base, speed, freq, resp, coeff)` | Incrementally updates expert-mode parameters. `mode` is 0 or 1; `smooth`, `base`, `speed`, `freq`, and `resp` range from -200 to 200; `coeff` ranges from -20 to 20. Invalid parameters raise `BodyOsError` before synchronization or sending. Each call attempts to synchronize the lower-level expert parameters as a baseline. |

### 6.2 Status Reads

These methods may wait for stream data; expert status also makes a synchronous IPC request. They are not suitable for high-frequency or real-time loops.

| Interface | Description |
| :--- | :--- |
| `fetch_ble_assist_status()` | Attempts to synchronize assist status from the stream; returns `BleAsistSetReqAck` or `None`. |
| `fetch_ble_boost_status()` | Attempts to synchronize Boost status from the stream; returns `BleBoostModeReqAck` or `None`. |
| `check_boost_start_conditions()` | Checks Boost start conditions from the latest sensor cache (not in Boost mode, EASE/ACC, level > 80%, battery > 50%, heartbeat `alarm0 == 0`, cooldown > 60s); returns `BoostStartCheck` or `None`. The module function `evaluate_boost_start_conditions(sensors)` can also be used directly with an existing snapshot. |
| `fetch_ble_expert_status()` | Synchronizes the stream and requests expert parameters over IPC; returns `BleExpertModeReqAck` or `None`. Request failures may raise an exception. |

### 6.3 Full Updates (Not Recommended)

These interfaces require detailed knowledge of the complete data structures.

| Interface | Description |
| :--- | :--- |
| `Optional[BleAsistSetReqAck] ble_set_assist(req: BleAsistSetReqAck)` | Sends the complete assist-parameter structure and blocks while waiting for the hardware ACK structure. |
| `Optional[BleBoostModeReqAck] ble_set_boost(req: BleBoostModeReqAck)` | Sends the complete Boost-parameter structure and blocks while waiting for the hardware ACK structure. |
| `Optional[BleExpertModeReqAck] ble_set_expert(req: BleExpertModeReqAck)` | Sends the complete expert-mode structure and blocks while waiting for the hardware ACK structure. |

### Full Read

| Interface | Description |
| :--- | :--- |
| `ble_get_expert()` | Starts a CAN transaction with the underlying hardware and retrieves the complete expert-parameter set. |

---

## 7. Alarm and Motor-Status Monitoring

| Interface | Description |
| :--- | :--- |
| `get_ble_alarms() -> int` | Returns the 32-bit alarm mask. |
| `get_ble_alarms_string() -> str` | Converts the mask to a readable string, such as `L_HIP_CAN_ERR \| R_KNEE_OVER_TEMP`. |
| `has_critical_alarms() -> bool` | Checks for critical alarms. **Call this in the main control loop; if it returns `true`, execute an emergency stop immediately.** |
| `get_motor_status(motor_id: int) -> int` | Returns the 16-bit status word for motor 1–4. |
| `get_motor_status_string(motor_id: int) -> str` | Parses the motor status word, for example `SWITCHED_ON \| TARGET_REACHED`. |
| `has_motor_fatal_error(motor_id: int) -> bool` | Checks whether a motor has a fatal fault such as encoder disconnection, overcurrent, or overvoltage. |

---

## 8. Communication Quality Statistics

```python
stats = client.get_communication_stats()
client.reset_communication_stats()
```

`CommunicationStats` provides synchronous IPC round-trip time, timeout counts,
stream-frame sequence loss, stream interval jitter, per-sensor-module report
statistics and the latest link state. It does not add fields to the hardware protocol.

Statistics are maintained at two levels:

- Synchronous IPC request and timeout counts are aggregated by the daemon and
  published through POSIX shared memory. All SDK processes using the same
  daemon observe the same snapshot.
- IPC RTT, received stream frames, stream loss, stream jitter and per-module
  report statistics are maintained locally by each Python client process.

The shared snapshot uses `/bodyos_communication_stats`; set
`BODYOS_COMM_SHM_PATH` to use another segment name. Reads use a seqlock and
do not block control or stream hot paths. Fire-and-forget control frames are
excluded from IPC request, timeout and RTT statistics.

Stream loss is inferred from daemon-broadcast `AllSensors.stream_seq` jumps.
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
| `modules[8]` | `ModuleCommunicationStats` indexed by module: `reports`, `rate_hz`, `interval_avg_us`, `interval_jitter_avg_us`, `interval_max_us`, `last_age_ms`, `seen`, derived from `AllSensors.module_seq` changes. |

`reset_communication_stats()` clears the client's local RTT and stream-receive
statistics and restarts the local stream sequence baseline. It does not reset
the daemon-aggregated shared counters. A daemon-side reset operation is required
to reset a process-shared measurement window.

---

## 9. Asynchronous Compressed CSV Recording

The recorder uses a background thread and a bounded queue to write directly to `.csv.gz` files. `record_sensors()` enqueues without waiting; new data is dropped when the queue is full. Starting a recording creates directories and files, so do not start it in a high-frequency loop.

```python
from bodyos import CsvRecordConfig

# 1. Configure recording parameters
cfg = CsvRecordConfig(
    dir_path="/tmp/bodyos_data",
    file_prefix="sensor_log",
    max_file_size=10 * 1024 * 1024, # Rotate at 10 MB per file
    max_files=5,                    # Keep at most 5 files
    duration_sec=60                 # Check the 60-second limit when processing rows
)

# 2. Start recording
client.start_record(cfg)

# 3. Enqueue data in the main loop (non-blocking)
client.record_sensors(sensors)

# 4. Stop recording (wait for the worker and close the file)
client.stop_record()
```

`stop_record()` waits up to 2 seconds for the worker, then closes the file; if the wait times out, queued data is not guaranteed to be fully written. File rotation uses an estimate of approximately 50 bytes per row rather than the exact file size; the duration limit is checked when processing rows.

---

## 10. Public API Overview

All names below can be imported directly using `from bodyos import ...`:

| Category | Public names | Purpose |
| :--- | :--- | :--- |
| Client and exception | `BodyClient`, `BodyOsError` | Connect to the daemon; the exception's `code` attribute provides the error code. |
| Modes and configuration | `WorkMode`, `ErrorCode`, `DriverConfigIndex`, `DriverControlMode`, `work_mode_to_string` | Work modes, error codes, driver configuration, and mode names. |
| Sensors and statistics | `AllSensors`, `SensorData`, `ImuData`, `ImuQuaData`, `MotorStatus`, `BaroStatus`, `BmsStatus`, `LegStatus`, `BleHeartStatus`, `CommunicationStats`, `DirectControlStatus`, `DirectControlExitReason` | Sensor snapshot, communication statistics, and direct-control status data types. |
| BLE data | `BleAsistSetReqAck`, `BleBoostModeReqAck`, `BleExpertModeReqAck`, `BleExpertModeParamGetAck` | Data types for full BLE parameters and responses. |
| Recording | `CsvRecordConfig`, `CsvRecorder` | Configure recording or submit rows directly to the recorder. |
| Status decoding | `Alarms`, `MotorStatusBits` | Decode alarm masks and motor status words. |

For example, decode an alarm and a motor status independently:

```python
from bodyos import Alarms, MotorStatusBits

alarm = Alarms.LEFT_HIP_CAN_COMMUNICATION_ERROR
print(Alarms.to_string(alarm), Alarms.has_critical_alarm(alarm))
print(MotorStatusBits.to_string(MotorStatusBits.SWITCHED_ON))
```