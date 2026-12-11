
# FermentCUBE – iot hub for Brewfather <a href="https://www.buymeacoffee.com/kbaggen"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20Beer!&emoji=%F0%9F%8D%BA&slug=kbaggen&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a Beer!" height="32"></a>

*(formerly also known as SPINDELMATE and iBLOPPER)*

<a href="https://www.youtube.com/watch?v=G6xbQDmFyWk"><img src="fermentcube-vibration1.gif" width="360" align="left" alt="FermentCUBE – watch the video on YouTube"></a>

**FermentCUBE** is a fermentation activity logger (bubbling rate) that integrates fully with Brewfather. The logger sends its data of eHydrometer gravity and temperature, bubbles/min and possible pressure to Brewfather (Custom Stream).

For temperature control, it reads the set temperature from Brewfather and follows your fermentation plan. It therefor acts as a temperature controller: it switches a fridge or heater through a Shelly or Tasmota smart plug, over HTTP on your local network.


It runs on M5Stack ATOM boards (ESP32-S3).


It can log:

* **Gravity and temperature** from a **TILT** hydrometer or a **RAPT Pill** (Bluetooth), or from an **iSPINDEL** (WiFi)
* **Bubbles per minute (BPM)**, by sound or by vibration
* **Wort temperature** from a DS18B20 probe
* **Pressure** during fermentation --> https://github.com/kbaggen/FermentCUBE/wiki/Pressure-sensor


<br clear="left"/>



## Example: a fermentation logged by FermentCUBE

Gravity (red) and temperature (blue) from the hydrometer, and bubbles per minute (green) from the logger, in Brewfather.

<img width="1384" height="804" alt="image" src="https://github.com/user-attachments/assets/2e080b4a-db70-44b4-8f0a-102be2975bc1" />


[See the live batch in Brewfather](https://share.brewfather.app/rhadnVuxhFxjFZ)

---

## Parts needed

- An **M5Stack ATOM S3R LCD** (or another supported ATOM, see below)
- Or an **M5Stack ATOM S3 Lite** (for sound version)
- Optional: A **sound sensor** for bubbles per minute (LM393 type module)
- Optional: A **DS18B20** temperature probe (shield kit), with a 4.7 kΩ resistor between data and 3V3
- Optional: a **pressure sensor** (0.5–4.5 V, for example 55 PSI)
- Optional: one of the two 3D-printable boxes
- Optional, for temperature control: a **Shelly** or **Tasmota** WiFi smart plug

## Supported boards

| Board | Chip | Built-in IMU | Bubble detection |
|---|---|---|---|
| M5Stack ATOM S3 Lite | ESP32-S3 | none | sound |
| M5Stack ATOM S3R LCD | ESP32-S3 | yes | vibration (gyro) or sound |
| ??? M5Stack Sticks S3 based ???| ESP32-S3 | yes | vibration (gyro) or sound |

Other builds is stored in "Releases", but they should be seen as legacy and/or unsupported inn the longer run. Currently a Wemos D1 Mini (only for vibration bubbling rate and no eHydrometer support as of no Bluetooth), ESP23 Devkit V1, and a version for "M5stack ESP32 LITE (2020) and Matrix" is stored.

> The M5stack Sticks is assumed to work as they also ESP32-S3 chip, but will need a custom pin mapping different till below. 

<img width="3520" height="3200" alt="image" src="https://github.com/user-attachments/assets/8a03d223-a074-4c13-a04d-948c1d951ee6" />




## Installing

Download the installer (`.exe`) from **Releases** (right sidebar):

1. Install the USB bridge drivers on your PC (https://docs.m5stack.com/en/download).
2. Download the FermentCUBE installer for your board from Releases.
3. Select the USB port.
4. Install by pressing **Burn**.

> **Notice:** the ESP32 must be in boot-loader mode while uploading.
> - **M5Stack ATOM:** hold the button on the side for 2 seconds, until the LED lights green. Then press **Burn**.

<img width="208" height="304" alt="image" src="https://github.com/user-attachments/assets/962f85b2-e1f4-4aa0-923b-defa383847f4" />



## First setup

1. Power on the logger.
2. On your phone or PC, join the WiFi portal of the logger and enter your own WiFi name and password. If the setup page does not open by itself, go to `192.168.4.1`.
3. When the logger has joined your WiFi, open the settings page at **http://fermentcube.local** (or the IP address your router shows). You can change the name `fermentcube` on the settings page, so each logger can have its own name.

## The web interface

Open **http://fermentcube.local** (or the logger's IP address). The page asks for a login. The default is **admin / change_me**. Change it under *Web page login* at the bottom of the settings.

The page has two parts: an **overview** of what the logger is doing now, and the **settings** below it. 

### Overview

The title shows the name of your logger (for example `Overview CUBE12903631`). The table below it updates when you reload the page:

| Row | What it shows |
|---|---|
| **Brewfather set temp** | The set temperature from your Brewfather fermentation plan, with the batch number. If Brewfather rejects the login or the batch, the row says why (wrong user ID or API key, batch not found, no fermentation steps). |
| **SmartPlug** | What the temperature control is doing: heating, cooling or idle, and whether the plug answers. |
| **Temperature** | The wort temperature, from the probe or from the Tilt, RAPT Pill or iSPINDEL. It also shows an average. It says "No probe" if none is found. |
| **Gravity** | The gravity from a Tilt, RAPT Pill or iSPINDEL, with its source and an average. "No sensor" if none is used. |
| **Bubbles/min** | The number of bubbles per minute. |
| **Pressure** | The pressure in PSI, or "No sensor". |
| **Next send/Cycle** | A countdown to the next time data is sent to Brewfather. |

Under the table is a **Serial log**. It shows the same lines as the serial monitor, live, so you can watch bubbles, sends and any Brewfather errors without a USB cable. You can fold it up and the page remembers that.

### Settings

Change the values and press **Save and restart** at the bottom. The logger restarts with the new settings.

| Section | What you set |
|---|---|
| **General Settings** | **Activity sensor:** the gyro sensitivity (use 2-5, lower counts more bubbles, higher fewer), or 1000 for the sound sensor, or 0 for off. **Time to run, min:** how long each bubble count runs before sending. **Sound filter, microseconds:** ignores very short sound spikes, use 50-250. **Temperature unit** and **bubble colour** (yellow, red, green or blue). The AtomS3 also has **display rotation**. |
| **Brewfather** | The Custom Stream link where bubbles and temperature are sent. Your user ID and an API key with the `batches.read` scope, used to read the set temperature. |
| **eHydrometer repeating** | **0** is the logger alone (own probe, bubbles, pressure). Set the Tilt colour (1 to 8), the RAPT Pill MAC address (or 100 if you have one), or the iSPINDEL chip ID to forward gravity and temperature too. A **polynomial** corrects the gravity, for example `1*sg+0.003` adds 3 points. Some iSPINDEL needs `1000*sg+0.003` depending on decimal or not when creating polynomial. |
| **Pressure sensor** | **Baseline volt** (the voltage at zero pressure) and **PSI factor**. PSI sensor should be a 55 PSI sensor. se homepage.|
| **Pins** | Which pin each sensor uses, and which pins supply GND and 3V3. Each can be "Not used". The page refuses two sensors on one pin. |
| **TempControl by WiFi SmartPlug** | For heating and cooling separately: no, Shelly or Tasmota, and the plug's IP address. **Hysteresis** is the margin around the set temperature. |
| **License** | Your license key. Currently free to use, so leave it alone.|
| **Network name** | The host name, so the page opens at `name.local`. Give each logger its own name. |
| **Web page login** | Username and a new password. Leave the password empty to keep the current one. |

At the bottom, **Change Wi-Fi** forgets the saved Wi-Fi and restarts into the setup portal, to join another network. The footer shows the firmware version.

## Pins

Wire the sensors as shown below. All pins can be changed on the settings page (**Pins**), and each sensor can be set to **Not used**.

| Function | ATOM S3 | ATOM S3 Lite |
|---|---|---|
| Sound sensor (bubble) | Gyro (vibration) | **G39** |
| Pressure sensor (analog) | **G2** | **G2** |
| Temp probe data | **G7** | **G7** |
| Extra GND pin | **G5** (for temp) | **G5** (for temp) |
| Extra GND pin 2 | Not used | **G38** (for sound) |
| Extra 3V3 pin | **G6** (for temp) | **G6** (for temp) |
| Built-in IMU | yes (G38, G39) | none |
| Bubble indicator | LCD circle | RGB LED |

**Which pins you can choose on the settings page**

| Board | Pins | Pressure pin must be |
|---|---|---|
| ATOM S3 | G0 to G10 | G1 to G10 |
| ATOM S3 Lite | G0 to G10, plus G38 and G39 | G1 to G10 |


**Wiring notes**

- Pressure sensor: it needs 5 V and intend to be used with the port only. The signal going into the ATOM must stay at or below 3.3 V. and hence should not exceed 35 PSI for a 55 PSI sensor.
- Sound sensor: Use the small potentiometer on the module to set the sensitivity. Turn it up until the LED blinks on a real bubble and somehow follows your bubbling rate, and no further. If ghost bubbles is seen try remove with sound filter in settings.
- Temperature probe: a 4.7 kΩ resistor between data and 3V3. The extra GND and 3V3 pins give the probe its power from pins next to its data pin.



## Behavior

**After power on:** if no WiFi is saved, the logger starts in access-point mode for about 6 minutes so you can enter your WiFi credentials. After that you reach the settings page at `fermentcube.local`.

**Cycle time:** the setting **Time to run, min** decides how often data is collected and sent. When the time has ended, the logger scans for your TILT or RAPT Pill. The scan lasts ten times the cycle in minutes, plus 10 seconds. For example:

- 5 minutes set: it scans for 50 + 10 seconds after each 5 minutes
- 6 minutes set: it scans for 60 + 10 seconds after each 6 minutes

A RAPT Pill can be set to send every minute. A TILT sends every 10 seconds, so it is covered with any cycle time.

**Bubbles:** with a sound sensor, a bubble is counted when the sensor pin goes low. Use the potentimeter to celibate it. The setting **Sound filter, microseconds** ignores very short spikes: 0 turns it off, use between 50-250 (100 is 0.1 ms and 1000 is 1 ms). With the built-in IMU, the logger counts vibration instead and should use a setting between 2-5 (2.66 seems best).

**iSPINDEL:** as soon as the logger detects an iSPINDEL, it stops scanning for TILT and RAPT Pill. You must enter the iSPINDEL **Chip ID** on the settings page. Make the iSPINDEL send to the access point of the logger (`ispindel AP xxxxx`, IP `192.168.4.1`) with these settings:

- Port: **8080**
- Path: **/**
- Mode: **HTTP**
- Temperature in **Celsius**

More at the [iSPINDEL support page](https://github.com/kbaggen/SPINDELMATE/wiki/iSPINDEL-support-for-SPINDELMATE).

## Supported smart plugs

Proven to work:

- Shelly PLUG S
- Shelly PLUS PLUG US
- Tasmota Martin Jerry Mini Smart Plug
- Athom Tasmota EU Plug V2
- Shelly 1
- Shelly 1 PM
- Shelly PRO 1
- Shelly PRO 1 PM

Likely to work, from the specification and API: various other Tasmota plugs.

More at the wiki: [Temperature control by WiFi smart plug](https://github.com/kbaggen/SPINDELMATE/wiki/Temperature-Control-by-WiFI-Smart-Plug).



## Screenshot of the GUI

<img width="1120" height="7464" alt="image" src="https://github.com/user-attachments/assets/3e6e78b7-e5eb-49a6-97a5-8c282cc487b5" />

