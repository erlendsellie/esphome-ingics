# ESPHome Ingics BLE Temperature Sensor Integration

Parse temperature data from [Ingics](https://www.ingics.com/) iBS series BLE sensor beacons in ESPHome for Home Assistant.

## Supported Sensors

| Sensor Type | Description |
|-------------|-------------|
| iBS03T | Built-in temperature sensor |
| iBS03TP | Internal + external probe |

**Byte mapping (all sensors):**
- **Bytes 5-6**: Internal temperature (little-endian signed int16, /100 for °C)
- **Bytes 7-8**: Probe temperature (little-endian signed int16, /100 for °C)
  - Returns `0x7FFF` (327.67°C) when no probe is connected

## Installation

### 1. Add the parser header file

Create `ingics_parser.h` in your ESPHome config folder (or copy from this repo):

```cpp
#pragma once
#include "esphome/components/esp32_ble_tracker/esp32_ble_tracker.h"

// Ingics iBS03T/iBS03TP sensor temperature data
struct IngicsTemp {
  float internal;     // Internal sensor (bytes 5-6)
  float probe;        // Probe sensor (bytes 7-8)
  bool has_probe;     // True if probe value is valid (not 0x7FFF)
};

// Full parser returning both internal and probe temps
inline optional<IngicsTemp> parse_ingics_temp_full(const esphome::esp32_ble_tracker::ESPBTDevice &dev, const char* sensor_name = "unknown") {
  auto md = dev.get_manufacturer_datas();
  if (md.empty()) return {};
  auto &data = md[0].data;
  if (data.size() < 9) return {};

  IngicsTemp result;
  
  // Internal temp (bytes 5-6, little-endian signed)
  int16_t internal_raw = (int16_t)((data[6] << 8) | data[5]);
  result.internal = internal_raw / 100.0f;
  
  // Probe temp (bytes 7-8, little-endian signed)
  int16_t probe_raw = (int16_t)((data[8] << 8) | data[7]);
  result.probe = probe_raw / 100.0f;
  result.has_probe = (probe_raw != 0x7FFF);  // 0x7FFF = no probe
  
  return result;
}

// Simple wrapper returning just internal temp
inline optional<float> parse_ingics_temp(const esphome::esp32_ble_tracker::ESPBTDevice &dev, const char* sensor_name = "unknown") {
  auto result = parse_ingics_temp_full(dev, sensor_name);
  if (!result) return {};
  return result->internal;
}
```

### 2. Configure your ESP32 device

**Simple usage (internal temp only):**

```yaml
esphome:
  name: my-esp32
  includes:
    - ingics_parser.h

esp32:
  board: esp32dev
  framework:
    type: esp-idf

esp32_ble_tracker:
  on_ble_advertise:
    - then:
        lambda: |-
          std::string mac = x.address_str();
          if (mac == "84:72:93:A1:55:4C") {
            if (auto temp = parse_ingics_temp(x, "outside")) {
              id(outside_temp).publish_state(*temp);
            }
          }

sensor:
  - platform: template
    id: outside_temp
    name: "Outside Temperature"
    unit_of_measurement: "°C"
    device_class: temperature
    state_class: measurement
    accuracy_decimals: 1
```

**With probe support (iBS03TP):**

```yaml
esp32_ble_tracker:
  on_ble_advertise:
    - then:
        lambda: |-
          std::string mac = x.address_str();
          if (mac == "A0:6C:65:E2:1A:25") {
            if (auto temp = parse_ingics_temp_full(x, "freezer")) {
              id(freezer_internal).publish_state(temp->internal);
              if (temp->has_probe) {
                id(freezer_probe).publish_state(temp->probe);
              }
            }
          }

sensor:
  - platform: template
    id: freezer_internal
    name: "Freezer Internal Temp"
    unit_of_measurement: "°C"
    device_class: temperature
    state_class: measurement
    accuracy_decimals: 1

  - platform: template
    id: freezer_probe
    name: "Freezer Probe Temp"
    unit_of_measurement: "°C"
    device_class: temperature
    state_class: measurement
    accuracy_decimals: 1
```

## Finding Your Sensor's MAC Address

1. **ESPHome logs**: Enable BLE tracker and look for devices advertising with Ingics manufacturer data
2. **nRF Connect app**: Scan for BLE devices and look for "iBS" prefixed names
3. **Ingics Beacon Utility app**: Available on iOS/Android

## Manufacturer Data Format

Ingics sensors broadcast their data in BLE manufacturer data advertisements:

```
Byte:  0    1    2    3    4    5    6    7    8    ...
Data: XX   XX   XX   XX   XX   TT   TT   PP   PP   ...
                              ^^^^^^^^  ^^^^^^^^
                              Internal  Probe
                              (5-6)     (7-8)
```

- **Bytes 5-6**: Internal temperature (little-endian signed int16, /100 for °C)
- **Bytes 7-8**: Probe temperature (little-endian signed int16, /100 for °C)
  - Value `0x7FFF` (32767) indicates no probe connected

**Example**: If bytes 5-6 are `0x14 0x09`:
- Raw value: `(0x09 << 8) | 0x14` = `0x0914` = `2324`
- Temperature: `2324 / 100` = `23.24°C`

## Compatibility

- **ESP32** required (ESP8266 does not support BLE)
- Works with both `arduino` and `esp-idf` frameworks (esp-idf recommended)
- Compatible with `bluetooth_proxy` for Home Assistant BLE integration

## Troubleshooting

### Sensor shows incorrect temperature
- Verify you're reading the correct bytes (5-6 for internal, 7-8 for probe)
- Check that the MAC address matches your sensor exactly (uppercase with colons)

### No data received
- Verify the sensor is within BLE range (~10m typical)
- Check that the sensor battery is not depleted
- Try moving the ESP32 closer to the sensor

### Probe shows 327.67°C
- This indicates no probe is connected (raw value 0x7FFF)
- Use `has_probe` check to avoid publishing invalid values

## References

- [Ingics Sensor Beacons](https://www.ingics.com/tag.html)
- [ESPHome BLE Tracker](https://esphome.io/components/esp32_ble_tracker.html)

## License

MIT License - feel free to use and modify.
