# BodyOS SDK 部署指南

## 目录布局
```text
/opt/bodyos/
├── v2.0.0/
├── v2.1.0/
└── current -> v2.1.0 ← systemd 只认 current

/etc/bodyos/daemon.conf ← 用户配置（升级不动）
/var/log/bodyos/ ← 日志（升级不动）
/run/bodyos/ ← 运行时（升级不动）
```

## 系统依赖检查

在整个 SD 卡镜像上部署或升级后，可运行：

```bash
sudo ./check_bodyos_dependencies.sh
```

如果已安装的运行依赖和权限都正常，脚本只需确认并输出：

```text
[OK] All BodyOS runtime dependencies are installed.
```

脚本会检查以下内容，并只列出缺失项：

- `python3`、`systemd`、`udev`、`tar`、`stty`、动态链接缓存
- Debian 包：`python3`、`zlib1g`、`libgpiod3`、`libsystemd0`、`libyaml-0-2`、`bluez`、`systemd`、`udev`、`tar`、`coreutils`
- 运行库：`libgpiod.so*`、`libsystemd.so*`、`libyaml-0.so*`、`libz.so*`
- 用户和组：`bodyos`、`dialout`、`spi`、`gpio`
- `/dev/ttyAMA*` 串口设备和蓝牙子系统

发现缺失的 Debian 包时，脚本会直接输出对应的 `apt install` 命令。

## 首次安装

SDK 包名末尾的 `0x` 加 8 位十六进制为 tar.gz 文件的 Adler-32 校验值：

```bash
tar xzf bodyos-sdk-v2.0.0-0x1a2b3c4d.tar.gz
cd bodyos-sdk-2.0.0
sudo ./bodyos_sdk_install.sh
```
自定义部署路径：

```bash
sudo ./bodyos_sdk_install.sh --root /usr/local/bodyos
```

`/etc/bodyos/daemon.conf` 的 `BODYOS_HW_VERSION` 选择 SDK 中
`current/systemd/hardware/` 下的 YAML 文件，默认为 `hw-2026-11-13.yaml`；
评估板可改为 `hw-evalulation.yaml`。修改后重启 `bodyos-daemon`。
这些硬件配置随 SDK 版本更新和回滚；如需修改请维护相应 SDK 配置文件。

首次安装会启用有线网络服务（`--no-systemd` 除外），不会部署 netplan 配置。
可用 `--dry-run` 预览。升级时需指定 `--update-network-service` 才会更新网络服务。

服务使用已有的 `eth0-dhcp` 和 `eth0-static`（`192.168.10.1/24`），
优先 DHCP，失败时切换静态地址。同名连接需在 `/etc/default/bodyos-smart-network`
中设置 `DHCP_CONNECTION_UUID` 或 `STATIC_CONNECTION_UUID`，然后重启
`bodyos-smart-network.service`（可能短暂断网）。日志位于 `/tmp/smart-network.log`。

安装脚本不会覆盖已有安装或残留服务。已有部署请使用升级脚本；需要重装时，
先卸载（默认删除配置、保留用户），再执行安装。
升级脚本目前仅支持默认部署路径的升级；自定义路径支持下面的卸载命令。
daemon 启动后会等待最多约 30 秒，检查控制 IPC 应答和推流 socket 连接；
这不代表硬件链路或传感器数据正常。启动或就绪检查失败时，安装文件和
`current` 保留以供排查，请查看 `journalctl -u bodyos-daemon -n 50 --no-pager`。

## 第三方 Demo（可选）

SDK 包中的 `3rd-party-demo/<demo>/` 是可选组件，**默认不部署**。安装和升级脚本使用同一套参数：

- `--list-demos`：列出当前 SDK 包中可选的 Demo 名称并退出
- `--demo <name>`：部署指定 Demo，可重复指定多个
- `--all-demos`：部署包内全部 Demo
- `--demo all`：等价于 `--all-demos`

```bash
# 安装：默认不部署任何 Demo
sudo ./bodyos_sdk_install.sh

# 安装：部署指定 Demo，可重复选择多个
sudo ./bodyos_sdk_install.sh --demo rayneo_glasses
sudo ./bodyos_sdk_install.sh --demo rayneo_glasses --demo <other_demo>

# 安装：部署全部 Demo
sudo ./bodyos_sdk_install.sh --all-demos

# 升级：默认不部署任何 Demo；需要时显式选择
sudo ./bodyos_sdk_upgrade.sh bodyos-sdk-v2.1.0-0x1a2b3c4d.tar.gz --demo rayneo_glasses
sudo ./bodyos_sdk_upgrade.sh bodyos-sdk-v2.1.0-0x1a2b3c4d.tar.gz --all-demos
sudo ./bodyos_sdk_upgrade.sh bodyos-sdk-v2.1.0-0x1a2b3c4d.tar.gz --list-demos

# 已安装同版本 SDK 后追加 Demo（不会重装核心组件，只需解压对应版本的 SDK 包）
sudo ./bodyos_sdk_install.sh --demo rayneo_glasses
sudo ./bodyos_sdk_install.sh --all-demos
```

每个 Demo 按与 SDK 相同的目录结构打包（如 `bin/`、`systemd/`）。被选中时，脚本会把该 Demo 的文件部署到当前版本目录，并把其 `systemd/*.service` 部署、启用并重启；未选择的 Demo 不会进入当前版本目录，升级时也不会保留其服务。新增 Demo 只需按相同约定加入 `3rd-party-demo/<demo>/` 并打包，无需修改通用安装/升级逻辑。

已安装同一版本 SDK 时，再次运行 `bodyos_sdk_install.sh` 并指定 `--demo` / `--all-demos` 会进入**追加安装 Demo**模式：只向当前版本目录增加所选 Demo 的二进制与 systemd unit，并启用/重启对应服务，不修改核心 SDK、不重装 Python SDK 或 `bodyos-daemon`。如果安装的是其他版本 SDK，请使用 `bodyos_sdk_upgrade.sh` 升级并选择 Demo。

## 升级
```bash
sudo ./bodyos_sdk_upgrade.sh bodyos-sdk-v2.1.0-0x1a2b3c4d.tar.gz
```
升级脚本会从包名解析 Adler-32 并校验 tar.gz 文件，校验失败或包名缺少校验值时拒绝升级。
自动完成：解压 → 编译 Python SDK → 对比 systemd → 停止旧服务和残留进程 → 原子切换 symlink → 重启 → 失败回滚 → 清理旧版本。
升级会为 `systemctl stop` 设置超时，并在切换前扫描部署目录、`bodyos-daemon`、`sensor_monitor_server`
及旧服务 `MainPID`，先 `SIGTERM`、超时后 `SIGKILL`，确保旧进程不再占用串口/CAN；`bodyos-smart-network`
默认保留运行，仅在使用 `--update-network-service` 时停止并更新。
升级还会停用并删除新版本已不再提供的 BodyOS 服务（按 `/etc/systemd/system` 下单元的 `ExecStart`
是否指向部署目录识别），删除时同样处理停止超时和残留进程。

## 回滚
```bash
sudo ./bodyos_sdk_upgrade.sh --rollback             # 回上一版本
sudo ./bodyos_sdk_upgrade.sh --rollback-to v2.0.0   # 回指定版本
sudo ./bodyos_sdk_upgrade.sh --list                 # 查看已安装
```

## 卸载
默认删除 `/etc/bodyos/` 用户配置，保留 `bodyos` 用户；日志默认删除，可用
`--keep-logs` 保留，配置可用 `--keep-config` 保留。
`/etc/default/bodyos-smart-network` 中的连接 UUID 配置不会被删除。
卸载会停用并删除 `/etc/systemd/system` 下所有 BodyOS 服务：除已知服务名外，还会按 `ExecStart`
指向部署目录或名字匹配 `bodyos-*.service` 扫描，清理旧版本安装过、新版本已移除的残留服务，
并清理 `*.wants`/`*.requires` 下的自启软链（含单元文件已丢失的悬空软链）。
`systemctl stop` 设有超时保护；卸载还会按部署目录、`bodyos-daemon`、`sensor_monitor_server`、
`bodyos-smart-network.sh` 以及服务 `MainPID` 扫描残留进程，先发送 `SIGTERM`，等待超时后发送
`SIGKILL`，确认没有 BodyOS 进程运行后才删除部署文件。

```bash
# 完全卸载（交互确认）
sudo ./bodyos_sdk_upgrade.sh --uninstall

# 跳过确认
sudo ./bodyos_sdk_upgrade.sh --uninstall --yes

# 只删旧版本，保留当前和配置
sudo ./bodyos_sdk_upgrade.sh --uninstall --version v2.0.0

# 预览（安全）
sudo ./bodyos_sdk_upgrade.sh --uninstall --dry-run

# 卸载但保留配置
sudo ./bodyos_sdk_upgrade.sh --uninstall --keep-config

# 同时删除 bodyos 用户（仅在用户没有运行中的进程时删除）
sudo ./bodyos_sdk_upgrade.sh --uninstall --purge-user

# 自定义根目录安装的卸载（--root 放在子命令前）
sudo ./bodyos_sdk_upgrade.sh --root /usr/local/bodyos --uninstall
```

## 常见问题
### Q: 升级后 Python 报 bad magic number？
升级脚本会自动用目标机 python3 重新编译 .pyc。如仍报错，检查 python3 是否可用。

### Q: 如何看当前运行的 git hash？
bodyos-daemon --version 会打印 version、git hash、build time。

### Q: 可以同时跑两个版本吗？
不行，systemd 只启动 current。但旧版本目录保留，回滚只切软链。

### Q: 旧版本会一直占空间吗？
升级脚本保留 2 个版本（当前 + 上一个），更旧的自动清理。