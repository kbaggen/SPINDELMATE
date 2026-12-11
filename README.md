# FermentCUBE – iot hub for Brewfather <a href="https://www.buymeacoffee.com/kbaggen"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20Beer!&emoji=%F0%9F%8D%BA&slug=kbaggen&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a Beer!" height="32"></a>

*(formerly also known as SPINDELMATE and iBLOPPER)*

### 👉 Homepage, full guide and web installer: **[kbaggen.github.io/FermentCUBE](https://kbaggen.github.io/FermentCUBE/)**

<a href="https://www.youtube.com/watch?v=G6xbQDmFyWk"><img src="fermentcube-vibration1.gif" width="360" align="left" alt="FermentCUBE – watch the video on YouTube"></a>

**FermentCUBE** is a fermentation activity logger (bubbling rate) that integrates fully with Brewfather. It sends eHydrometer gravity and temperature, bubbles per minute and pressure to Brewfather (Custom Stream).

For temperature control, it reads the set temperature from Brewfather and follows your fermentation plan. It switches a fridge or heater through a Shelly or Tasmota smart plug, over HTTP on your local network.

It runs on M5Stack ATOM boards (ESP32-S3).

It can log:

* **Gravity and temperature** from a **TILT** hydrometer or a **RAPT Pill** (Bluetooth), or from an **iSPINDEL** (WiFi)
* **Bubbles per minute (BPM)**, by sound or by vibration
* **Wort temperature** from a DS18B20 probe
* **Pressure** during fermentation ([wiki](https://github.com/kbaggen/FermentCUBE/wiki/Pressure-sensor))

<br clear="left"/>

## Quick start

1. **Get the hardware:** an M5Stack ATOM S3R LCD (vibration) or ATOM S3 Lite (sound), plus the optional sensors. See [Hardware](https://kbaggen.github.io/FermentCUBE/#hardware).
2. **Install the firmware** with the installer from [Releases](https://github.com/kbaggen/FermentCUBE/releases). See [Install](https://kbaggen.github.io/FermentCUBE/#install).
3. **Set it up:** join the logger's WiFi, enter your own WiFi, then open `http://fermentcube.local` and add your Brewfather Custom Stream link and credentials. See [Setup](https://kbaggen.github.io/FermentCUBE/#setup).

## Supported boards

| Board | Chip | Built-in IMU | Bubble detection |
|---|---|---|---|
| M5Stack ATOM S3 Lite | ESP32-S3 | none | sound |
| M5Stack ATOM S3R LCD | ESP32-S3 | yes | vibration (gyro) or sound |

Older builds (Wemos D1 Mini, ESP32 DevKit V1, M5Stack ATOM Lite 2020 and Matrix) are kept in Releases as legacy.

## Documentation

Everything else lives on the homepage:

* [How it works](https://kbaggen.github.io/FermentCUBE/#how) and [a real batch in Brewfather](https://share.brewfather.app/rhadnVuxhFxjFZ)
* [Pins and wiring](https://kbaggen.github.io/FermentCUBE/#hardware)
* [The web interface and all settings](https://kbaggen.github.io/FermentCUBE/#gui)
* [Supported smart plugs](https://kbaggen.github.io/FermentCUBE/#plugs)
* The [wiki](https://github.com/kbaggen/FermentCUBE/wiki) for pressure sensors, iSPINDEL and smart plugs

## Repository

* `docs/` – the homepage (GitHub Pages) and the web installer (`manifest-*.json`, `firmware/`)
* Releases – the installers for each board
