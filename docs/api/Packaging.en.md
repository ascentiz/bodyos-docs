# BodyOS SDK Deployment Guide

## Directory Layout

```text
/opt/bodyos/
├── v2.0.0/
├── v2.1.0/
└── current -> v2.1.0 ← systemd only uses current

/etc/bodyos/daemon.conf ← User configuration (preserved during upgrades)
/var/log/bodyos/ ← Logs (preserved during upgrades)
/run/bodyos/ ← Runtime files (preserved during upgrades)
```

## Runtime Dependency Check

After deploying or upgrading from an SD-card image, run:

```bash
sudo ./check_bodyos_dependencies.sh
```

If all runtime dependencies and permissions are available, the script prints:

```text
[OK] All BodyOS runtime dependencies are installed.
```

The script reports only missing items and checks:

- `python3`, `systemd`, `udev`, `tar`, `stty`, and the dynamic linker cache
- Debian packages: `python3`, `zlib1g`, `libgpiod3`, `libsystemd0`, `libyaml-0-2`, `bluez`, `systemd`, `udev`, `tar`, and `coreutils`
- Runtime libraries: `libgpiod.so*`, `libsystemd.so*`, `libyaml-0.so*`, and `libz.so*`
- The `bodyos`, `dialout`, `spi`, and `gpio` user/groups
- `/dev/ttyAMA*` serial devices and the Bluetooth subsystem

For missing Debian packages, the script prints an `apt install` command with the exact packages.

## First-Time Installation
The `0x` plus 8 hexadecimal digits at the end of the SDK package name are the Adler-32 checksum of the tar.gz file:
```bash
tar xzf bodyos-sdk-v2.0.0-0x1a2b3c4d.tar.gz
cd bodyos-sdk-2.0.0
sudo ./bodyos_sdk_install.sh
```
To use a custom deployment path:
```bash
sudo ./bodyos_sdk_install.sh --root /usr/local/bodyos
```

`BODYOS_HW_VERSION` in `/etc/bodyos/daemon.conf` selects a YAML file under the SDK's
`current/systemd/hardware/`. The default is `hw-2026-11-13.yaml`; use
`hw-evalulation.yaml` for the evaluation board. Restart `bodyos-daemon` after changing it.
Hardware profiles follow SDK upgrades and rollbacks; maintain any changes in the SDK profile.

First-time installation enables the wired network service unless `--no-systemd` is used; it does not
deploy netplan configuration. Use `--dry-run` to preview. Upgrades update the network service only
with `--update-network-service`.

The service uses existing `eth0-dhcp` and `eth0-static` (`192.168.10.1/24`) profiles, preferring
DHCP and falling back to static. For duplicate names, set `DHCP_CONNECTION_UUID` or
`STATIC_CONNECTION_UUID` in `/etc/default/bodyos-smart-network`, then restart
`bodyos-smart-network.service` (which may briefly disconnect `eth0`). Logs: `/tmp/smart-network.log`.

The installation script does not overwrite an existing installation or residual services. For an existing deployment,
use the upgrade script; to reinstall, uninstall it first (which removes the configuration and preserves the service user by default),
then run the installer.
The upgrade script currently supports upgrades only for the default deployment path; use the uninstall command below
for custom paths.
After the daemon starts, it waits up to approximately 30 seconds to check the control IPC response and push-stream socket.
This does not guarantee that the hardware link or sensor data is healthy. If startup or readiness checks fail, installation
files and `current` are retained for troubleshooting. Check `journalctl -u bodyos-daemon -n 50 --no-pager`.

## Optional Third-Party Demos

The `3rd-party-demo/<demo>/` directories in the SDK package are optional components and are **not deployed by default**. Both the installer and the upgrader accept the same options:

- `--list-demos`: list optional demo names in this package and exit
- `--demo <name>`: deploy the named demo; repeat the option to select multiple demos
- `--all-demos`: deploy every demo in the package
- `--demo all`: equivalent to `--all-demos`

```bash
# Install: no demo is deployed by default
sudo ./bodyos_sdk_install.sh

# Install: deploy selected demos (repeatable)
sudo ./bodyos_sdk_install.sh --demo rayneo_glasses
sudo ./bodyos_sdk_install.sh --demo rayneo_glasses --demo <other_demo>

# Install: deploy all demos
sudo ./bodyos_sdk_install.sh --all-demos

# Upgrade: no demo is deployed by default; select explicitly when needed
sudo ./bodyos_sdk_upgrade.sh bodyos-sdk-v2.1.0-0x1a2b3c4d.tar.gz --demo rayneo_glasses
sudo ./bodyos_sdk_upgrade.sh bodyos-sdk-v2.1.0-0x1a2b3c4d.tar.gz --all-demos
sudo ./bodyos_sdk_upgrade.sh bodyos-sdk-v2.1.0-0x1a2b3c4d.tar.gz --list-demos

# Append demos after installing the same SDK version (does not reinstall core components; extract the matching SDK package first)
sudo ./bodyos_sdk_install.sh --demo rayneo_glasses
sudo ./bodyos_sdk_install.sh --all-demos
```

Each demo uses the same directory layout as the SDK (for example `bin/` and `systemd/`). When selected, its files are installed into the active version directory and its `systemd/*.service` units are installed, enabled and restarted. Unselected demos are not copied into the active version directory and their services are not kept across upgrades. New demos only need to follow the same `3rd-party-demo/<demo>/` convention; the generic install/upgrade scripts do not need to be changed.

When the same SDK version is already installed, rerunning `bodyos_sdk_install.sh` with `--demo` / `--all-demos` enters **append-demo mode**: it only adds the selected demo files and systemd units to the active version directory and enables/restarts those demo services. It does not modify the core SDK, reinstall the Python SDK or restart `bodyos-daemon`. If a different SDK version is installed, use `bodyos_sdk_upgrade.sh` with the demo options instead.

## Upgrade
```bash
sudo ./bodyos_sdk_upgrade.sh bodyos-sdk-v2.1.0-0x1a2b3c4d.tar.gz
```
The upgrade script parses the Adler-32 checksum from the package filename and verifies the tar.gz file; it refuses to upgrade if the checksum is missing or does not match.
The upgrade script automatically performs the following steps: extract the package → build the Python SDK → compare the systemd configuration → stop old services and residual processes → atomically switch the symlink → restart the service → roll back on failure → remove old versions.
The upgrade bounds `systemctl stop` with a timeout and, before switching, scans the deploy directory,
`bodyos-daemon`, `sensor_monitor_server`, and old service `MainPID`s, sending `SIGTERM` and escalating to
`SIGKILL` after a grace period so old processes no longer hold the serial/CAN device. `bodyos-smart-network`
keeps running by default and is stopped/updated only with `--update-network-service`.
It also stops and removes BodyOS services that the new version no longer provides (units under
`/etc/systemd/system` whose `ExecStart` points to the deploy directory), with the same stop-timeout and
residual-process handling.

## Rollback
```bash
sudo ./bodyos_sdk_upgrade.sh --rollback             # Roll back to the previous version
sudo ./bodyos_sdk_upgrade.sh --rollback-to v2.0.0   # Roll back to a specified version
sudo ./bodyos_sdk_upgrade.sh --list                 # List installed versions
```

## Uninstall
By default, `/etc/bodyos/` is removed and the `bodyos` user is preserved. Logs are deleted by default; use
`--keep-logs` to preserve them and `--keep-config` to preserve the configuration.
The profile UUID configuration in `/etc/default/bodyos-smart-network` is not removed.
Uninstall stops and removes every BodyOS service under `/etc/systemd/system`: besides the known unit names it
scans units whose `ExecStart` points to the deploy directory or whose name matches `bodyos-*.service`, so
services installed by an older version and dropped by a newer one are cleaned up as well. Enable symlinks under
`*.wants`/`*.requires` are removed too, including dangling ones whose unit file is already gone.
`systemctl stop` is bounded by a timeout; uninstall also scans residual processes by deploy path,
`bodyos-daemon`, `sensor_monitor_server`, `bodyos-smart-network.sh`, and service `MainPID`, sends `SIGTERM`,
escalates to `SIGKILL` after a grace period, and only removes deployment files after confirming no BodyOS process remains.

```bash
# Complete uninstall (requires interactive confirmation)
sudo ./bodyos_sdk_upgrade.sh --uninstall

# Skip confirmation
sudo ./bodyos_sdk_upgrade.sh --uninstall --yes

# Remove only an old version; keep the current version and configuration
sudo ./bodyos_sdk_upgrade.sh --uninstall --version v2.0.0

# Preview changes without applying them (safe)
sudo ./bodyos_sdk_upgrade.sh --uninstall --dry-run

# Uninstall but keep the configuration
sudo ./bodyos_sdk_upgrade.sh --uninstall --keep-config

# Also remove the bodyos user (removed only when no processes are running)
sudo ./bodyos_sdk_upgrade.sh --uninstall --purge-user

# Uninstall a custom-root installation (--root must precede the subcommand)
sudo ./bodyos_sdk_upgrade.sh --root /usr/local/bodyos --uninstall
```

## Frequently Asked Questions

### Q: Why does Python report `bad magic number` after an upgrade?

The upgrade script automatically recompiles `.pyc` files using the target system's `python3`. If the error persists, verify that `python3` is available.

### Q: How can I view the Git hash of the running version?

Run `bodyos-daemon --version`. It prints the version, Git hash, and build time.

### Q: Can two versions run at the same time?

No. systemd starts only `current`. Older version directories are retained, and rollback only switches the symlink.

### Q: Will old versions continue to consume disk space?

The upgrade script retains two versions—the current version and the previous version—and automatically removes older versions.
