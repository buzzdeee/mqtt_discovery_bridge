# OpenBSD Home Assistant MQTT Discovery Bridge for openHAB

A lightweight, performant Python daemon designed to bridge Home Assistant (HA) MQTT Discovery and Zigbee2MQTT bridge topics directly into native openHAB `.things` and `.items` configuration files, along with supporting transformation assets.

While this script can run on any platform supporting Python 3 and MQTT, it is tailored and optimized specifically for OpenBSD environments, prioritizing:

- File-system safety
- Atomic operations
- Minimal external dependencies
- Strict naming convention safety

---

## What It Does

Many modern smart-home applications (such as Zigbee2MQTT) publish autodiscovery data using the Home Assistant MQTT Discovery format, while openHAB relies on native `.things` and `.items` definitions and semantic model metadata.

This daemon listens to MQTT discovery and Zigbee2MQTT bridge topics, decodes device and channel payloads, resolves locations and device metadata, and maintains:

- Native openHAB `.things` definitions (`THINGS_FILE`)
- Categorized `.items` files in `ITEMS_DIR` for lights (`lights.items`), sensors (`sensors.items`), switches/plugs (`switches.items`), and thermostats (`thermostats.items`)
- A brightness scale mapping file (`BRIGHTNESS_SCALE_FILE`)
- A persistent discovery state cache (`CACHE_FILE`)

---

## Key Features

### Atomic File Writing

Configuration and transformation files are written to temporary `.tmp` files and atomically moved into place using `os.replace()`, ensuring openHAB does not read partially written files.

### Categorized `.items` Generation & Semantic Tagging

Automatically generates `.items` files with semantic tags, icons, group hierarchies, and MQTT channel links:

- **Lights (`lights.items`)**: Maps switches, dimmers, color temperature, color controls, dynamic effect lists, and related metrics under a `<lightbulb>` (`[Lightbulb]`) group by default (or a custom equipment group icon override).
- **Sensors (`sensors.items`)**: Maps contact/opening sensors, presence/occupancy/motion sensors (with `OPEN=Occupied,CLOSED=Empty` state options), temperature, humidity, battery, voltage, tamper, and link quality under a `[Sensor]` group with dynamic default group icons (or a custom equipment group icon override).
- **Switches & Smart Plugs (`switches.items`)**: Maps relays, protection switches, power/energy/voltage/current thresholds and measurements, inching timers, and link quality under a `<poweroutlet>` (`[PowerOutlet]`) group by default (or a custom equipment group icon override).
- **Thermostats (`thermostats.items`)**: Maps heating setpoints, temperatures, humidity, battery, link quality, and controls under a `<heating>` (`[HVAC]`) group by default (or a custom equipment group icon override), and includes a `<DeviceName>_Saved_Setpoint` (`Number:Temperature` with `unit="°C"` and `[Setpoint, Temperature]`) item per thermostat.

### Brightness Scale Transformation

Automatically generates `brightness.scale` (defaulting to `/etc/openhab/transform/brightness.scale`) to map Zigbee2MQTT `0..255` brightness values to openHAB `0..100` percentage values, chained with JSONPath in dimmer channels.

### Smart Transformation Chaining

Automatically builds JSONPath transformations (`JSONPATH:$.field`) and chains RegEx guards with JSONPath (`REGEX(...)∩JSONPATH(...)`) for composite device attributes such as overload protection thresholds and toggles.

### Location, Equipment Icon Override & Additional Device Metadata

Zigbee2MQTT does not have a dedicated per-device parameter field for openHAB metadata, so each device's **description** field in Zigbee2MQTT is (mis-)used to store parameters as a JSON string. Supported parameters include `location` and `icon`:

```json
{"location": "<RoomName>", "icon": "<iconname>"}
```

- **`location`**: `<RoomName>` must match a valid **Semantic Location Name** (a `Group` identifier defined in `LOCATIONS_FILE`, such as `/etc/openhab/items/locations.items`). If a location does not match an existing group in `LOCATIONS_FILE`, the bridge logs a warning and bails out on assigning that location.
- **`icon`**: Overrides **only** the equipment `Group` icon for that device (for example `"heating"`, `"<heating>"`, or `"f7:lamp_ceiling"`). Individual member channel items keep their default type-based icons.

In addition to Zigbee2MQTT `bridge/info` device descriptions, the bridge supports `/etc/openhab/additional_mqtt_device.info.json` (`ADDITIONAL_INFO_FILE`) to supply extra per-device metadata (including `location` and `icon`) keyed by device friendly name, identifier, or `node_id`:

```json
{
  "Office Thermostat": {
    "location": "DadsOffice",
    "icon": "heating"
  },
  "0xa4c13833aa2affff": {
    "location": "Kitchen",
    "icon": "poweroutlet"
  }
}
```

### Robust String Sanitization & State Caching

- Sanitizes device, channel, and item identifiers into valid openHAB names (`[a-zA-Z0-9_]`) and safely escapes strings.
- Persists discovered device definitions to `CACHE_FILE` (`/var/db/mqtt_discovery_cache.json`) across restarts (including resolved equipment group `icon` overrides) and handles empty discovery payloads as deletions.

---

## Prerequisites

### Python Dependencies

```bash
pip install paho-mqtt
```

### openHAB Transformations

Install the required transformations in openHAB:

- JSONPath Transformation
- RegEx Transformation
- SCALE Transformation

or configure:

```properties
transformation=jsonpath,regex,scale
```

---

## Installation

```bash
chmod +x /usr/local/bin/mqtt_discovery_bridge.py
```

Configuration variables at the top of the script:

```python
BROKER_HOST = "127.0.0.1"
BROKER_PORT = 1883
OH_BROKER_ID = "mosquitto"  # MUST match your openHAB MQTT Broker Thing ID
THINGS_FILE = "/etc/openhab/things/mqtt_autodiscovered.things"
CACHE_FILE = "/var/db/mqtt_discovery_cache.json"

LOCATIONS_FILE = "/etc/openhab/items/locations.items"
ADDITIONAL_INFO_FILE = "/etc/openhab/additional_mqtt_device.info.json"
BRIGHTNESS_SCALE_FILE = "/etc/openhab/transform/brightness.scale"

ITEMS_DIR = "/etc/openhab/items"
```

---

## Running

```bash
python3 /usr/local/bin/mqtt_discovery_bridge.py
```

### OpenBSD Service

```ksh
#!/bin/ksh

daemon="/usr/local/bin/mqtt_discovery_bridge.py"
daemon_user="root"

. /etc/rc.d/rc.subr

rc_bg=YES
rc_reload=NO

rc_cmd $1
```

Enable and start:

```bash
rcctl enable mqtt_bridge
rcctl start mqtt_bridge
```

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file in the repository root for the full license text.

---

## Support This Project

If this bridge saves you time or helps keep your smart home running smoothly, consider giving the repository a star on GitHub and checking out [GitHub Sponsors for buzzdeee](https://github.com/sponsors/buzzdeee/) to support ongoing maintenance and new features. Every bit of encouragement and sponsorship is genuinely appreciated!
