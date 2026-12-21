# BodyOS Tools Guide

This guide introduces commonly used network and hardware monitoring tools.

## CM5 System Information

Run `bodyos-system-info.sh` for a read-only snapshot of CPU, RTC, memory, SD/eMMC, PMIC,
network interfaces, USB and fan information. Temperatures are shown in Celsius.
Serial numbers, manufacturer IDs,
temperatures and fan speeds depend on what the hardware, kernel and firmware
expose. `vcgencmd`, `ip`, `iw`, `nmcli`, `lsusb`, `hwclock` and `timedatectl` are
optional; missing tools and read failures are reported. Some information may
require device access permissions. MMC manufacturer information is normally an ID
rather than a name, and the USB topology may not map directly to physical
enclosure ports.

```bash
/opt/bodyos/current/bin/bodyos-system-info.sh
```

With no options, all sections are shown. Combine `--cpu`, `--rtc`, `--memory`,
`--storage`, `--pmic`, `--network`, `--usb` and `--fan` to select sections.
Use `--all` for every section or `--help` for help. For example:

```bash
/opt/bodyos/current/bin/bodyos-system-info.sh --cpu --memory
```

## Switch Wi-Fi Mode

Script: `switch-wifi-mode.sh`

Switch the CM5 between hotspot mode and wireless client mode.

Switch to hotspot mode:

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh ap
```

Set the hotspot name suffix and switch to hotspot mode (for example, `CM5-BOS-001`):

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh ap "001"
```

The `CM5-BOS-` prefix is retained; the suffix must be 1–24 bytes without line breaks. The SSID is saved in the hotspot profile and reused after reboot. Running `ap` without a suffix resets names that do not start with `CM5-BOS` to `CM5-BOS-000`, and otherwise retains the existing name. Changing an active hotspot temporarily disconnects its clients.

Connect to a Wi-Fi network:

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh sta "SSID" "PASSWORD"
```

Reuse a saved Wi-Fi profile:

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh sta
# Or
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh connect
```

On the first STA switch with no saved profile, the script prompts for the SSID and password:

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh sta
```

Or provide them directly:

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh sta "SSID" "PASSWORD"
```

Check the current status:

```bash
/opt/bodyos/current/bin/switch-wifi-mode.sh status
```

Show complete help:

```bash
/opt/bodyos/current/bin/switch-wifi-mode.sh --help
```

Clear the saved STA SSID and password:

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh clear-sta
```

After clearing, the script ensures the hotspot profile is available and switches to it, with autoconnect enabled for the next reboot.

Notes:

- Hotspot mode uses the `CM5-Hotspot` profile, independently of its configurable SSID.
- Client mode is saved as `CM5-STA`.
- `sta "SSID"` reuses the saved password. Provide the password again if it changed.
- `sta "SSID" ""` creates an open-network profile.
- Logs are written to `/tmp/switch-wifi-mode.log`.
- Network switching requires `sudo`, NetworkManager, and `nmcli`.
- When the hotspot profile is already active, the script checks that the device
  is connected and has a `10.42.0.*` IPv4 address. It reports an error if the
  connection is still being established or verification fails; retry once it settles.

## Health Monitor

Program: `body_health_monitor`

View hardware status, BLE alarms, and communication quality.

Print one snapshot and exit:

```bash
body_health_monitor
```

Monitor continuously for a specified number of seconds:

```bash
body_health_monitor -t 10
```

Show help:

```bash
body_health_monitor --help
```

The monitor displays:

- Motor status and faults
- BLE alarm status
- AZ device system information (BMS/motor temperature, pressure)
- CM5 host CPU core temperature
- IPC requests, timeouts, and round-trip latency
- Stream loss, frame interval, and jitter
- Link connection status

Continuous mode shows link-loss/recovery notifications and supports `Ctrl+C` to exit.

## Sensor Monitor Client

Script: `sensor_monitor_client.py`

Connects to `sensor_monitor_server` on the CM5 (default port 5003), receives the binary `AllSensors`
stream, and plots or prints sensor data in real time. The client parses the `AllSensors` stream forwarded
by `sensor_monitor_server` and automatically retries the TCP connection every second after a disconnect.

Show help:

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py --help
```

Basic usage (defaults to `10.42.0.1:5003`):

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py
# Or specify the server IP and port explicitly
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 192.168.10.1 5003
```

GUI plot mode (requires `pip install pyqtgraph PyQt5 numpy`):

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003
```

Multi-parameter mode shows up to the last 30 seconds of data (the time axis expands with the data and
scrolls once 30 seconds are full), grouped by physical quantity: IMU attitude,
motor speed, motor angle, motor current, BMS voltage/current, and temperature (motor 0/1, barometer,
and BMS ambient temperatures combined in one plot). The motor angle and motor current panels auto-scale
their Y axis; the other panels use fixed Y ranges. Use `--rate` to specify the expected stream rate in Hz (default `100`):

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --rate 100
```

Single-parameter mode is useful for focusing on the fine trend of one signal. The X axis shows up to a
120-second (2-minute) window that expands with the data, and data is cleared and restarted every
120 seconds; the Y axis auto-scales to the current data range for detail:

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --param yaw
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --param mang
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --param mcurr
```

Available `--param` values:

| Parameter | Description |
| --- | --- |
| `yaw` / `pitch` / `roll` | IMU attitude angles |
| `m0` / `m1` | Motor 0 / motor 1 speed |
| `m0ang` / `m1ang` / `mang` | Single motor angle / both motor angles side by side |
| `m0curr` / `m1curr` / `mcurr` | Single motor current / both motor currents side by side |
| `press` | Barometric pressure |
| `btemp` | Barometer temperature |
| `bvolt` / `bcurr` | BMS voltage / current |
| `etemp` | BMS ambient temperature |

Terminal-only mode (for headless environments or a text panel), refreshing the full sensor panel
(IMU, barometer, motors, BMS, and BLE) once per second:

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --no-gui
```

Notes:

- The client host needs Python 3 and `numpy`; GUI mode additionally needs `pyqtgraph` and `PyQt5`.
- If GUI dependencies are unavailable and GUI startup fails, the client logs a warning and falls back to
  terminal panel mode.
- The default address is the CM5 hotspot endpoint `10.42.0.1:5003`; when using the wired network, use
  the CM5 wired address (for example, `192.168.10.1`).
- `--param` applies to GUI mode only and is ignored in `--no-gui` terminal mode; an unknown parameter
  prints the available options and exits.
- The server is provided by `sensor-monitor-server.service`; its bind address and port can be configured
  in `/etc/bodyos/sensor-monitor.conf`.
- The client reconnects every second after a TCP disconnect; press `Ctrl+C` to exit.