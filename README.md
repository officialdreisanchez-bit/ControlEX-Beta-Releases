# ControlEX

A Windows utility for configuring and monitoring game controllers, built for the DualSense.

> **Status:** version 1.5.0-r6-beta is a test build. It is unsigned, so Windows SmartScreen may warn you.

## Features

- DualSense over USB and Bluetooth
- Live input monitor and controller diagnostics
- Adaptive triggers, lighting and haptics
- Button remapping and profiles
- Automatic game profiles
- Virtual DualSense, Xbox 360 and DualShock 4 output through VIIPER
- Driver Manager for setup, repair and tests

DualSense Edge, DualShock 4 and Xbox (XInput) controller support still needs hardware testing. Features vary by controller.

## Requirements

- Windows 64-bit with .NET Framework 4.8
- Internet access to download missing components
- Administrator approval to install the USBIP driver (virtual controllers only)

## Install

1. Download the ZIP from **Releases** and extract it.
2. Run `ControlEX-Setup.exe`.
3. Restart Windows if asked.
4. Connect your controller and open **Driver Manager** to test the virtual outputs.

## Build from source

Run `Source\Build.ps1` on Windows with Visual Studio 2022 Build Tools. The output goes to `Source\build`.

## License

ControlEX is licensed under [GPL-3.0-or-later](LICENSE.txt). See also [third-party notices](ThirdParty.txt) and [legal documents](LEGAL.txt) (draft).

ControlEX is independent and is not affiliated with or endorsed by Sony Interactive Entertainment, Microsoft or Valve. All trademarks belong to their owners.
