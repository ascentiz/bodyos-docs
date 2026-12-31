# 硬件：B-core Pi 1

B-core Pi 1 是 BodyOS 的计算与控制入口，由 Raspberry Pi Compute Module 5（CM5）核心板和 BodyOS 电源/接口底板组成。开发者在 B-core Pi 1 上部署应用，通过 BodyOS SDK/API 获取 Exoskeleton Unit 数据、下发控制请求，并可通过板载网络、USB、CAN FD、RS-485 等接口连接外部设备。

!!! info "文档依据"
    本文根据 BodyOS SDK v2.0.0、BodyOS 出厂硬件配置和测试说明整理。输入电压范围、连接器极性、机械尺寸与环境等级等未列项目，仍需以对应版本的原理图、实物丝印和出厂资料为准。

## 在系统中的作用

B-core Pi 1 位于开发者应用与封装的 Exoskeleton Unit 之间：

```text
开发者应用（B-core Pi 1）
        ↕
BodyOS SDK / 公开 API
        ↕
Exoskeleton Unit（封装）
```

开发者不直接访问 Exoskeleton Unit 的内部驱动。数据读取和控制均应通过已发布的 BodyOS SDK/API 完成。

## 硬件规格

| 项目 | 说明 |
| --- | --- |
| 计算核心 | Raspberry Pi Compute Module 5（CM5），参见 [官方 datasheet](https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf) |
| 板卡组成 | CM5 核心板 + BodyOS 电源与接口底板 |
| 系统架构 | Linux arm64 |
| 操作系统与内核 | BodyOS Linux arm64 镜像，使用实时内核 |
| 存储 | Micro SD；具体容量取决于 CM5 模组与出厂镜像 |
| 产品标识 | 设备提供出厂身份标识；具体型号、序列号和硬件版本以设备标签及出厂资料为准 |

## 供电、开关机与散热

- 电源底板提供适配器输入和 AZ 电源输入。具体输入电压、适配器规格、连接器和极性以对应版本原理图或出厂资料为准，不应自行推断或接线。
- 接通电源后按开机按键启动；正常启动后会通过板载声光与振动提示进入运行状态。
- 关机前建议在终端执行 `sudo poweroff`，等待系统完全关闭后再断电；也可长按电源按键或上下电关机。频繁直接断电会增加文件系统损坏风险。
- 散热风扇由内核按 CPU 温度自动控制，出厂配置已启用。

## 网络、调试与外部接口

- **Wi-Fi**：支持 AP 热点和 STA 客户端模式，可通过 `switch-wifi-mode.sh` 切换。默认 SSID、设备地址和初始登录凭据以设备出厂交付资料为准，首次登录后应修改默认密码。
- **以太网**：提供两路以太网口，支持 DHCP 获取地址，并在无可用网关时回退到静态地址；具体网络配置见 [工具指南](../api/Tools_Guide.md)。
- **蓝牙**：由 BlueZ 管理，可使用 SDK 提供的蓝牙工具查询适配器、扫描、配对和连接设备。
- **显示、USB 与存储**：CM5 提供 Micro HDMI、两路 USB 3.0 Type-C、一路 USB 2.0 磁吸接口、Micro SD 和风扇接口。
- **RTC**：系统提供实时时钟及备用电池接口。写入 RTC 前必须先确认系统已通过 NTP 完成时间同步，再按标准 Linux 命令写入。

## 扩展接口与板载 I/O

B-core Pi 1 提供 CAN FD、RS-485、以太网、Wi-Fi、蓝牙、USB 等接口，用于连接 Exoskeleton Unit、受支持的外部设备及调试工具，并集成电源/操作按键、蜂鸣器、状态指示灯和振子马达等板载人机交互部件。

CAN FD/RS-485 的内部通道与引脚映射、连接器定义、终端电阻、模块配置，以及板载外设的 GPIO 分配、器件型号和标定参数属于硬件集成与产线资料，不在公开文档中提供。外部接线和底层调试应遵循对应版本的硬件接口说明和出厂资料；应用开发应使用 BodyOS SDK/API。

## 软件环境与系统布局

B-core Pi 1 运行面向 BodyOS 的 Linux arm64 实时系统，以 `bodyos-daemon` 作为底层硬件访问入口。daemon 由 systemd 自动启动，应用通过 `/run/bodyos/` 下的 Unix Domain Socket 与其通信；SDK 默认通过 `/opt/bodyos/current` 使用当前版本，配置位于 `/etc/bodyos/`，运行日志位于 `/var/log/bodyos/`。

镜像提供网络管理、传感器数据转发和实时调度支持，可选第三方 Demo 仅在显式选择时部署。硬件档案可通过 `/etc/bodyos/daemon.conf` 选择，修改后需重启 `bodyos-daemon`；具体配置与工具用法见 [SDK 部署指南](../api/Packaging.md) 和 [工具指南](../api/Tools_Guide.md)。

## 安全与封装边界

- 仅使用文档明确开放的供电、连接器和板卡接口；不得自行接线、拆改或对内部接口进行带电调试。
- 不通过未公开接口绕过 BodyOS SDK/API 控制 Exoskeleton Unit。
- daemon 运行期间会独占底层总线与人机外设；运行硬件测试工具前应先停止 `bodyos-daemon`，并遵循对应工具说明。
- 写入 RTC、修改硬件配置或断电前，应遵循设备文档与出厂资料中的操作顺序。
- Exoskeleton Unit 的内部硬件、驱动和固件不属于 B-core Pi 1 用户开发范围。

## 关联页面

- [系统组成与开发边界](overview.md)
- [机械结构：Exo Belt](exo-belt.md)
- [安装与下载](../installation/index.md)
- [SDK 部署指南](../api/Packaging.md)
- [SDK 开发者手册](../api/README.md)
- [工具指南](../api/Tools_Guide.md)
- [官方示例](../api/Examples_Guide.md)
