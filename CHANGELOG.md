# Changelog
All notable changes to the *Quanser SDK for Windows* project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).


## [Unreleased]
### Added

### Changed

### Fixed

## [26.1.5465] - 2026-12-08
### Added
- Support for the following device:
    - QArm Research

### Changed
- Serial communication protocol. A new "validate" option has been added to the Serial protocol. It allows validation of serial port parameters, such as baud rate and flow control, to be disabled for devices that do not report their capabilities correctly.
- File communication protocol. On Windows, a host name can be added to the File protocol URI to form a proper UNC path. This makes network shares accessible via the File protocol.
- Quanser Multimedia Python API. Support for getting the depth in meters from row-major greyscale images has been added.

### Fixed
- Quanser Hardware Python API. Exposed various enumerations (e.g., BufferOverflowMode, DigitalConfiguration, etc.) to the Hardware API.
- Quanser Multimedia Python API. Exposed the Video3DDistortionModel enumeration to the multimedia API.
- Quanser Image Processing Library. The image processing library in the Quanser SDK has been updated to include the proper header files as well as dependent third-party libraries.


## [26.0.5256] - 2026-05-19
### Added
- Support for the following device:
    - CubeSat CPP
- New quanser.hardware.gpio wrapper around the Quanser HIL API to make porting pre-existing code using Rpi.GPIO or PyPi gpio library easier.
- New quanser.communications.i2cpy wrapper around the Quanser Stream API to make porting pre-existing code using PyPi i2cpy library easier.
- New quanser.communications.spidev wrapper around the Quanser Stream API to make porting pre-existing code using PyPi SpiDev library easier.
- New I2C integer property for the I2C protocol, STREAM_PROPERTY_ADDRESS, that allows the slave I2C address to be changed after opening the URI.

### Changed
- Most SPI drivers were enhanced to allow baud rate and word length to be changed via stream properties to make it easier to control multiple devices using a single stream.

### Fixed


## [26.0.5144] - 2026-01-21
### Added
- Support for the following device:
    - Quanser Mechatronic Sensors Trainer 

### Changed
- If using Quanser SDK with QLabs 2.24, you must install QLabs before installing Quanser SDK.

### Fixed


## [25.1.5062] - 2025-11-01
### Added
- Support for the following device:
    - Quanser Mechatronic Actuators Trainer 

### Changed

### Fixed


## [25.0.4981] - 2025-08-12
### Added

### Changed

### Fixed
- In the Quanser Devices Python API, restored importing the sys library


## [25.0.4925] - 2025-06-17
### Added
- In the Quanser Devices Python API, added Keyboard classes

### Changed

### Fixed
- Support for Quanser Qube-Servo 3


## [24.1.4682] - 2024-10-17
### Added
- Support for the following device:
    - National Instruments PCIe-6320

### Changed

### Fixed


## [24.0.4498] - 2024-04-16
### Added
- Support for the following device:
    - Quanser QArm Mini 

### Changed
- The Quanser Qube-Servo 3 board has updated default board specific options values for deadband_compensation, min_diode_compensation, and max_diode_compensation to better linearize the dynamic response of the device.

### Fixed


## [4.3.4459] - 2024-03-11
### Added
- Initial release of *Quanser SDK for Windows*
- Support for the following devices and data acquisition cards:
    - Quanser Qube-Servo 3
    - Quanser QUBE Servo 2 - USB
    - Quanser Aero 2
    - Quanser AERO
    - Quanser QArm
    - Quanser Q2-USB
    - Quanser Q8-USB
    - Quanser QPIDe

### Changed

### Fixed
