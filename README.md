# Home Assistant Water Meter

A smart water meter sensor using ESPHome and a digital compass (HMC5883L/QMC5883L) to count pulses from a residential water meter's rotating magnet.

## Overview
- Counts pulses of a rotating magnet inside a standard residential water meter.
- Uses ESPHome to generate C++ and compile custom firmware.
- Integrates with Home Assistant using the native ESPHome integration.
- Accumulates water usage over days, weeks, and months using the "Utility Meter" integration in Home Assistant.

## Bill of Materials (BOM)
![Water Meter Sensor Setup](images/page-02.png)
- **ESP8266 Board** (Recommended): NodeMCU, ESP-01, or similar. (Note: NodeMCU-32S/ESP32 had reliability issues in early testing).
- **HMC5883L or QMC5883L** digital compass.
  - HMC5883L address: `0x1e`
  - QMC5883L address: `0x0d`
- Wires/power supply/proto board.

## Hardware Setup
The sensor is extremely sensitive to orientation. Aligning the sensor so the rotating magnet's field is strongest on the X-axis yields the best results.

### Pinout
![ESP32 and ESP8266 Pinouts](images/page-03.png)
- **ESP8266**: SDA=GPIO4, SCL=GPIO5
- **ESP32**: SDA=GPIO21, SCL=GPIO22

### Wiring
![Breadboard Diagram](images/page-04.png)

## Software Configuration

### 1. ESPHome
Flash your ESP board with the appropriate configuration:
- [ESPHome Config for ESP8266 (Recommended)](esphome/watermeter_esp8266.yaml)
- [ESPHome Config for ESP32 (Legacy)](esphome/watermeter_esp32.yaml)

### 2. Home Assistant
Add the following snippets to your Home Assistant configuration:
- [Sensor & Utility Meter Templates](home-assistant/templates.yaml)
- [Usage Automations & Notifications](home-assistant/automations.yaml)

### 3. Dashboard
Use the [Lovelace Configuration](home-assistant/lovelace.yaml) to visualize your water usage. This requires the [custom:mini-graph-card](https://github.com/kalkih/mini-graph-card).

![Lovelace Dashboard Preview](images/page-10.png)

## Important Notes
- **Sampling Frequency**: There is a known bug in some ESPHome versions for the `qmc5883l` platform that can cause divide-by-zero errors if sampled faster than 1Hz. The provided config uses 20ms polling which worked for the author after some adjustments.
- **Orientation**: Ensure the compass is fixed securely to the water meter housing. Use two thresholds and a boolean to debounce the rotating magnet ticks.

---
*Created by Andrew Rosselet, 2020-2025*
