# module_bmp280

Опциональный модуль датчика температуры и атмосферного давления BMP280 (I2C) для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core).
/ Optional BMP280 temperature and barometric pressure sensor module (I2C) for EspModular-Core.

## Features

- I2C addresses `0x76`/`0x77` with auto-detection; checks `CHIP_ID == 0x58` (BME280 `0x60` is not supported).
- Bosch integer compensation; pressure is converted from Q24.8 to hPa (divide by 25600).
- Publishes availability and readings to the `core_state` resource bus; web page and terminal are read-only.
- Web page `bmp280.html` with 1-second refresh; terminal command `bmp`.
- Hot-plug: if the sensor is lost, it is re-detected on the next poll.
- Default I2C pins: ESP32 SDA=21/SCL=22, ESP8266 SDA=4/SCL=5.
- Platforms: ESP8266 and ESP32 (ESP32 tested); no config file.

## Resources (`core_state`)

| Resource | Type | Description |
|---|---|---|
| `bmp280.available` | BOOL, ro | Sensor found on the I2C bus and calibration valid |
| `bmp280.temperature` | F32, ro | Temperature, °C |
| `bmp280.pressure` | F32, ro | Pressure, hPa |

## Configuration

No config file.

## Web & Terminal

Web page: `bmp280.html` (`web/_menu.html`), readings refresh every second.

HTTP endpoints:

- `GET /bmp280/info` — state, address, chip ID and readings (CVT);
- `GET /bmp280/read` — readings only (polled every second);
- `GET /bmp280/ver` — module version.

Terminal command `bmp` (`bmp help`): `bmp show` — state, address, chip ID, temperature and pressure.

## Installation

1. Clone this repository into `src/module_bmp280` (or run `python python/fetch_modules.py --env esp32-i2c-mapper`).
2. Add `+<module_bmp280/>` to the target env `src_filter`.
3. Add `src/module_bmp280/module_bmp280.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

## Macro example

```lua
every("*/15 * * * * *", function()
    print("BMP280", bmp280.available, bmp280.temperature, bmp280.pressure)
end)
```

Ready-to-use cron examples for all three sensors:
`module_macros/web/macros/sensors_15s.lua`, `sensors_30s.lua`, `sensors_1m.lua`,
`sensors_5m.lua`.

## Tested

2026-11-19, ESP32, env `esp32-i2c-mapper`, firmware `0.117.20261119_1754.2104`:

- Address `0x76`, `CHIP_ID 0x58`.
- Readings: `27.09 °C`, `972.2 hPa`.
- Web pages/endpoints and terminal commands verified; resources present in `/state/catalog` and `/macros/resources.json`.
- Fixed during testing: Bosch pressure is Q24.8 (divide by 25600 for hPa).

## Documentation

See [`AGENTS.md`](AGENTS.md) for architecture, requirements and limitations.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
