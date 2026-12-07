
# SkyDesk

**A 5-mode rotating smart information display powered by ESP32.**

<p align="center">
  <img src="images/skydesk-banner.jpg" alt="SkyDesk Smart Display" width="100%">
</p>

SkyDesk is a compact smart desk display that brings real-time information to your desk through five automatically rotating information modes on a 2.8-inch TFT display.

Originally developed as an ESP32-based aircraft tracking system, the project gradually evolved into a multi-functional information display integrating live flight data, cricket scores, weather, air quality, news and time.

## Project Overview

## Project Demonstration

Watch SkyDesk in action:

- **Demo Video:** [Watch SkyDesk Demonstration](https://drive.google.com/file/d/1f5_rO6u0XABuS6CI5Vc0AeB7vADppJc8/view?usp=drivesdk)

SkyDesk explores the integration of embedded systems, Wi-Fi connectivity, public APIs and real-time data visualization.

The ESP32 connects to the internet, retrieves information from external APIs and displays it on an ILI9341 SPI TFT screen.

The system automatically rotates between five display modes. EEPROM is used to save the last active mode, allowing the device to resume from its previous mode after restarting.

A small 5V cooling fan is also integrated into the setup for continuous operation.

## How It Was Built

1. **Flight Tracker:** Started with an ESP32-based aircraft tracking system using live flight data APIs.
2. **Feature Expansion:** Added four additional information modes to extend the functionality.
3. **Mode Integration:** Combined all five modes into one system with automatic switching.
4. **Persistent Storage:** Implemented EEPROM to remember the last active display mode.
5. **Cooling Integration:** Added a 5V fan to the hardware setup.


## Project Gallery

<p align="center">
  <img src="images/skydesk-full-setup.jpg" width="48%" alt="SkyDesk Full Setup">
  <img src="images/skydesk-display.jpg" width="48%" alt="SkyDesk Display">
</p>

<p align="center">
  <img src="images/skydesk-hardware.jpg" width="65%" alt="SkyDesk Hardware">
</p>

## Display Modes

| # | Mode | Description |
|---|---|---|
| 1 | Flight Tracker | Live aircraft information through API integration |
| 2 | IPL Live Score | Live IPL cricket match scores |
| 3 | Weather and AQI | Current weather conditions and air quality information |
| 4 | Live News | Latest news headlines |
| 5 | Time and Key Data | Current time and important information at a glance |

## Key Features

- ESP32-based embedded system with built-in Wi-Fi
- Five automatically rotating display modes
- Live information retrieved through external APIs
- 2.8-inch ILI9341 SPI TFT display (240 × 320)
- EEPROM-based mode persistence
- Integrated 5V cooling fan
- Compact desk-friendly design

## Hardware Components

| Component | Details |
|---|---|
| Microcontroller | ESP-WROOM-32 development board |
| Display | 2.8-inch SPI TFT, ILI9341, 240 × 320, non-touch |
| Cooling | 5V DC fan |
| Connections | Jumper wires |
| Power Supply | 5V USB supply |

## Pin Connections

### TFT Display to ESP32

| TFT Pin | ESP32 Pin |
|---|---|
| VCC | 3.3V |
| GND | GND |
| CS | GPIO 5 |
| RESET | GPIO 4 |
| DC / RS | GPIO 2 |
| SDI (MOSI) | GPIO 23 |
| SCK | GPIO 18 |
| LED (Backlight) | 3.3V |
| SDO (MISO) | GPIO 19 |

### Cooling Fan

| Fan Wire | Connection |
|---|---|
| Positive (+) | VIN (5V) |
| Negative (-) | GND |

The display uses the ESP32's default VSPI pins.

Refer to the `circuit-diagram/` folder for the complete wiring diagram.

## Software and Libraries

- Arduino IDE with ESP32 board package
- **TFT_eSPI:** TFT display control
- **ArduinoJson:** JSON response parsing
- **WiFi:** Wireless network connectivity
- **HTTPClient:** HTTP API requests
- **WiFiClientSecure:** Secure network communication
- **EEPROM:** Persistent storage of the active mode
- **time.h / NTP:** Network-based time synchronization

## APIs and Data Sources

SkyDesk uses external APIs to retrieve information for its different display modes.

| Display Mode | Data Source |
|---|---|
| Flight Tracker | Flight data API |
| IPL Live Score | Cricket data API |
| Weather and AQI | Weather and air quality APIs |
| Live News | News headlines API |
| Time and Key Data | NTP time synchronization |

API credentials may be required depending on the service.

Users must configure their own API credentials before running the project.

## Getting Started

1. Clone this repository.
2. Open the firmware from the `source-code/` folder in Arduino IDE.
3. Install the ESP32 board package and required libraries.
4. Configure TFT_eSPI according to the pin connections.
5. Enter your Wi-Fi credentials and API keys in the appropriate configuration section.
6. Connect the TFT display and cooling fan according to the circuit diagram.
7. Select the correct ESP32 board and port.
8. Upload the firmware and power on the device.

**Security Note:** Never upload personal Wi-Fi passwords or private API keys to a public repository. Use placeholder values in shared source code.

## Repository Structure

```text
ESP32-Flight-Tracker/
│
├── source-code/
│   └── Firmware and source code
│
├── circuit-diagram/
│   └── Circuit diagrams and wiring
│
├── documentation/
│   └── Technical documentation
│
├── images/
│   └── Project photographs and screenshots
│
└── README.md
```

## Future Improvements

- Touch-based manual mode switching
- Additional information and data modes
- Improved display interface and animations
- Custom 3D-printed enclosure

## Author

**Aditya Ranjan**

B.Tech CSE Undergraduate  
Embedded Systems | Robotics | IoT | Hardware-Software Integration

- **GitHub:** [aditya-ranjan-Tech](https://github.com/aditya-ranjan-Tech)
- **LinkedIn:** [Aditya Ranjan](https://in.linkedin.com/in/aditya-ranjan-6770a9440)


