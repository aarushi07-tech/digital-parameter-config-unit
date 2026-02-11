# OLED I2C Example

Project README for the OLED I2C demo used in this repository.

## Version / IDE / Build info
- Development IDE: CLion `2025.3.2` (Windows).
- Build/upload: compatible with Arduino IDE (2.x) or Arduino CLI (recommended); PlatformIO also supported.
- Tested with common Arduino cores (select core matching your board: AVR, SAMD, ESP8266, ESP32).
- Recommended: Arduino CLI >= 0.34 or Arduino IDE 2.x.

## Overview
Simple demo that initializes a 128x64 SSD1306 OLED via I2C, prints two lines of text and displays them. The code shows:
- I2C setup using `Wire`
- SSD1306 initialization using `Adafruit_SSD1306`
- Basic text rendering with `Adafruit_GFX`

## Libraries
- `Adafruit_SSD1306` — OLED driver
- `Adafruit_GFX` — graphics primitives (required by SSD1306 driver)
- `Wire` — Arduino I2C library
- `Arduino.h` — core Arduino definitions

Recommended library versions (or newer):
- `Adafruit_GFX` >= 1.11.0
- `Adafruit_SSD1306` >= 2.4.0

Install via Arduino Library Manager or PlatformIO.

## Dependencies
- Proper board core installed for your target MCU (Arduino AVR, ESP32, ESP8266, etc.).
