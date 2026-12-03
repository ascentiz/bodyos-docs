# BodyOS Tools Guide

This guide introduces commonly used network and hardware monitoring tools.

## Switch Wi-Fi Mode

Script: `switch-wifi-mode.sh`

Switch the CM5 between hotspot mode and wireless client mode.

Switch to hotspot mode:

```bash
sudo switch-wifi-mode.sh ap
```

Connect to a Wi-Fi network:

```bash
sudo switch-wifi-mode.sh sta "SSID" "PASSWORD"
```

Reuse a saved Wi-Fi profile:

```bash
sudo switch-wifi-mode.sh sta
# Or
sudo switch-wifi-mode.sh connect
```

On the first STA switch with no saved profile, the script prompts for the SSID and password:

```bash
sudo switch-wifi-mode.sh sta
```

Or provide them directly:

```bash
sudo switch-wifi-mode.sh sta "SSID" "PASSWORD"
```

Check the current status:

```bash
switch-wifi-mode.sh status
```

Show complete help:

```bash
switch-wifi-mode.sh --help
```

Clear the saved STA SSID and password:

```bash
sudo switch-wifi-mode.sh clear-sta
```

After clearing, the script ensures the hotspot profile is available and switches to it, with autoconnect enabled for the next reboot.

Notes:

- Hotspot mode uses the `CM5-Hotspot` profile.
- Client mode is saved as `CM5-STA`.
- `sta "SSID"` reuses the saved password. Provide the password again if it changed.
- `sta "SSID" ""` creates an open-network profile.
- Logs are written to `/tmp/switch-wifi-mode.log`.
- Network switching requires `sudo`, NetworkManager, and `nmcli`.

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
- BMS temperature, pressure, and other system information
- IPC requests, timeouts, and round-trip latency
- Stream loss, frame interval, and jitter
- Link connection status

Continuous mode shows link-loss/recovery notifications and supports `Ctrl+C` to exit.