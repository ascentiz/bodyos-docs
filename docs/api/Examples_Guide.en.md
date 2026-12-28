# Official Example Guide

[← Back to the BodyOS SDK Developer Guide](./README.en.md)

This guide explains the five official demos under `bin/` (C++) and `python/examples/`, helping you quickly understand BodyOS SDK best practices and safety mechanisms. Example sources are in the [bodyos-sdk](https://github.com/ascentiz/bodyos-sdk) repository under [examples/cpp](https://github.com/ascentiz/bodyos-sdk/tree/main/examples/cpp) and [examples/python](https://github.com/ascentiz/bodyos-sdk/tree/main/examples/python).

> **📌 General notes**:
>
> - Compiled C++ examples are output to the `bin/` directory of the SDK package (installed at `/opt/bodyos/current/bin/`).
> - Python example sources are installed at `/opt/bodyos/current/python/examples/`. The `bodyos` package is deployed to `site-packages` by the SDK installer, so `from bodyos import ...` works directly.
> - Before running any control demo, such as assist or motor control, make sure the underlying physical hardware—including the CM5, CAN bus, and control board—is powered on and communicating normally.

---

## 1. `sensor_read_record` (Sensor Reading and Asynchronous Recording)

**Purpose**: Demonstrates how to retrieve sensor data directly (data collection is allowed in every `WorkMode`) and use a background thread to write compressed `.csv.gz` files. This example is suitable for data collection and offline algorithm analysis.

### Run

```bash
# C++ version
/opt/bodyos/current/bin/sensor_read_record -t 10 -i 100

# Python version
python3 /opt/bodyos/current/python/examples/sensor_read_record.py -t 10 -i 100
```

- `-t 10`: Exit automatically after 10 seconds.
- `-i 100`: Record at 100 ms intervals. Internally, `module_seq[1]` (driver) is used to prevent the same driver frame from being written repeatedly.

### Core Logic and Safety Mechanisms

1. **No mode request needed**: Data collection/read-only queries are allowed in every `WorkMode`; the program does not request a control mode and never sends control or write commands.
2. **Data deduplication**: The main loop polls every 1 ms, but data is considered new only when `sensors.module_seq[1]` (driver, `az::ModuleId::DRIVER`) changes. The daemon increments each `module_seq[ModuleId]` entry on every received sensor report for that module, independent of the 100 Hz stream snapshot cadence. Other modules can be used the same way: `[2]`=barometer, `[3]`=IMU, `[4]`=BLE, `[5]`=BMS, `[6]`=leg.
3. **Asynchronous disk writes**: `client.record_sensors(sensors)` only places data into an in-memory queue and returns in microseconds. Disk I/O and Gzip compression run in a background thread, so the acquisition loop is never stalled.
4. **Graceful exit**: The Python version briefly calls `sleep(500ms)` during shutdown, giving the background Gzip thread time to complete the final `.csv` to `.csv.gz` conversion.

---

## 2. `body_assist_control` (Assist-Mode Control)

**Purpose**: Controls the BLE controller's assist mode (EASE / ACC / TRAIN), movement scenario, and assist level. This is one of the most frequently used interaction features.

### Run

```bash
# C++ version: switch to EASE mode, scenario 2, assist level 50%
/opt/bodyos/current/bin/body_assist_control -m 0 -s 2 -l 50

# Python version
python3 /opt/bodyos/current/python/examples/body_assist_control.py -m 0 -s 2 -l 50
```

- `-m` (`mode`): `0` = EASE, `1` = ACC, `2` = TRAIN
- `-s` (`scene`): Scenario index; valid ranges depend on the selected mode. Use `-h` or `--help` for details.
- `-l` (`level`): Assist level from `0` to `100%`.
- `-p` (`pause`): `0` = run, `1` = pause.
- `-a` (`auto`): Scenario automatic-recognition switch; `0` = off, `1` = on.
- `-e` (`ease`): EASE scene mask; range `0x000F`–`0x07FF`. The low 4 bits are fixed to `1`; remaining bits use `0` = off, `1` = on.
- `-c` (`acc`): ACC scene mask; range `0x000F`–`0x07FF`. The low 4 bits are fixed to `1`; remaining bits use `0` = off, `1` = on.
- `-t` (`train`): TRAIN scene mask; range `0x03`–`0x0F`. The low 2 bits are fixed to `1`; remaining bits use `0` = off, `1` = on.
- `-r` (`read`): Read the current status and exit without writing changes.

### Core Logic and Safety Mechanisms

1. **Control ownership**: After startup, the program checks `gait_mode`. If the value is not `0`, meaning the lower layer is not controlled by the compute unit, the program switches modes and **reads the value back for verification** before continuing.
2. **Incremental update**: The program uses `update_ble_assist`. The SDK first obtains the current heartbeat through the background stream as a baseline, then **overwrites only the supplied parameters**. For example, `-l 50` changes only the assist level. Parameters such as the automatic-recognition switch and scene masks retain their original values unless explicitly supplied.
3. **Parameter validation**: Before sending a command to the daemon, the SDK rejects invalid mode, scene, pause, automatic-recognition, level, and scene-mask values. EASE/ACC masks are limited to their low 11 bits with the low 4 bits fixed to `1`; TRAIN masks are limited to their low 4 bits with the low 2 bits fixed to `1`.

---

## 3. `body_expert_control` (Expert-Parameter Adjustment)

**Purpose**: Fine-tunes physical parameters in the assist algorithm, such as smoothness, base assistance, cadence, and response level. This example is intended for advanced debugging personnel.

### Run

```bash
# C++ version
/opt/bodyos/current/bin/body_expert_control --smooth 50 --base 10

# Python version
python3 /opt/bodyos/current/python/examples/body_expert_control.py --smooth 50 --base 10
```

- `-r` (`read`): Read and print the complete expert-parameter set from the cache.
- `--mode`, `--smooth`, `--base`, `--speed`, `--freq`, `--resp`, `--coeff`: Modify the corresponding physical parameters.

### Core Logic and Safety Mechanisms

1. **Silent synchronization**: Expert mode includes more than ten parameters across Easy and Acc groups. If a user supplies only `--smooth`, sending a new complete structure directly would clear all other fields. On the first call, the SDK's `update_ble_expert` silently executes `BLE_GET_EXPERT` to retrieve and cache the complete device parameter set. It then replaces only the supplied values and sends the merged structure once.
2. **Range checks**: Each parameter has its own permitted range—for example, coefficients use `-20` to `20`, while other parameters use `-200` to `200`. The SDK rejects out-of-range values before transmission.

---

## 4. `body_boost_control` (BLE Boost-Mode Control)

**Purpose**: Sends a Boost-mode request to the BLE controller, or reads the current Boost status.

### Run

```bash
# C++ version: start Boost
/opt/bodyos/current/bin/body_boost_control --start

# C++ version: stop Boost
/opt/bodyos/current/bin/body_boost_control --stop

# C++ version: check Boost start conditions
/opt/bodyos/current/bin/body_boost_control --check

# Python version
python3 /opt/bodyos/current/python/examples/body_boost_control.py --start
python3 /opt/bodyos/current/python/examples/body_boost_control.py --stop
python3 /opt/bodyos/current/python/examples/body_boost_control.py --check
```

- `--start`: Start Boost (send `boost_mode=0`).
- `--stop`: Stop Boost (send `boost_mode=1`).
- `-c, --check`: Check Boost start conditions and print each result.
- `-r` (`read`): Read the current Boost status from the cache and exit without writing changes.
- If `--start` does not observe `turbo_mode=1` within 2 seconds, the example prints the unmet start conditions.

### Core Logic and Safety Mechanisms

1. **Control ownership**: Before writing, the program requests `AZ_CONTROL` and checks `gait_mode`. If the value is not `0`, it switches modes and **reads the value back for verification**.
2. **Incremental update**: `update_ble_boost` first synchronizes the heartbeat as a baseline and changes only `boost_mode`.
3. **Start condition check**: `--check` calls the SDK interface `BodyClient::check_boost_start_conditions()` and verifies each condition: not already in Boost mode (`turbo_mode == 0`), assist mode is EASE or ACC, assist level `> 80%`, battery `> 50%`, heartbeat error code clear (`alarm0 == 0`), and cooldown `> 60s` (`turbo_time > 60`).
4. **Asynchronous send**: The request is sent without waiting for a reply. The example waits for the heartbeat to confirm the final `turbo_mode`; if the change is not observed, it prints the condition check to help diagnose the cause.

---

## 5. `direct_motor_control` (Direct Low-Level Motor Control)

**Purpose**: Bypasses all gait algorithms and sends torque, velocity, or position commands directly to the four motor controllers. This example includes software- and hardware-level safety limits and is intended for motor testing or custom algorithm development.

### Run

```bash
# C++ version: torque mode, all four motors, 1.0 Nm output
/opt/bodyos/current/bin/direct_motor_control -m 0 -n 0x0F -v 1.0

# Python version
python3 /opt/bodyos/current/python/examples/direct_motor_control.py -m 0 -n 0x0F -v 1.0
```

- `-m`: `0` = torque, `1` = velocity, `2` = position.
- `-n`: Node mask; `15` or `0x0F` selects all four motors.
- `-v`: Target value; defaults to `0.1`. The motors are mounted symmetrically and use the right side as the reference: `m0` (left hip) and `m2` (left knee) are sign-inverted by the daemon before transmission, so one value applied to all four nodes moves the left and right motors in opposite directions.
- `-t`: Control duration in seconds; defaults to `5.0`.
- `-f`: Control frequency in Hz; defaults to `100`, range `100-500` (for example `-f 250`).
- `-c`: Optional CPU affinity, for example `--cpu 2` or `--cpu 2,3` (Linux only).
- `-r`: Read the current control mode and exit without sending control commands.

The control loop sends torque commands at 100 Hz (10 ms period) by default (adjustable with `-f/--freq`, range 100-500 Hz) and polls `get_direct_control_status()` every 200 ms to check that the daemon is still in `USER_CONTROL` and the link is online; if the daemon exits due to safety protection, the loop stops immediately and prints the exit reason and clamp/limit masks.

### Core Logic and Safety Mechanisms

1. **Pre-run confirmation**: In non-read-only mode the program displays a safety warning and only continues after the user enters `y`.
2. **Forced control takeover**: The program first requests `USER_CONTROL` mode (the daemon sets `gait_mode` to 1 during the mode switch), then **reads the setting back to verify** that control ownership is correct before enabling the motors.
3. **Physical safety limits**: Before a value is passed to the SDK, the example enforces the safety ranges—torque ±2.0 Nm, velocity ±40 revolutions per second, and position ±32 revolutions—and reports the applied limit in the terminal. The daemon also clamps torque using the hardware profile's `direct_control` limits; when a joint angle leaves `[-40, 112.5]°` or its speed exceeds the limit, that joint's output is forced to 0; driver alarms, over-temperature, communication disconnect/timeout, or a torque-command watchdog timeout zero the output and exit `USER_CONTROL`, requiring the open flow to be repeated.
4. **Shutdown**: The examples send zero velocity and request motor disable before returning control. Disable uses one-way transmission but waits for confirmation from the cached driver reports; failures are reported and do not guarantee that the motors stopped. If enabling fails, the examples also attempt to disable the motors.