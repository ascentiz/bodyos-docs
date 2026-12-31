# Installation

This page provides download, verification, first-time installation, and uninstall instructions for official BodyOS SDK packages.

## SDK Repository and Downloads

- SDK source repository: [ascentiz/bodyos-sdk](https://github.com/ascentiz/bodyos-sdk) (public headers, C++/Python examples, install scripts)
- SDK package downloads: [GitHub Releases](https://github.com/ascentiz/bodyos-sdk/releases)
- Current release: [BodyOS SDK v2.0.0](https://github.com/ascentiz/bodyos-sdk/releases/tag/v2.0.0)

!!! info "Current Release"
    `v2.0.0` is the first public release of the BodyOS SDK, targeting Linux arm64 / Raspberry Pi CM5 (B-core Pi 1).

## SDK Downloads

| Version | Platform | Package | Size | SHA-256 |
| --- | --- | --- | --- | --- |
| v2.0.0 | Linux arm64 / CM5 | [bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz](https://github.com/ascentiz/bodyos-sdk/releases/download/v2.0.0/bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz) | 1.27 MiB (1,331,720 bytes) | `e1d77d89128897f903e009dae044e35702bf513bca14094160799db9111cca34` |

SHA-256 checksum file: [bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz.sha256](https://github.com/ascentiz/bodyos-sdk/releases/download/v2.0.0/bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz.sha256)

## Verify the Download

```bash
sha256sum -c bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz.sha256
```

The output `bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz: OK` confirms the download. Do not extract or install the package if verification fails.

## First-Time Installation

On a CM5, extract the package and check runtime dependencies:

```bash
tar xzf bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz
cd bodyos-sdk-2.0.0
sudo ./check_bodyos_dependencies.sh
```

!!! warning "Devices with the factory-installed legacy v2.0.0"
    Devices ship with an earlier build labeled `v2.0.0`. The installer does not overwrite an existing installation or the `/opt/bodyos/v2.0.0` directory, so `bodyos_sdk_install.sh` is rejected until the old installation is removed. Uninstall the factory version before the first-time installation:

    ```bash
    sudo ./bodyos_sdk_upgrade.sh --uninstall --yes
    ```

    Uninstall removes `/etc/bodyos` by default. Back up custom configuration first, or add `--keep-config` to the uninstall command.

After the old version is removed (skip this step on a clean device), run the first-time installation:

```bash
sudo ./bodyos_sdk_install.sh
```

To use a custom deployment path for the first installation:

```bash
sudo ./bodyos_sdk_install.sh --root /usr/local/bodyos
```

No third-party demo is deployed by default. Deploy optional demos during the first installation, or append them after installing the same SDK version:

```bash
sudo ./bodyos_sdk_install.sh --list-demos
sudo ./bodyos_sdk_install.sh --demo rayneo_glasses
sudo ./bodyos_sdk_install.sh --all-demos
```

Runtime requirements: Python 3.8+, plus `python3`, `zlib1g`, `libgpiod3`, `libsystemd0`, `libssl-dev`, `libyaml-0-2`, `bluez`, `systemd`, `udev`, `tar`, and `coreutils`. See the [SDK Deployment Guide](../api/Packaging.en.md) for details.

## Verify the Installation

```bash
bodyos-daemon --version
systemctl status bodyos-daemon.service
ls -la /opt/bodyos/current
python3 -c "from bodyos import BodyClient; print(BodyClient)"
```

Confirm that `bodyos-daemon --version` includes `BodyOS Daemon v2.0.0` and that `/opt/bodyos/current` points to `/opt/bodyos/v2.0.0`. If the RayNeo demo was deployed, check `systemctl status rayneo-glasses-demo.service`.

## Uninstall

```bash
sudo ./bodyos_sdk_upgrade.sh --uninstall --yes
```

Uninstall removes `/etc/bodyos` by default; add `--keep-config` to preserve configuration. Upgrade and rollback commands will be added when subsequent versions are released. See the [SDK Deployment Guide](../api/Packaging.en.md) for current details.

## Continue Reading

- [SDK Deployment Guide](../api/Packaging.en.md)
- [Hardware: B-core Pi 1](../product/b-core-pi-1.md)
- [SDK Developer Guide](../api/README.en.md)
- [Python API](../api/Python_API_Reference.en.md)
- [Official Examples](../api/Examples_Guide.en.md)
