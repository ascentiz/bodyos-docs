# Installation

本页提供 BodyOS SDK 官方发布包的下载、校验、首次安装和卸载说明。

## SDK 仓库与下载

- SDK 源码仓库：[ascentiz/bodyos-sdk](https://github.com/ascentiz/bodyos-sdk)（公开头文件、C++/Python 示例、安装脚本）
- SDK 发布包下载：[GitHub Releases](https://github.com/ascentiz/bodyos-sdk/releases)
- 当前版本发布页：[BodyOS SDK v2.0.0](https://github.com/ascentiz/bodyos-sdk/releases/tag/v2.0.0)

!!! info "当前版本"
    `v2.0.0` 是 BodyOS SDK 首个公开发布版本，面向 Linux arm64 / Raspberry Pi CM5（B-core Pi 1）。

## SDK 下载

| 版本 | 适用平台 | 软件包 | 大小 | SHA-256 |
| --- | --- | --- | --- | --- |
| v2.0.0 | Linux arm64 / CM5 | [bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz](https://github.com/ascentiz/bodyos-sdk/releases/download/v2.0.0/bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz) | 1.27 MiB（1,331,720 字节） | `e1d77d89128897f903e009dae044e35702bf513bca14094160799db9111cca34` |

SHA-256 校验文件：[bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz.sha256](https://github.com/ascentiz/bodyos-sdk/releases/download/v2.0.0/bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz.sha256)

## 下载后校验

```bash
sha256sum -c bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz.sha256
```

输出 `bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz: OK` 表示校验通过。若校验失败，请勿解压或安装。

## 首次安装

在 CM5 上解压并检查运行依赖：

```bash
tar xzf bodyos-sdk-v2.0.0-0xd4f1736e.tar.gz
cd bodyos-sdk-2.0.0
sudo ./check_bodyos_dependencies.sh
```

!!! warning "出厂已预装旧版 v2.0.0 的设备"
    设备出厂时已自带旧版 `v2.0.0`。安装脚本不会覆盖已有安装或 `/opt/bodyos/v2.0.0` 目录，直接执行 `bodyos_sdk_install.sh` 会被拒绝。请先卸载出厂旧版本，再执行首次安装：

    ```bash
    sudo ./bodyos_sdk_upgrade.sh --uninstall --yes
    ```

    卸载默认会删除 `/etc/bodyos`；如需保留自定义配置，请先备份，或在卸载时添加 `--keep-config`。

确认旧版本已卸载（全新设备可跳过卸载），然后执行首次安装：

```bash
sudo ./bodyos_sdk_install.sh
```

首次安装可指定自定义部署路径：

```bash
sudo ./bodyos_sdk_install.sh --root /usr/local/bodyos
```

默认不部署任何第三方 Demo。需要时可在首次安装时选择，或在同版本已安装后追加：

```bash
sudo ./bodyos_sdk_install.sh --list-demos
sudo ./bodyos_sdk_install.sh --demo rayneo_glasses
sudo ./bodyos_sdk_install.sh --all-demos
```

运行依赖：Python 3.8+，以及 `python3`、`zlib1g`、`libgpiod3`、`libsystemd0`、`libssl-dev`、`libyaml-0-2`、`bluez`、`systemd`、`udev`、`tar`、`coreutils`。完整说明见 [SDK 部署指南](../api/Packaging.zh.md)。

## 安装后验证

```bash
bodyos-daemon --version
systemctl status bodyos-daemon.service
ls -la /opt/bodyos/current
python3 -c "from bodyos import BodyClient; print(BodyClient)"
```

确认 `bodyos-daemon --version` 输出包含 `BodyOS Daemon v2.0.0`，`/opt/bodyos/current` 指向 `/opt/bodyos/v2.0.0`。若部署了 RayNeo Demo，可检查 `systemctl status rayneo-glasses-demo.service`。

## 卸载

```bash
sudo ./bodyos_sdk_upgrade.sh --uninstall --yes
```

默认卸载会删除 `/etc/bodyos`；需要保留配置时添加 `--keep-config`。升级与回滚命令将在后续版本发布时补充，当前详细用法见 [SDK 部署指南](../api/Packaging.zh.md)。

## 继续阅读

- [SDK 部署指南](../api/Packaging.zh.md)
- [硬件：B-core Pi 1](../product/b-core-pi-1.md)
- [SDK 开发者手册](../api/README.zh.md)
- [Python API](../api/Python_API_Reference.zh.md)
- [官方示例](../api/Examples_Guide.zh.md)
