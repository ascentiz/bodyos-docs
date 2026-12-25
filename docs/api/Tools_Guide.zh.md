# BodyOS 小工具使用指南

本文档介绍常用的系统网络和硬件监控工具。

## CM5 系统信息

运行 `bodyos-system-info.sh`，以英文只读查看 CPU、RTC、内存、SD 卡/eMMC、PMIC、网卡、
USB 和风扇信息，温度以摄氏度显示。序列号、厂家 ID、温度和转速等取决于硬件、内核和固件是否提供；
`vcgencmd`、`ip`、`iw`、`nmcli`、`lsusb`、`hwclock`、`timedatectl` 为可选工具，缺失或读取失败会显示提示。
部分信息可能需要相应的设备访问权限。MMC 的厂家通常只显示 manfid 编号，
USB 拓扑不能保证与外壳上的物理接口一一对应。

```bash
sudo /opt/bodyos/current/bin/bodyos-system-info.sh
```

不带参数时显示全部信息。可组合 `--cpu`、`--rtc`、`--memory`、`--storage`、
`--pmic`、`--network`、`--usb`、`--fan` 选择分类；`--all` 显示全部，
`--help` 显示帮助。例如：

```bash
sudo /opt/bodyos/current/bin/bodyos-system-info.sh --cpu --memory
```

## Wi-Fi 模式切换

脚本：`switch-wifi-mode.sh`

用于在 CM5 的热点模式和无线网络客户端模式之间切换。

切换到热点模式：

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh ap
```

设置热点名称的后缀并切换到热点模式（例如得到 `CM5-BOS-001`）：

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh ap "001"
```

SSID 的 `CM5-BOS-` 前缀保持不变，后缀须为 1–24 字节且不能包含换行。名称保存到热点配置中，重启后继续使用。无参数执行 `ap` 时，如果已有名称不以 `CM5-BOS` 开头，则恢复为 `CM5-BOS-000`；否则保留已有名称。修改正在运行的热点会暂时断开客户端。

连接指定无线网络：

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh sta "SSID" "PASSWORD"
```

复用已保存的无线网络配置：

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh sta
# 或
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh connect
```

首次切换到 STA 模式且没有已保存配置时，脚本会交互提示输入 SSID 和密码：

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh sta
```

也可直接在命令行中创建：

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh sta "SSID" "PASSWORD"
```

查看当前连接状态：

```bash
/opt/bodyos/current/bin/switch-wifi-mode.sh status
```

查看完整帮助：

```bash
/opt/bodyos/current/bin/switch-wifi-mode.sh --help
```

清除已保存的 STA 网络名称和密码：

```bash
sudo /opt/bodyos/current/bin/switch-wifi-mode.sh clear-sta
```

清除后会确保热点配置可用并切回热点模式，同时保持热点配置在重启后可自连。

常用说明：
nmcli -f GENERAL.STATE,GENERAL.REASON,GENERAL.CONNECTION,IP4.ADDRESS device show wlan0
- 热点配置名称为 `CM5-Hotspot`，与可修改的 SSID 不同。
- 客户端模式会保存为 `CM5-STA`。
- `sta "SSID"` 会复用已保存的密码；密码不匹配时请重新传入新密码。
- `sta "SSID" ""` 可配置开放无线网络。
- 日志保存在 `/tmp/switch-wifi-mode.log`。
- 网络切换需要 `sudo` 权限，并依赖 NetworkManager 和 `nmcli`。
- 已处于热点模式时，脚本会检查网卡已连接且具有 `10.42.0.*` IPv4 地址；
  如果连接仍在建立或验证失败，会返回错误，可在连接稳定后重试。

## 健康监控

程序：`body_health_monitor`

用于查看机器人硬件状态、BLE 报警和通信质量（IPC、推流及 Driver/Barometer/IMU/BLE/BMS/Leg 各传感器模块上报速率/间隔/抖动/数据年龄）。

打印一次快照并退出：

```bash
body_health_monitor
```

持续监控指定秒数：

```bash
body_health_monitor -t 10
```

查看帮助：

```bash
body_health_monitor --help
```

监控面板包含：

- 电机状态及故障
- BLE 报警状态
- AZ 设备系统信息（BMS 温度、电机温度、气压）
- CM5 主机 CPU 核心温度
- IPC 请求、超时和往返延迟
- 推流丢包率、帧间隔及抖动
- 链路连接状态

持续监控模式支持掉线提示、自动恢复提示以及 `Ctrl+C` 退出。

## 传感器实时监控客户端

脚本：`sensor_monitor_client.py`

用于连接 CM5 上的 `sensor_monitor_server`（默认端口 5003），实时绘制或打印传感器推流数据。
客户端解析 `sensor_monitor_server` 转发的二进制 `AllSensors` 数据流，支持 TCP 断开后每秒自动重连。

查看帮助：

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py --help
```

基本用法（默认连接 `10.42.0.1:5003`）：

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py
# 或显式指定服务器 IP 和端口
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 192.168.10.1 5003
```

GUI 曲线模式（需要 `pip install pyqtgraph PyQt5 numpy`）：

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003
```

多参数模式最多显示最近 30 秒数据（时间轴随数据展开，满 30 秒后滚动），按物理量分区：IMU 姿态、电机转速、电机角度、
电机电流、BMS 电压/电流，以及温度（电机 0/1、气压计、BMS 环境合并在一张图）。
其中电机角度和电机电流面板的 Y 轴自动缩放，其余面板使用固定量程。使用 `--rate` 指定期望的推流频率，默认 `100`（Hz）：

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --rate 100
```

单参数模式适合全屏观察某一参数的细微趋势。X 轴最多显示最近 120 秒（2 分钟）窗口，
时间轴随数据展开，数据满 120 秒后自动清空重新开始；Y 轴按当前数据范围自动缩放，便于观察细节：

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --param yaw
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --param mang
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --param mcurr
```

可用的 `--param` 参数：

| 参数 | 说明 |
| --- | --- |
| `yaw` / `pitch` / `roll` | IMU 姿态角 |
| `m0` / `m1` | 电机 0 / 电机 1 转速 |
| `m0ang` / `m1ang` / `mang` | 单个电机角度 / 两个电机角度同屏对比 |
| `m0curr` / `m1curr` / `mcurr` | 单个电机电流 / 两个电机电流同屏对比 |
| `press` | 气压 |
| `btemp` | 气压计温度 |
| `bvolt` / `bcurr` | BMS 电压 / 电流 |
| `etemp` | BMS 环境温度 |

纯终端模式（无 GUI 环境或只需要文本面板时使用），每秒刷新一次完整传感器面板（包含 IMU、气压计、电机、BMS 和 BLE 信息）：

```bash
python3 /opt/bodyos/current/bin/sensor_monitor_client.py 10.42.0.1 5003 --no-gui
```

常用说明：

- 运行客户端的主机需要安装 Python 3 和 `numpy`；GUI 模式还需要 `pyqtgraph` 和 `PyQt5`。
- 当 GUI 依赖不完整导致启动失败时，客户端会提示并自动回退到终端面板模式。
- 默认连接地址是 CM5 热点地址 `10.42.0.1:5003`；通过有线网络访问时改用 CM5 有线地址（如 `192.168.10.1`）。
- `--param` 仅用于 GUI 模式，`--no-gui` 终端模式下忽略；传入未知参数时程序会列出可用选项并退出。
- 服务端由 `sensor-monitor-server.service` 提供，默认随系统运行；服务端绑定地址和端口可在 `/etc/bodyos/sensor-monitor.conf` 中配置。
- TCP 连接断开后客户端每秒自动重连；按 `Ctrl+C` 退出。

## 离线 CSV 数据分析 GUI

脚本：`csv_plot_client.py`

用于离线分析 `sensor_read_record` 录制的 CSV 数据（支持 `.csv` 和 `.csv.gz`），不连接设备或 daemon。
需要 Python 3、`numpy`、`PyQt5` 和 `pyqtgraph`，并需要可用的图形桌面或 X11 转发：

```bash
pip install numpy PyQt5 pyqtgraph
```

查看帮助：

```bash
python3 /opt/bodyos/current/bin/csv_plot_client.py --help
```

基本用法（不传文件时打开文件选择框）：

```bash
python3 /opt/bodyos/current/bin/csv_plot_client.py
# 或直接指定 CSV / CSV.GZ 文件
python3 /opt/bodyos/current/bin/csv_plot_client.py record.csv
python3 /opt/bodyos/current/bin/csv_plot_client.py record.csv.gz
```

启动时预选字段（`--column` 为主字段，`--compare` 为对照字段，最多同时显示 2 项）：

```bash
python3 /opt/bodyos/current/bin/csv_plot_client.py record.csv --column imu_yaw --compare m0_spd
python3 /opt/bodyos/current/bin/csv_plot_client.py record.csv.gz --column baro_press --compare bms_v
```

界面功能：

- 左侧可按字段名搜索（如 `m0_`、`imu_`、`bms_`）并勾选 1~2 个字段；勾选第 3 项时自动取消最早的一项。
- 曲线颜色按传感器/电机分组固定：同一电机或同一传感器的字段同色；两项同组时第二项用虚线区分。
- 两项数值量级/区间差异较大时自动使用左右双 Y 轴；左侧下拉框可切换“自动 / 单 Y 轴 / 强制双 Y 轴”。
- 鼠标滚轮缩放、左键拖拽平移、双击或点击“重置视图 (Auto Range)”恢复默认视图。
- 左侧统计显示所选字段的样本数、最小、最大、平均和最新值；无效值（NaN）会被忽略。
- X 轴优先使用 CSV 中的 `timestamp_us`（相对首行秒数），没有时使用行号。
- 对 `m2_ts` 默认按相对首帧的毫秒数显示，并可过滤与前后点偏差超过 200ms 的坏帧孤立跳变；同时会追加
  `m2_ts_delta_ms`、`m2_ts_delta_err_ms`、`m2_ts_drift_ms` 派生字段，便于观察调试时间戳趋势。

常用 CSV 字段示例：`imu_yaw`、`m0_spd`、`m0_ang`、`m0_curr`、`baro_press`、`bms_v`、`bms_curr`、`ble_level` 等。

说明：

- 该工具为离线 GUI 分析工具，没有终端面板回退；无图形环境时会启动失败。
- 录制文件可通过 `sensor_read_record` 生成（见 Examples Guide）。