REBUILDING! NOT FINAL!!!!!




iBLOPPER - iot FermentCUBE for Brewfather (formely alos known as SPINDELMATE) is a fermentation logger capturing the TILT hydrometer, RAPT PILL data of gravity and temperature by Bluetooth or WiFI signal from iSPINDEL. Furthermore, it can log bubbles/min (BPM) by sound or vibration, temperature from probe or the pressure during fermentation.

It is based on mainy M5stack ESP32 ATOM chips and supports Smart Plug (Shelly and Tasmota Plugs) for controlling a fridge or heater and hence secondly acts as a temperature controller. These plugs is controlled over local network by HTTP commands. Other, cihps might be compiled based on requests.

It is connected till Brewfather as it CLOUD and for the temperature control side, it reads the set temperature point from Brewfather and follow your fermentation plan.


<img width="3520" height="3200" alt="image" src="https://github.com/user-attachments/assets/43d6f6f1-5331-4a9c-a471-f96c0f1dd535" />







### Parts needed
An M5stack ATOM S3 Lite, and a sound sensor for bubbles/min and a ds18b20 temperature shield kit. Print either of the 2 3d printable boxes (or go along without).. If you wish to use the Temperature Control function you will need a SmartPlug from Tasmota or Shelly. 

### Installing and Download
Please download the (.exe) install file under relase (see right sidebar):
> 1. Install USB Bridge Drivers on your PC.

> 2.Download the iBLOPPER FermentCUBE installer at releases for M5stack S3 Atom (coving LITE, but also coving LCD/vibration versions by inbuild IMU).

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




# Pins to use of the ATOMs:

<img width="2480" height="1648" alt="image" src="https://github.com/user-attachments/assets/e77bd7f5-d0b4-4c1d-a21d-14c10a3d73bd" />







