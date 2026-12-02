# Python API Reference (`client.py`)

[← Back to the BodyOS SDK Developer Guide](./README.en.md)

This module provides a pure-socket client with no third-party dependencies. Internally, it uses `ctypes` to match the underlying C++ memory layout exactly, enabling high-performance data parsing. The Python client also provides script-friendly incremental interfaces and automatic reconnection.

```python
from bodyos import BodyClient, WorkMode, CsvRecordConfig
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
| `bool link_is_connected()` | Checks whether the underlying physical hardware, such as the STM32, is online. The link is considered disconnected after 1.5 seconds without data. |
| `bool request_work_mode(mode: WorkMode)` | Requests a work-mode change.<br>• `WorkMode.NONE`: Initial state<br>• `WorkMode.DATA_COLLECT`: Data collection only; control is rejected<br>• `WorkMode.AZ_CONTROL`: AZ device takes control<br>• `WorkMode.USER_CONTROL`: Direct user control |
| `WorkMode get_work_mode()` | Returns the daemon's current work mode. |

> **⚠️ Safety notice**: If the underlying physical link is disconnected (`link_state = 0`), the daemon may reject a mode-change request and return `False`.

---

## 3. High-Frequency Motor Control

If an input `list` contains fewer than four values, the SDK pads it with `0.0`. Torque, velocity, and position use non-blocking transmission; motor enable waits synchronously for cached status confirmation and is not suitable for a high-frequency loop.

| Interface | Description |
| :--- | :--- |
| `set_motor_enable(enable: bool, node_mask: int = 0x0F)` | Requires `USER_CONTROL`. Sends a one-way command up to three times and confirms present nodes using cached status words updated by driver reports. The device type comes from a BLE heartbeat received within 1.5 seconds; an absent heartbeat, unsupported type, or failed confirmation raises `BodyOsError`. When disabling with an unknown device type, the command is still attempted once before reporting the error. The low four `node_mask` bits select left hip, right hip, left knee, and right knee; `0x0F` or `0x00` selects all. |
| `set_torque(node_mask: int, torques: List[float])` | Sends torque commands in Nm.<br>**Limit**: `[-2.0, 2.0]`. |
| `set_velocity(node_mask: int, speeds: List[float])` | Sends velocity commands in revolutions per second.<br>**Limit**: `[-40.0, 40.0]`. |
| `set_position(node_mask: int, positions: List[float])` | Sends position commands in revolutions.<br>**Limit**: `[-32.0, 32.0]`. |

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

- **Fast reads**: `latest_sensors()` reads a snapshot directly from local memory in microseconds, with **no network I/O overhead**.
- **Lazy streaming**: On the first call, the SDK establishes the streaming connection in the background and starts an independent thread that continuously updates the local cache.
- **Automatic reconnection**: If the daemon restarts or the connection is lost, the background thread attempts to reconnect to `bodyos_stream.sock` once per second. After recovery, `link_state` automatically returns to `1`.
- **Data structure**: The `data` field of the returned `AllSensors` object is a nested `dataclass`. Access values directly through intuitive properties such as `.data.imu.yaw` and `.data.motors[0].speed`.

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

Unlike the C++ full-structure interfaces, the Python client provides convenient incremental operations. **Users change only the fields they need; the lower layer compares and merges the state automatically**, preventing omitted fields from being cleared accidentally.

### 6.1 Incremental Updates (Strongly Recommended)

These interfaces are safer and do not require knowledge of the complete data structures.

| Interface | Description |
| :--- | :--- |
| `update_ble_assist(mode, scene, level, active, auto_recognize, ease_scene_bit_switch, acc_scene_bit_switch, train_scene_bit_switch)` | Incrementally updates assist parameters. For example, `update_ble_assist(level=50)` changes only the assist level while preserving the other parameters. `active` is `0/1` (running/paused) and `auto_recognize` is `0/1` (off/on). EASE/ACC masks range from `0x000F` to `0x07FF` with the low 4 bits fixed to `1`; the TRAIN mask ranges from `0x03` to `0x0F` with the low 2 bits fixed to `1`. |
| `update_ble_boost(active: int)` | Incrementally updates Boost mode (`0` = start, `1` = stop). |
| `update_ble_expert(mode, smooth, base, speed, freq, resp, coeff)` | Incrementally updates expert-mode parameters. `mode` is 0 or 1; `smooth`, `base`, `speed`, `freq`, and `resp` range from -200 to 200; `coeff` ranges from -20 to 20. Invalid parameters raise `BodyOsError` before synchronization or sending. On the first call, the client silently retrieves the complete lower-level parameter set as the baseline. |

### 6.2 Cached Status Reads

| Interface | Description |
| :--- | :--- |
| `fetch_ble_assist_status()` | Reads the current cached assist status without blocking; returns `BleAsistSetReqAck` or `None`. |
| `fetch_ble_boost_status()` | Reads the cached Boost status. |
| `fetch_ble_expert_status()` | Reads the cached expert-mode status. |

### 6.3 Full Updates (Not Recommended)

These interfaces require detailed knowledge of the complete data structures.

| Interface | Description |
| :--- | :--- |
| `Optional[BleAsistSetReqAck] ble_set_assist(req: BleAsistSetReqAck)` | Sends the complete assist-parameter structure and blocks while waiting for the hardware ACK structure. |
| `Optional[BleBootModeReqAck] ble_set_boost(req: BleBootModeReqAck)` | Sends the complete Boost-parameter structure and blocks while waiting for the hardware ACK structure. |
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
stream-frame sequence loss, stream interval jitter and the latest link state.
It does not add fields to the hardware protocol.

Statistics are maintained at two levels:

- Synchronous IPC request and timeout counts are aggregated by the daemon and
  published through POSIX shared memory. All SDK processes using the same
  daemon observe the same snapshot.
- IPC RTT, received stream frames, stream loss and stream jitter are maintained
  locally by each Python client process.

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

`reset_communication_stats()` clears the client's local RTT and stream-receive
statistics and restarts the local stream sequence baseline. It does not reset
the daemon-aggregated shared counters. A daemon-side reset operation is required
to reset a process-shared measurement window.

---

## 9. Asynchronous Compressed CSV Recording

The Python client includes an asynchronous double-buffered queue, so recording never blocks the main control loop.

```python
from bodyos import CsvRecordConfig

# 1. Configure recording parameters
cfg = CsvRecordConfig(
    dir_path="/tmp/bodyos_data",
    file_prefix="sensor_log",
    max_file_size=10 * 1024 * 1024, # Rotate at 10 MB per file
    max_files=5,                    # Keep at most 5 files
    duration_sec=60                 # Stop automatically after 60 seconds
)

# 2. Start recording (returns immediately)
client.start_record(cfg)

# 3. Enqueue data in the main loop (non-blocking, microsecond-level)
client.record_sensors(sensors)

# 4. Stop recording (flush and compress safely in the background)
client.stop_record()
```

> **💡 Tip**: After `stop_record()` is called, the background thread automatically compresses remaining `.csv` files into `.csv.gz` with Zlib Gzip and removes the original files to reduce storage use.