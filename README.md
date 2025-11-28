# ESPHome Ingics BLE Temperature Sensor Integration

Parse temperature data from [Ingics](https://www.ingics.com/) iBS series BLE sensor beacons in ESPHome for Home Assistant.

## Supported Sensors

| Sensor Type | Description | Temp Location |
|-------------|-------------|---------------|
| iBS01T, iBS03T, iBS05T | Built-in temperature sensor | Bytes 11-12 (little-endian) |
| iBS03TP | External temperature probe | Bytes 8-9 (big-endian) |

## Installation

### 1. Add the parser header file

Create `ingics_parser.h` in your ESPHome config folder:

```cpp
#pragma once
#include "esphome/components/esp32_ble_tracker/esp32_ble_tracker.h"

// Parse Ingics iBS sensor temperature from BLE manufacturer data
// Supports both external probe sensors (temp at bytes 8-9) and
// built-in sensors (temp at bytes 11-12)
inline optional<float> parse_ingics_temp(const esphome::esp32_ble_tracker::ESPBTDevice &dev) {
  auto md = dev.get_manufacturer_datas();
  if (md.empty()) return {};
  auto &data = md[0].data;
  if (data.size() < 13) return {};

  // Check sensor subtype byte to determine temp location
  // 0x83 = built-in temp sensor (iBS01T, iBS03T, etc) - temp at bytes 11-12 (little-endian)
  // 0x85 = external probe sensor (iBS03TP, etc) - temp at bytes 8-9 (big-endian)
  uint8_t subtype = data[0];
  int16_t raw;
  
  if (subtype == 0x85) {
    // External probe: big-endian at bytes 8-9
    raw = (data[8] << 8) | data[9];
  } else {
    // Built-in sensor: little-endian at bytes 11-12
    raw = (data[12] << 8) | data[11];
  }
  
  return raw / 100.0f;
}
```

### 2. Configure your ESP32 device

Add to your ESPHome YAML:

```yaml
esphome:
  name: my-esp32
  includes:
    - ingics_parser.h

esp32:
  board: esp32dev

# Enable BLE tracking
esp32_ble_tracker:
  scan_parameters:
    active: true
  on_ble_advertise:
    - then:
        lambda: |-
          std::string mac = x.address_str();

          // Replace with your sensor's MAC address
          if (mac == "84:72:93:A1:55:4C") {
            if (auto temp = parse_ingics_temp(x)) id(my_temp_sensor).publish_state(*temp);
          }
          // Add more sensors as needed:
          // else if (mac == "A0:6C:65:E2:1A:25") {
          //   if (auto temp = parse_ingics_temp(x)) id(another_sensor).publish_state(*temp);
          // }

sensor:
  - platform: template
    id: my_temp_sensor
    name: "Ingics Temperature"
    unit_of_measurement: "°C"
    device_class: temperature
    state_class: measurement
    accuracy_decimals: 1
```

## Finding Your Sensor's MAC Address

You can find your Ingics sensor's MAC address by:

1. **ESPHome logs**: Enable BLE tracker and look for devices advertising with Ingics manufacturer data
2. **nRF Connect app**: Scan for BLE devices and look for "iBS" prefixed names
3. **Ingics Beacon Utility app**: Available on iOS/Android

## Manufacturer Data Format

Ingics sensors broadcast their data in BLE manufacturer data advertisements:

### Built-in Temperature Sensors (subtype 0x83)
```
Byte:  0    1    2    3    4    5    6    7    8    9   10   11   12   13   14
Data: 83   BC   2D   01   00   C1   EF   00   00   00   00   14   09   00   00
      ^                                                      ^^^^^^^^
      |                                                      Temperature (little-endian)
      Subtype
```
Temperature = `(data[12] << 8 | data[11]) / 100.0` = `(0x09 << 8 | 0x14) / 100` = `23.24°C`

### External Probe Sensors (subtype 0x85)
```
Byte:  0    1    2    3    4    5    6    7    8    9   10   11   12   ...
Data: 85   ...                             XX   XX   ...
      ^                                    ^^^^^^^^
      |                                    Temperature (big-endian)
      Subtype
```
Temperature = `(data[8] << 8 | data[9]) / 100.0`

## Multiple Sensors

To add multiple sensors, simply add more MAC address checks and template sensors:

```yaml
esp32_ble_tracker:
  on_ble_advertise:
    - then:
        lambda: |-
          std::string mac = x.address_str();

          if (mac == "84:72:93:A1:55:4C") {
            if (auto temp = parse_ingics_temp(x)) id(outside_temp).publish_state(*temp);
          }
          else if (mac == "A0:6C:65:E2:1A:25") {
            if (auto temp = parse_ingics_temp(x)) id(freezer_temp).publish_state(*temp);
          }

sensor:
  - platform: template
    id: outside_temp
    name: "Outside Temperature"
    unit_of_measurement: "°C"
    device_class: temperature
    state_class: measurement
    accuracy_decimals: 1

  - platform: template
    id: freezer_temp
    name: "Freezer Temperature"
    unit_of_measurement: "°C"
    device_class: temperature
    state_class: measurement
    accuracy_decimals: 1
```

## Compatibility

- **ESP32** required (ESP8266 does not support BLE)
- Works with both `arduino` and `esp-idf` frameworks
- Compatible with `bluetooth_proxy` for Home Assistant BLE integration

## Troubleshooting

### Sensor shows 0.0°C
- Check that the MAC address matches your sensor exactly (use uppercase with colons)
- Verify the sensor is within BLE range (~10m typical)
- Check ESPHome logs for manufacturer data to confirm the sensor is being detected

### No data received
- Ensure `esp32_ble_tracker` is configured with `active: true`
- Check that the sensor battery is not depleted
- Try moving the ESP32 closer to the sensor

## References

- [Ingics Sensor Beacons](https://www.ingics.com/tag.html)
- [iBS Sensor Beacon Payload Format (PDF)](https://www.ingics.com/doc/Beacon/BC0034_iBS_Sensor_Beacon_Payload.pdf)
- [ESPHome BLE Tracker](https://esphome.io/components/esp32_ble_tracker.html)

## License

MIT License - feel free to use and modify.
