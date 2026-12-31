# Hardware: B-core Pi 1

B-core Pi 1 is the computing and control entry point for BodyOS. It combines a Raspberry Pi Compute Module 5 (CM5) core module with a BodyOS power and interface baseboard. Developers deploy applications on B-core Pi 1, use BodyOS SDK/API to obtain data from the Exoskeleton Unit and send control requests, and can connect external devices through the onboard network, USB, CAN FD, and RS-485 interfaces.

!!! info "Document Scope"
    This page is based on BodyOS SDK v2.0.0 and the BodyOS factory hardware configuration and test documentation. Input voltage ranges, connector polarity, mechanical dimensions, environmental ratings, and other items not listed here remain subject to the corresponding schematic, board markings, and factory documentation.

## Role in the System

B-core Pi 1 sits between the developer application and the encapsulated Exoskeleton Unit:

```text
Developer application (B-core Pi 1)
        ↕
BodyOS SDK / Public API
        ↕
Exoskeleton Unit (encapsulated)
```

Developers do not directly access the internal drivers of the Exoskeleton Unit. All data reading and control operations must use the published BodyOS SDK/API.

## Hardware Specifications

| Item | Description |
| --- | --- |
| Compute core | Raspberry Pi Compute Module 5 (CM5); see the [official datasheet](https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf) |
| Board assembly | CM5 core module + BodyOS power and interface baseboard |
| System architecture | Linux arm64 |
| OS and kernel | BodyOS Linux arm64 image with a real-time kernel |
| Storage | Micro SD; capacity depends on the CM5 module and factory image |
| Product identity | The device provides a factory identity; model, serial number, and hardware revision are given on the device label and factory documentation |

## Power, Startup, and Cooling

- The power baseboard accepts an adapter input and an AZ power input. Consult the corresponding schematic or factory documentation for input voltage, adapter specifications, connectors, and polarity; do not infer these values or make custom connections.
- After power is applied, press the power button to start the system; onboard light/sound and haptic cues indicate normal startup.
- Before shutting down, run `sudo poweroff` and wait for the system to shut down completely before removing power. Long-pressing the power button or power cycling is also supported. Frequent abrupt power removal increases the risk of filesystem corruption.
- The cooling fan is controlled automatically by the kernel based on CPU temperature and is enabled by factory configuration.

## Network, Debug, and External Interfaces

- **Wi-Fi**: Supports AP hotspot and STA client modes, switchable with `switch-wifi-mode.sh`. The default SSID, device address, and initial login credentials are provided in the device factory documentation; change the default password after the first login.
- **Ethernet**: Provides two Ethernet ports with DHCP and static-address fallback when no usable gateway is available. See the [Tools Guide](../api/Tools_Guide.md) for network configuration details.
- **Bluetooth**: Managed by BlueZ; use the SDK Bluetooth tool to inspect the adapter and scan, pair, or connect devices.
- **Display, USB, and storage**: The CM5 provides Micro HDMI, two USB 3.0 Type-C ports, one USB 2.0 magnetic interface, a Micro SD slot, and a fan connector.
- **RTC**: Provides a real-time clock and backup battery interface. Confirm that system time has synchronized through NTP before writing the RTC with standard Linux commands.

## Expansion and Onboard I/O

B-core Pi 1 provides CAN FD, RS-485, Ethernet, Wi-Fi, Bluetooth, and USB interfaces for connecting the Exoskeleton Unit, supported external devices, and debugging tools. It also integrates onboard human-machine components including power/operation buttons, a buzzer, status LEDs, and a haptic motor.

Internal channel and pin mappings for CAN FD/RS-485, connector definitions, termination resistors, module configuration, and GPIO assignments, component models, and calibration parameters for onboard peripherals are hardware-integration and production details and are not published in this public documentation. External wiring and low-level debugging must follow the corresponding hardware interface documentation and factory materials; application development must use the BodyOS SDK/API.

## Software Environment and System Layout

B-core Pi 1 runs a BodyOS Linux arm64 real-time image and uses `bodyos-daemon` as the low-level hardware access entry point. The daemon starts automatically under systemd, while applications communicate with it through Unix Domain Sockets under `/run/bodyos/`. The SDK uses `/opt/bodyos/current` for the active version, configuration lives under `/etc/bodyos/`, and logs are under `/var/log/bodyos/`.

The image provides network management, sensor-data forwarding, and real-time scheduling support; optional third-party demo services are deployed only when explicitly selected. The active hardware profile can be selected through `/etc/bodyos/daemon.conf`; restart `bodyos-daemon` after changing it. See the [SDK Deployment Guide](../api/Packaging.md) and [Tools Guide](../api/Tools_Guide.md) for configuration and tool details.

## Safety and Encapsulation Boundaries

- Use only the power inputs, connectors, and board interfaces explicitly opened by the documentation; do not perform custom wiring, modifications, or powered debugging on internal interfaces.
- Do not use unpublished interfaces to bypass BodyOS SDK/API and control the Exoskeleton Unit.
- While the daemon is running it exclusively owns the low-level buses and human-machine peripherals; stop `bodyos-daemon` before running hardware test tools and follow the corresponding tool instructions.
- Follow the operating sequences in the device documentation and factory materials before writing the RTC, changing hardware configuration, or removing power.
- The internal hardware, drivers, and firmware of the Exoskeleton Unit are outside the B-core Pi 1 user-development scope.

## Related Pages

- [System Components and Development Boundaries](overview.md)
- [Mechanical Structure: Exo Belt](exo-belt.md)
- [Installation](../installation/index.md)
- [SDK Deployment Guide](../api/Packaging.md)
- [SDK Developer Guide](../api/README.md)
- [Tools Guide](../api/Tools_Guide.md)
- [Official Examples](../api/Examples_Guide.md)
