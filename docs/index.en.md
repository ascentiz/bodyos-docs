# BodyOS Developer Documentation

This site describes the components, developer access boundaries, and SDK interfaces of the BodyOS exoskeleton development system. The system consists of four parts: Exo Belt, B-core Pi 1, BodyOS SDK, and the encapsulated Exoskeleton Unit.

!!! warning "Safety Notice"
    Before running any control example, verify the device status, communication link, and emergency-stop measures. Only personnel familiar with the device may operate it under an approved procedure. `direct_motor_control` sends commands directly to the motors and must be used with particular caution.

## Documentation Map

### [System Components and Development Boundaries](product/overview.md)

Start with the relationships among the four system components and the mechanical, hardware, and software boundaries available to developers. The internal hardware and drivers of the Exoskeleton Unit are encapsulated. Developers use the BodyOS SDK/API on B-core Pi 1 to obtain data and send control requests.

### [Mechanical Structure: Exo Belt](product/exo-belt.md)

Review the documentation framework for the mechanical structure, assembly, and fitting of Exo Belt. Dimensions, materials, loads, and assembly procedures will be added after confirmation by the responsible teams.

### [Hardware: B-core Pi 1](product/b-core-pi-1.md)

Review the system role and development workflow of B-core Pi 1, together with the documentation framework for its hardware architecture, power supply, connections, and board interfaces.

### [Installation](installation/index.md)

Download an official BodyOS SDK package and review its version, supported platform, file size, SHA-256 checksum, and installation instructions.

### BodyOS SDK

- [BodyOS SDK source repository](https://github.com/ascentiz/bodyos-sdk): public headers, C++/Python examples, install scripts, and Release packages.
- [SDK Developer Guide](api/README.en.md): Learn the `bodyos-daemon + dual client socket` architecture, core capabilities, deployment, quick integration, and troubleshooting guidance.
- **API Reference**
    - [C++ API](api/C++_API_Reference.en.md): Review the lifecycle, control, sensor, configuration, BLE, alarm, and recording interfaces of `BodyClient`.
    - [Python API](api/Python_API_Reference.en.md): Review the Python client's work modes, control, sensor, configuration, BLE, alarm, and recording interfaces.
- [Integration Libraries (Planned)](api/integration-libraries.md): Future libraries and adapters for integrating third-party sensors and external devices.
- [Tools Guide](api/Tools_Guide.en.md): Learn about the CM5 system information, Wi-Fi mode switching, health monitor, sensor monitor client, and offline CSV data analysis tools.

### [Official Examples](api/Examples_Guide.en.md)

Explore five official examples, each available in C++ and Python; the example sources are in [examples/cpp](https://github.com/ascentiz/bodyos-sdk/tree/main/examples/cpp) and [examples/python](https://github.com/ascentiz/bodyos-sdk/tree/main/examples/python):

- `sensor_read_record`: sensor reading and asynchronous recording
- `body_assist_control`: BLE assist-mode control
- `body_expert_control`: expert parameter adjustment
- `body_boost_control`: BLE Boost-mode control
- `direct_motor_control`: direct low-level motor control

## Recommended Reading Order

1. Read [System Components and Development Boundaries](product/overview.md) to understand the accessible scope.
2. Review the [Exo Belt](product/exo-belt.md) and [B-core Pi 1](product/b-core-pi-1.md) framework pages as needed.
3. Go to [Installation](installation/index.en.md) to download and verify the SDK package for your platform.
4. Read the [SDK Developer Guide](api/README.en.md) to understand the runtime architecture and complete deployment.
5. Under **API Reference**, choose the [C++ API](api/C++_API_Reference.en.md) or [Python API](api/Python_API_Reference.md) for your project language.
6. When integrating third-party sensors or devices, check the delivery status under [Integration Libraries](api/integration-libraries.md).
7. For system information, network switching, monitoring, or data analysis tools, see the [Tools Guide](api/Tools_Guide.en.md).
8. Finish with the [Official Examples](api/Examples_Guide.en.md) to build your first working program.

## Current Documentation Scope

The formal technical content for BodyOS SDK is based on five Chinese Markdown documents supplied by the development team. The Exo Belt and B-core Pi 1 pages currently publish only the confirmed system positioning and documentation framework. Unknown mechanical parameters, hardware specifications, pin definitions, and connection methods are marked as pending confirmation and are not inferred from legacy materials.
