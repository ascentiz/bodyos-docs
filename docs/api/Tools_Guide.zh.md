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

用于查看机器人硬件状态、BLE 报警和通信质量。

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