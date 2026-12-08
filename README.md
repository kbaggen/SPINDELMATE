REBUILDING! NOT FINAL!!!!!




FermentCUBE by iBLOPPER (SPINDELMATE) is a fermentation logger capturing the TILT hydrometer or RAPT PILL data of gravity and temperature by Bluetooth or WiFI signal from iSPINDEL. Furthermore, it can log bubbles/min (BPM), temperature from probe and your pressure.

It is based on ESP32 and supports Smart Plug (Shelly and Tasmota Plugs) for controlling a fridge or heater and hence secondly acts as a temperature controller. These plugs is controlled over local network by HTTP commands.

It is connected till Brewfather and hence you only need to enter wifi details once in the logger and it will continuously send data till Brewfather. For the temperature control side, it take the set temperature point from Brewfather if credentials is entered.

iBLOPPER system overview<img width="2560" height="2327" alt="image" src="https://github.com/user-attachments/assets/342a6ea7-297b-483b-9b23-5e2d732e9a70" />





### Parts needed
An ESP32 DevKit1 or M5stack ATOM S3 LCD or M5stack ATOM S3 Lite, a usb cord and a TickTax box to hold it all if using ESP32, and ensure some moisture protection. If you wish to use the TempControl function you will need Plug from Tasmota or Shelly.

### Installing and Download
Please download .exe. install programs for M.5.0 version under relase (see right sidebar):
> 1. Install CP210x USB to UART Bridge VCP Drivers (https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) so you PC can find and see the ESP32. OR for M5stack S3 ATOM chips  Windows D2XX (https://ftdichip.com/drivers/d2xx-drivers/) drivers if needed.

> 2.Download the SPINDELMATE/iBLOPPER MATE installer at releases for either ESP32 DEVKIT1 or M5stack S3 ATom LCD or LITE

> 3. Select the USB PORT.

> 4. Install by hitting “Burn” (after M5stack ATOM S3 has showed the green light on side) .

NOTICE! Please remember to hold and press “BOOT” during the start of upload to the ESP32 until after it states "Chip Info"! For M5stack, Press button on side of M5stack ATOM S3 for 2 sec, until it light green to set it in boot-loader mode.

![image](https://github.com/kbaggen/SPINDELMATE/assets/16992918/ca3f72af-b10e-4091-aacd-0d1e9eca51bc)


### Setup (at https://spindelmate.bubble-logger.com/login.php)
Power on the logger. Setup the wifi by joining the Portal of the logger by ip 192.168.4.1 (if it do not come up by it self). The go till setting page at"fermentcube-local".


### Behavior
The first 360 sec´s after power on first time and if the WiFi ssid/pass is not it will go into AP mode and hence you can set Wifi credentials. Thereafter iyou can access the setting page at "fermentncube.local" and set all your settings, After the "cycle in min" time you have set in settings has ended it will scan for TILT or RAPT Pill according till the "cycle in min" setting. Meaning if 5 mins is set,  it wil  scan for 50+10 secs after those 5 minutes, and if 6 mins is set it will scan after 6 minutes for 60+10 secs and so on. The later then supports a telemetric setting of every 1 min for a RAPT PILL. As the TILT pings every 10 sec, it should be covered however you do set the cycle behavior.

If using SPINDELMATE for iSPINDEL, it will as soon as it dectect the iSPINDEL turn off the above Bluetooth scanning of TILT/RAPT Pill. For iSPINDEL you must include the iSPINDEL Chip ID at settings. To send from iSPINDEL till the FermentCUBE you should use the AccessPoint created by SPINDELMATE "ispindel AP xxxxx" (IP 192,168,4,1) and use port 8080, "/" as patch and choose HTTP as sending mode. It should send temperature in celsius. For iSPINDEL use see more here: [iSPINDEL suuport](https://github.com/kbaggen/SPINDELMATE/wiki/iSPINDEL-support-for-SPINDELMATE)

### ESP32 supported
We support M5stack ATOM S3 Lite. You will find legacy and unsupported builds for "ESP32 Devkit v1" and  M5stack ATOM S3 LCD or S3R versions, here the later bridge the gap till former vibration iBLOPPER.




### Plugs supported
__At time of writing the following plug has been proven to work:__

* Shelly PLUG S
* Shelly PLUS PLUG US
* TASMOTA Martin Jerry Mini Smart Plug
* Athom - Tasmota EU Plug V2
* Shelly 1
* Shelly 1 PM
* Shelly PRO 1
* Shelly PRO 1 PM

__Likkely working (from specification/API):__

various Tasmota plugs.

Please Read More at Wiki --> https://github.com/kbaggen/SPINDELMATE/wiki/Temperature-Control-by-WiFI-Smart-Plug




# Some further screenshots 





